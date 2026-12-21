Prendere decisioni con un Workflow
==================================

.. index::
    single: Components;Workflow
    single: Workflow

Avere uno stato per un modello è abbastanza comune. Lo stato del commento è determinato solo dallo spam checker. E se aggiungessimo altri fattori sui quali prendere delle decisioni?

Potremmo fare in modo che sia l'amministratore del sito a moderare tutti i commenti dopo il controllo dello spam. Il tutto si tradurrebbe in qualcosa di simile:

* Iniziamo con l'assegnare un stato ``submitted`` quando un commento viene inviato da un utente;

* Lasciamo che lo spam checker analizzi il commento e modifichi lo stato su ``potential_spam``, ``ham`` oppure ``rejected``;

* Se il commento non viene rifiutato dallo spam checker, aspettiamo che sia l'amministratore del sito a decidere se sia buono o meno, modificando lo stato in ``published`` oppure ``rejected``.

L'implementazione di questa logica è abbastanza semplice, ma come si può immaginare, all'aumentare del numero delle regole la complessità aumenterà. Invece di codificare noi stessi la logica, possiamo usare il componente Workflow di Symfony:

.. code-block:: terminal

    $ symfony composer req workflow

Descrivere i workflow
---------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Per prima cosa, aggiungere i nuovi stati all'enum:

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

Il workflow dei commenti può quindi essere descritto in una classe PHP, accanto al codice che la utilizza:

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

L'attributo ``#[AsWorkflow]`` trasforma la classe in un workflow chiamato ``comment`` (il nome della classe senza il suffisso ``Workflow``). Si tratta di una *state machine*: un commento si trova in un solo stato alla volta. Supporta gli oggetti ``Comment`` e memorizza il loro stato corrente nella proprietà ``state``, tramite i metodi ``getState()`` e ``setState()``. L'audit trail registra nei log tutte le transizioni.

Ogni costante della classe definisce una transizione: il suo valore è il nome della transizione, e il suo attributo ``#[Transition]`` indica da dove parte la transizione e dove arriva. L'argomento ``places`` indica che gli stati del workflow sono i casi dell'enum ``CommentState``: Symfony verifica che le transizioni usino solo questi, e il primo caso, ``Submitted``, è lo stato iniziale.

Infine, il ``WorkflowTrait`` rende disponibili i metodi del workflow, come ``can()`` e ``apply()``, sulla classe stessa.

.. index::
    single: Command;workflow:dump

Per convalidare il workflow, generiamo una rappresentazione visiva nel formato Mermaid:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Incollare l'output nel `Mermaid Live Editor`_ per visualizzarlo; anche GitHub e GitLab visualizzano nativamente i diagrammi Mermaid nei file Markdown:

.. image:: images/workflow.png
    :align: center

Utilizzare un workflow
----------------------

Sostituire la logica corrente nel gestore dei messaggi con il workflow:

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

La nuova logica è la seguente:

* Se la transizione ``accept`` è disponibile per il commento nel messaggio, controllare la presenza di spam;

* A seconda del risultato, scegliere la transizione giusta da applicare;

* Chiamare ``apply()`` per aggiornare il commento tramite una chiamata al metodo ``setState()``;

* Chiamare ``flush()`` per salvare le modifiche nel database;

* Inviare nuovamente il messaggio per avviare la transizione del workflow.

Poiché non abbiamo implementato la validazione  da parte dell'amministratore, la prossima volta che il messaggio sarà consumato, verrà generato il seguente messaggio di log: "Dropping comment message".

Implementiamo un'auto-validazione fino al prossimo capitolo:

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

Eseguire ``symfony server:log`` e aggiungere un commento nel frontend per vedere tutte le transizioni che si susseguono una dopo l'altra.

Scoprire l'autoconfigurazione
-----------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Non abbiamo mai parlato di ``CommentWorkflow`` a Symfony, eppure il gestore dei messaggi lo riceve nel suo costruttore. Come qualsiasi altra classe in ``src/``, è un servizio, e il container lo inietta automaticamente (*autowiring*) in base al tipo dell'argomento del costruttore.

Il suo ruolo speciale deriva dall'*autoconfigurazione*: aggiungere un attributo (o implementare un'interfaccia) è sufficiente per configurare un servizio per una funzionalità. ``#[AsWorkflow]`` registra la classe come workflow ``comment``, così come ``#[AsMessageHandler]`` ha registrato il gestore dei messaggi in un passo precedente.

Il comando ``debug:autoconfiguration`` elenca gli attributi e le interfacce che attivano l'autoconfigurazione; passare un argomento per mostrare solo quelli che corrispondono a una parola chiave:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Eseguirlo senza alcun argomento per scoprire tutti gli attributi e le interfacce che si possono usare nelle proprie classi.

.. sidebar:: Andare oltre

    * Documentazione su `Workflows e State Machine`_ e quando scegliere una o l'altra;

    * Documentazione su `Symfony Workflow`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`Workflows e State Machine`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Symfony Workflow`: https://symfony.com/doc/current/workflow.html
