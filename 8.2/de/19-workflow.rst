Mit einem Workflow Entscheidungen treffen
=========================================

.. index::
    single: Components;Workflow
    single: Workflow

Einen State (Zustand) für ein Modell zu haben, ist durchaus üblich. Der Kommentar-Zustand wird nur vom Spam-Checker bestimmt. Was passiert, wenn wir weitere Entscheidungsfaktoren hinzufügen?

Vielleicht möchten wir alle Kommentare nach dem Spam-Checker durch Website-Administrator*innen moderieren lassen. Der Prozess würde etwa so aussehen:

* Beginne mit einem ``submitted``-Zustand, wenn ein Kommentar von einem*r Benutzer*in abgegeben wird;

* Lasse den Kommentar vom Spam-Checker analysieren und setze den Zustand entweder auf ``potential_spam``, auf ``ham``, oder auf ``rejected``;

* Wenn der Zustand nicht ``rejected`` ist, warte bis ein*e Website-Administrator*in entscheidet, ob der Kommentar gut genug ist und den Zustand auf ``published`` oder ``rejected`` ändert.

Die Implementierung dieser Logik ist nicht allzu schwierig, aber Du kannst Dir bestimmt vorstellen, dass das Hinzufügen weiterer Regeln die Komplexität deutlich steigern würde. Anstatt diese Logik selbst zu programmieren, können wir die Symfony Workflow Komponente verwenden:

.. code-block:: terminal

    $ symfony composer req workflow

Workflows definieren
--------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Füge zuerst die neuen Zustände zum Enum hinzu:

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

Der Kommentar-Workflow kann dann in einer PHP-Klasse beschrieben werden, direkt neben dem Code, der ihn verwendet:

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

Das ``#[AsWorkflow]``-Attribut macht aus der Klasse einen Workflow namens ``comment`` (der Klassenname ohne sein ``Workflow``-Suffix). Es handelt sich um eine *State Machine* (Zustandsmaschine): Ein Kommentar befindet sich immer an genau einer Stelle (Place). Der Workflow unterstützt ``Comment``-Objekte und speichert deren aktuelle Stelle in der ``state``-Property, über die Methoden ``getState()`` und ``setState()``. Der Audit-Trail loggt alle Übergänge.

Jede Klassenkonstante definiert einen Übergang: Ihr Wert ist der Name des Übergangs, und ihr ``#[Transition]``-Attribut gibt an, woher der Übergang kommt und wohin er führt. Das ``places``-Argument gibt an, dass die Stellen des Workflows die Cases des ``CommentState``-Enums sind: Symfony prüft, dass die Übergänge nur diese verwenden, und der erste Case, ``Submitted``, ist die Anfangsstelle.

Schließlich stellt der ``WorkflowTrait`` die Workflow-Methoden wie ``can()`` und ``apply()`` direkt in der Klasse zur Verfügung.

.. index::
    single: Command;workflow:dump

Erzeuge eine Visualisierung im Mermaid-Format, um den Workflow zu überprüfen:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Füge die Ausgabe in den `Mermaid Live Editor`_ ein, um sie zu rendern; GitHub und GitLab rendern Mermaid-Diagramme in Markdown-Dateien ebenfalls nativ:

.. image:: images/workflow.png
    :align: center

Einen Workflow verwenden
------------------------

Ersetze die aktuelle Logik im Message-Handler durch den Workflow:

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

Die neue Logik lautet wie folgt:

* Überprüfe die Nachricht auf Spam, wenn der ``accept``-Übergang für den Kommentar in der Nachricht verfügbar ist.

* Abhängig vom Ergebnis wendest Du den entsprechenden Übergang an;

* Führe ``apply()`` aus, um den Kommentar durch einen Aufruf der ``setState()``-Methode zu aktualisieren;

* Rufe ``flush()`` auf, um die Änderungen in der Datenbank zu speichern;

* Versende die Nachricht erneut, damit der nächste Übergang im Workflow stattfinden kann.

Da wir die Admin-Validierung nicht implementiert haben, wird beim nächsten Verarbeiten der Nachricht "Dropping comment message" geloggt.

Implementieren wir bis zum nächsten Kapitel eine automatische Validierung!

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

Führe ``symfony server:log`` aus und füge einen Kommentar im Frontend hinzu, um alle Übergänge nacheinander zu sehen.

Autokonfiguration entdecken
---------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Wir haben Symfony nie etwas über ``CommentWorkflow`` mitgeteilt, und doch bekommt der Message-Handler ihn in seinem Constructor. Wie jede andere Klasse unter ``src/`` ist sie ein Service, und der Container *autowired* sie anhand des Typs des Constructor-Arguments.

Ihre besondere Rolle verdankt sie der *Autokonfiguration* (Autoconfiguration): Ein Attribut hinzuzufügen (oder ein Interface zu implementieren) reicht aus, um einen Service für ein Feature zu konfigurieren. ``#[AsWorkflow]`` registriert die Klasse als ``comment``-Workflow, so wie ``#[AsMessageHandler]`` in einem früheren Schritt den Message-Handler registriert hat.

Der ``debug:autoconfiguration``-Befehl listet die Attribute und Interfaces auf, die die Autokonfiguration auslösen; übergib ein Argument, um nur diejenigen anzuzeigen, die zu einem Stichwort passen:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Führe ihn ohne Argument aus, um alle Attribute und Interfaces zu entdecken, die Du in Deinen eigenen Klassen verwenden kannst.

.. sidebar:: Weiterführendes

    * `Workflows und Zustandsmaschinen`_ und wann man was wählen sollte;

    * Die `Symfony Workflow Dokumentation`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`Workflows und Zustandsmaschinen`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Symfony Workflow Dokumentation`: https://symfony.com/doc/current/workflow.html
