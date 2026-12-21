Prendre des décisions avec un workflow
=======================================

.. index::
    single: Components;Workflow
    single: Workflow

Avoir un état pour un modèle est assez commun. L'état du commentaire n'est déterminé que par le vérificateur de spam. Et si on ajoutait d'autres critères de décision ?

Nous pourrions laisser l'admin du site modérer tous les commentaires après le vérificateur de spam. Le processus serait quelque chose comme :

* Commencez par un état ``submitted`` lorsqu'un commentaire est soumis par un internaute ;

* Laissez le vérificateur de spam analyser le commentaire et changer l'état en ``potential_spam``, ``ham`` ou ``rejected``

* S'il n'est pas rejeté, attendez que l'admin du site décide si le commentaire est suffisamment utile en changeant l'état pour ``published`` ou ``rejected``.

La mise en œuvre de cette logique n'est pas trop complexe, mais vous pouvez imaginer que l'ajout de règles supplémentaires augmenterait considérablement la complexité. Au lieu de coder la logique nous-mêmes, nous pouvons utiliser le composant Symfony Workflow :

.. code-block:: terminal

    $ symfony composer req workflow

Décrire des workflows
----------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Commencez par ajouter les nouveaux états à l'enum :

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

Le workflow de commentaires peut ensuite être décrit dans une classe PHP, à côté du code qui l'utilise :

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

L'attribut ``#[AsWorkflow]`` transforme la classe en un workflow nommé ``comment`` (le nom de la classe sans son suffixe ``Workflow``). C'est une *state machine* (machine à états) : un commentaire se trouve dans exactement une place à la fois. Le workflow prend en charge les objets ``Comment`` et stocke leur place courante dans la propriété ``state``, via les méthodes ``getState()`` et ``setState()``. L'audit trail enregistre toutes les transitions dans les logs.

Chaque constante de la classe définit une transition : sa valeur est le nom de la transition, et son attribut ``#[Transition]`` indique d'où vient la transition et où elle mène. L'argument ``places`` indique que les places du workflow sont les cas de l'enum ``CommentState`` : Symfony vérifie que les transitions n'utilisent qu'eux, et le premier cas, ``Submitted``, est la place initiale.

Enfin, le ``WorkflowTrait`` rend les méthodes du workflow, comme ``can()`` et ``apply()``, disponibles directement sur la classe.

.. index::
    single: Command;workflow:dump

Pour valider le workflow, générez une représentation visuelle au format Mermaid :

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Collez la sortie dans le `Mermaid Live Editor`_ pour en obtenir le rendu ; GitHub et GitLab affichent aussi nativement les diagrammes Mermaid dans les fichiers Markdown :

.. image:: images/workflow.png
    :align: center

Utiliser un workflow
--------------------

Remplacez la logique actuelle dans le gestionnaire de messages par le workflow :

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

La nouvelle logique se lit comme ceci :

* Si la transition ``accept`` est disponible pour le commentaire dans le message, vérifiez si c'est un spam ;

* Selon le résultat, choisissez la bonne transition à appliquer ;

* Appellez ``apply()`` pour mettre à jour le Comment via un appel à la méthode ``setState()`` ;

* Appelez ``flush()`` pour valider les changements dans la base de données ;

* Réexpédiez le message pour permettre au workflow d'effectuer une nouvelle transition.

Comme nous n'avons pas implémenté la fonctionnalité de validation par l'admin, la prochaine fois que le message sera consommé, le message "Dropping comment message" sera enregistré.

Mettons en place une validation automatique en attendant le prochain chapitre :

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

Exécutez ``symfony server:log`` et ajoutez un commentaire sur le site pour voir toutes les transitions se produire les unes après les autres.

Découvrir l'autoconfiguration
------------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Nous n'avons jamais parlé de ``CommentWorkflow`` à Symfony, et pourtant le gestionnaire de messages le reçoit dans son constructeur. Comme toute autre classe sous ``src/``, c'est un service, et le conteneur l'injecte automatiquement (*autowiring*) en se basant sur le type de l'argument du constructeur.

Son rôle particulier vient de l'*autoconfiguration* : ajouter un attribut (ou implémenter une interface) suffit à configurer un service pour une fonctionnalité. ``#[AsWorkflow]`` enregistre la classe comme le workflow ``comment``, comme ``#[AsMessageHandler]`` a enregistré le gestionnaire de messages lors d'une étape précédente.

La commande ``debug:autoconfiguration`` liste les attributs et les interfaces qui déclenchent l'autoconfiguration ; passez-lui un argument pour n'afficher que ceux qui correspondent à un mot-clé :

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Exécutez-la sans argument pour découvrir tous les attributs et toutes les interfaces que vous pouvez utiliser dans vos propres classes.

.. sidebar:: Aller plus loin

    * `Workflows et State Machines`_ et quand les choisir ;

    * La `documentation du composant Symfony Workflow`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`Workflows et State Machines`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`documentation du composant Symfony Workflow`: https://symfony.com/doc/current/workflow.html
