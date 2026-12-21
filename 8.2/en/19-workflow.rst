Making Decisions with a Workflow
================================

.. index::
    single: Components;Workflow
    single: Workflow

Having a state for a model is quite common. The comment state is only determined by the spam checker. What if we add more decision factors?

We might want to let the website admin moderate all comments after the spam checker. The process would be something along the lines of:

* Start with a ``submitted`` state when a comment is submitted by a user;

* Let the spam checker analyze the comment and switch the state to either ``potential_spam``, ``ham``, or ``rejected``;

* If not rejected, wait for the website admin to decide if the comment is good enough by switching the state to ``published`` or ``rejected``.

Implementing this logic is not too complex, but you can imagine that adding more rules would greatly increase the complexity. Instead of coding the logic ourselves, we can use the Symfony Workflow Component:

.. code-block:: terminal

    $ symfony composer req workflow

Describing Workflows
--------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

First, add the new states to the enum:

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

The comment workflow can then be described in a PHP class, next to the code that uses it:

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

The ``#[AsWorkflow]`` attribute turns the class into a workflow named ``comment`` (the class name without its ``Workflow`` suffix). It is a *state machine*: a comment is in exactly one place at a time. It supports ``Comment`` objects and stores their current place in the ``state`` property, via the ``getState()`` and ``setState()`` methods. The audit trail logs all transitions.

Each class constant defines a transition: its value is the transition name, and its ``#[Transition]`` attribute tells where the transition comes from and where it goes. The ``places`` argument tells that the places of the workflow are the cases of the ``CommentState`` enum: Symfony checks that transitions only use them, and the first case, ``Submitted``, is the initial place.

Last, the ``WorkflowTrait`` makes the workflow methods, like ``can()`` and ``apply()``, available on the class itself.

.. index::
    single: Command;workflow:dump

To validate the workflow, generate a visual representation in the Mermaid format:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Paste the output in the `Mermaid Live Editor`_ to render it; GitHub and GitLab also render Mermaid diagrams natively in Markdown files:

.. image:: images/workflow.png
    :align: center

Using a Workflow
----------------

Replace the current logic in the message handler with the workflow:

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

The new logic reads as follows:

* If the ``accept`` transition is available for the comment in the message, check for spam;

* Depending on the outcome, choose the right transition to apply;

* Call ``apply()`` to update the Comment via a call to the ``setState()`` method;

* Call ``flush()`` to commit the changes to the database;

* Re-dispatch the message to allow the workflow to transition again.

As we haven't implemented the admin validation, the next time the message is consumed, the "Dropping comment message" will be logged.

Let's implement an auto-validation until the next chapter:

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

Run ``symfony server:log`` and add a comment in the frontend to see all transitions happening one after the other.

Discovering Autoconfiguration
-----------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

We have never told Symfony about ``CommentWorkflow``, yet the message handler gets it in its constructor. Like any other class under ``src/``, it is a service, and the container *autowires* it based on the type of the constructor argument.

Its special role comes from *autoconfiguration*: adding an attribute (or implementing an interface) is enough to configure a service for a feature. ``#[AsWorkflow]`` registers the class as the ``comment`` workflow, like ``#[AsMessageHandler]`` registered the message handler in a previous step.

The ``debug:autoconfiguration`` command lists the attributes and interfaces that trigger autoconfiguration; pass an argument to only show the ones matching a keyword:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Run it without any argument to discover all the attributes and interfaces you can use in your own classes.

.. sidebar:: Going Further

    * `Workflows and State Machines`_ and when to choose each one;

    * The `Symfony Workflow docs`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`Workflows and State Machines`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Symfony Workflow docs`: https://symfony.com/doc/current/workflow.html
