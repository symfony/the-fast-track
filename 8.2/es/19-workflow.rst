Tomando decisiones con un *workflow*
====================================

.. index::
    single: Components;Workflow
    single: Workflow

Que un modelo tenga un estado es algo bastante habitual. El estado de un comentario está determinado ahora mismo únicamente por el verificador de spam. ¿Y si incluimos más elementos de decisión?

Puede que queramos dejar que el administrador del sitio web modere todos los comentarios después de que lo haga el verificador de spam. El proceso sería algo así como:

* Comienza con un estado ``submitted`` cuando un usuario envía un comentario;

* Deja que el verificador de spam analice el comentario y cambie el estado a ``potential_spam``, ``ham``, o ``rejected``;

* Si no se rechaza, espera a que el administrador del sitio web decida si el comentario es lo suficientemente bueno cambiando el estado a ``published`` o ``rejected``.

La implementación de esta lógica no es demasiado compleja, pero te puedes imaginar que añadir más reglas aumentaría enormemente la complejidad. En lugar de codificar la lógica nosotros mismos, podemos usar el componente Workflow de Symfony.

.. code-block:: terminal

    $ symfony composer req workflow

Describiendo *workflows*
------------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Primero, añade los nuevos estados al *enum*:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Enum/CommentState.php
    +++ w/src/Enum/CommentState.php
    @@ -5,6 +5,9 @@ namespace App\Enum;
     enum CommentState: string
     {
         case Submitted = 'submitted';
    +    case Ham = 'ham';
    +    case PotentialSpam = 'potential_spam';
         case Spam = 'spam';
    +    case Rejected = 'rejected';
         case Published = 'published';
     }

El flujo de trabajo de comentarios se puede describir entonces en una clase PHP, junto al código que lo utiliza:

.. code-block:: php
    :caption: src/Workflow/CommentWorkflow.php
    :emphasize-lines: 9,14,15

    namespace App\Workflow;

    use App\Entity\Comment;
    use App\Enum\CommentState;
    use Symfony\Component\Workflow\Attribute\AsWorkflow;
    use Symfony\Component\Workflow\Attribute\Transition;
    use Symfony\Component\Workflow\WorkflowTrait;

    #[AsWorkflow(supports: Comment::class, markingProperty: 'state', places: CommentState::class, auditTrail: true)]
    class CommentWorkflow
    {
        use WorkflowTrait;

        #[Transition(from: CommentState::Submitted, to: CommentState::Ham)]
        public const ACCEPT = 'accept';

        #[Transition(from: CommentState::Submitted, to: CommentState::PotentialSpam)]
        public const MIGHT_BE_SPAM = 'might_be_spam';

        #[Transition(from: CommentState::Submitted, to: CommentState::Spam)]
        public const REJECT_SPAM = 'reject_spam';

        #[Transition(from: CommentState::PotentialSpam, to: CommentState::Published)]
        public const PUBLISH = 'publish';

        #[Transition(from: CommentState::PotentialSpam, to: CommentState::Rejected)]
        public const REJECT = 'reject';

        #[Transition(from: CommentState::Ham, to: CommentState::Published)]
        public const PUBLISH_HAM = 'publish_ham';

        #[Transition(from: CommentState::Ham, to: CommentState::Rejected)]
        public const REJECT_HAM = 'reject_ham';
    }

El atributo ``#[AsWorkflow]`` convierte la clase en un *workflow* llamado ``comment`` (el nombre de la clase sin su sufijo ``Workflow``). Es una *máquina de estado*: un comentario está exactamente en un único lugar (*place*) en cada momento. Admite objetos ``Comment`` y almacena su lugar actual en la propiedad ``state``, a través de los métodos ``getState()`` y ``setState()``. El registro de auditoría (*audit trail*) registra todas las transiciones.

Cada constante de la clase define una transición: su valor es el nombre de la transición, y su atributo ``#[Transition]`` indica de dónde viene la transición y a dónde va. El argumento ``places`` indica que los lugares del *workflow* son los casos del *enum* ``CommentState``: Symfony comprueba que las transiciones solo los utilizan, y el primer caso, ``Submitted``, es el lugar inicial.

Por último, el ``WorkflowTrait`` hace que los métodos del *workflow*, como ``can()`` y ``apply()``, estén disponibles en la propia clase.

.. index::
    single: Command;workflow:dump

Para comprobar que el flujo de trabajo es correcto, genera una representación visual en formato Mermaid:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Pega la salida en el `Mermaid Live Editor`_ para renderizarla; GitHub y GitLab también renderizan diagramas Mermaid de forma nativa en los archivos Markdown:

.. image:: images/workflow.png
    :align: center

Utilizando un *workflow*
------------------------

Reemplaza la lógica actual del manejador de mensajes por el *workflow*:

.. code-block:: diff
    :caption: patch_file

    --- i/src/MessageHandler/CommentMessageHandler.php
    +++ w/src/MessageHandler/CommentMessageHandler.php
    @@ -2,12 +2,14 @@

     namespace App\MessageHandler;

    -use App\Enum\CommentState;
     use App\Message\CommentMessage;
     use App\Repository\CommentRepository;
     use App\SpamChecker;
    +use App\Workflow\CommentWorkflow;
     use Doctrine\ORM\EntityManagerInterface;
    +use Psr\Log\LoggerInterface;
     use Symfony\Component\Messenger\Attribute\AsMessageHandler;
    +use Symfony\Component\Messenger\MessageBusInterface;

     #[AsMessageHandler]
     class CommentMessageHandler
    @@ -16,6 +18,9 @@ class CommentMessageHandler
             private EntityManagerInterface $entityManager,
             private SpamChecker $spamChecker,
             private CommentRepository $commentRepository,
    +        private MessageBusInterface $bus,
    +        private CommentWorkflow $commentWorkflow,
    +        private ?LoggerInterface $logger = null,
         ) {
         }

    @@ -26,12 +31,18 @@ class CommentMessageHandler
                 return;
             }

    -        if (2 === $this->spamChecker->getSpamScore($comment, $message->getContext())) {
    -            $comment->setState(CommentState::Spam);
    -        } else {
    -            $comment->setState(CommentState::Published);
    +        if ($this->commentWorkflow->can($comment, CommentWorkflow::ACCEPT)) {
    +            $score = $this->spamChecker->getSpamScore($comment, $message->getContext());
    +            $transition = match ($score) {
    +                2 => CommentWorkflow::REJECT_SPAM,
    +                1 => CommentWorkflow::MIGHT_BE_SPAM,
    +                default => CommentWorkflow::ACCEPT,
    +            };
    +            $this->commentWorkflow->apply($comment, $transition);
    +            $this->entityManager->flush();
    +            $this->bus->dispatch($message);
    +        } elseif ($this->logger) {
    +            $this->logger->debug('Dropping comment message', ['comment' => $comment->getId(), 'state' => $comment->getState()]);
             }
    -
    -        $this->entityManager->flush();
         }
     }

La nueva lógica es la siguiente:

* Si la transición ``accept`` está disponible para el comentario en el mensaje, comprueba si hay spam;

* Dependiendo del resultado, elige la transición correcta a aplicar;

* Ejecuta ``apply()`` para actualizar el Comentario a través de una llamada al método ``setState()``;

* Ejecuta ``flush()`` para confirmar los cambios en la base de datos;

* Vuelve a enviar el mensaje para permitir que el *workflow* vuelva a cambiar.

Como no hemos implementado la validación de administrador, la próxima vez que se consuma el mensaje, se registrará el mensaje "Dropping comment message" (descartando el mensaje del comentario).

Vamos a implementar una auto-validación que modificaremos en el próximo capítulo:

.. code-block:: diff
    :caption: patch_file

    --- i/src/MessageHandler/CommentMessageHandler.php
    +++ w/src/MessageHandler/CommentMessageHandler.php
    @@ -41,6 +41,9 @@ class CommentMessageHandler
                 $this->commentWorkflow->apply($comment, $transition);
                 $this->entityManager->flush();
                 $this->bus->dispatch($message);
    +        } elseif ($this->commentWorkflow->can($comment, CommentWorkflow::PUBLISH) || $this->commentWorkflow->can($comment, CommentWorkflow::PUBLISH_HAM)) {
    +            $this->commentWorkflow->apply($comment, $this->commentWorkflow->can($comment, CommentWorkflow::PUBLISH) ? CommentWorkflow::PUBLISH : CommentWorkflow::PUBLISH_HAM);
    +            $this->entityManager->flush();
             } elseif ($this->logger) {
                 $this->logger->debug('Dropping comment message', ['comment' => $comment->getId(), 'state' => $comment->getState()]);
             }

Ejecuta ``symfony server:log`` y añade un comentario en el *frontend* para ver todas las transiciones que van sucediendo, una tras otra.

Descubriendo la autoconfiguración
---------------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Nunca le hemos hablado a Symfony de ``CommentWorkflow`` y, sin embargo, el manejador de mensajes lo recibe en su constructor. Como cualquier otra clase de ``src/``, es un servicio, y el contenedor lo *autoconecta* (*autowiring*) en función del tipo del argumento del constructor.

Su papel especial proviene de la *autoconfiguración*: añadir un atributo (o implementar una interfaz) basta para configurar un servicio para una funcionalidad. ``#[AsWorkflow]`` registra la clase como el *workflow* ``comment``, igual que ``#[AsMessageHandler]`` registró el manejador de mensajes en un paso anterior.

El comando ``debug:autoconfiguration`` lista los atributos y las interfaces que activan la autoconfiguración; pásale un argumento para mostrar solo los que coincidan con una palabra clave:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Ejecútalo sin ningún argumento para descubrir todos los atributos y las interfaces que puedes usar en tus propias clases.

.. sidebar:: Yendo más allá

    * `Workflows y máquinas de estado`_ y cuándo elegir cada una de ellas;

    * La `documentación de Workflow de Symfony`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`Workflows y máquinas de estado`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`documentación de Workflow de Symfony`: https://symfony.com/doc/current/workflow.html
