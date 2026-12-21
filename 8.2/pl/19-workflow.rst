Podejmowanie decyzji przy użyciu komponentu Workflow
=====================================================

.. index::
    single: Components;Workflow
    single: Workflow

Modelowanie procesu za pomocą maszyny stanowej jest dość powszechne. Stan komentarza jest określany tylko przez klasę sprawdzającą spam. Co jeśli dodamy więcej czynników decyzyjnych?

Możemy pozwolić administratorom strony moderować wszystkie komentarze po sprawdzeniu spamu. Proces ten byłby czymś w rodzaju:

* Rozpocznij od stanu ``submitted`` (wysłany), kiedy komentarz zostanie przesłany przez użytkownika;

* Pozwól, aby kontroler spamu przeanalizował komentarz i przełączył stan na ``potential_spam`` (potencjalnie spam), ``ham`` (nie spam), lub ``rejected`` (odrzucono);

* Jeśli nie zostanie odrzucony, poczekaj, aż osoba administrująca stroną zdecyduje, czy komentarz jest wystarczająco dobry, przełączając stan na ``published`` lub ``rejected``.

Wdrożenie tego schematu działania nie jest zbyt skomplikowane, ale można sobie wyobrazić, że dodanie większej liczby reguł znacznie zwiększyłoby jego złożoność. Zamiast samodzielnie kodować schemat działania, możemy użyć komponentu Symfony Workflow:

.. code-block:: terminal

    $ symfony composer req workflow

Opisywanie przepływów pracy (ang. workflow)
---------------------------------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Najpierw dodaj nowe stany do wyliczenia:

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

Przepływ komentarzy można następnie opisać w klasie PHP, obok kodu, który z niego korzysta:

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

Atrybut ``#[AsWorkflow]`` zamienia klasę w przepływ pracy o nazwie ``comment`` (nazwa klasy bez przyrostka ``Workflow``). Jest to *maszyna stanowa*: komentarz znajduje się w danym momencie w dokładnie jednym miejscu (ang. place). Obsługuje ona obiekty ``Comment`` i przechowuje ich bieżące miejsce w atrybucie ``state`` za pośrednictwem metod ``getState()`` i ``setState()``. Ścieżka audytu (ang. audit trail) zapisuje w logach wszystkie przejścia.

Każda stała klasy definiuje przejście: jej wartość to nazwa przejścia, a jej atrybut ``#[Transition]`` określa, skąd przejście wychodzi i dokąd prowadzi. Argument ``places`` mówi, że miejscami przepływu pracy są przypadki wyliczenia ``CommentState``: Symfony sprawdza, czy przejścia używają wyłącznie ich, a pierwszy przypadek, ``Submitted``, jest miejscem początkowym.

Na koniec ``WorkflowTrait`` udostępnia metody przepływu pracy, takie jak ``can()`` i ``apply()``, bezpośrednio w samej klasie.

.. index::
    single: Command;workflow:dump

Aby sprawdzić poprawność przepływu pracy, wygeneruj jego wizualną reprezentację w formacie Mermaid:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Wklej wynik do `edytora Mermaid Live`_, aby go wyrenderować; GitHub i GitLab również renderują diagramy Mermaid natywnie w plikach Markdown:

.. image:: images/workflow.png
    :align: center

Korzystanie z przepływu pracy
------------------------------

Zastąp bieżący schemat obsługi komunikatów przepływem pracy (ang. workflow):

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

Nowy schemat działania wygląda następująco:

* Jeśli możliwe jest przejście oznaczone jako ``accept`` (zaakceptowano) dla komentarza w wiadomości (ang. message), sprawdź, czy komentarz nie jest spamem;

* W zależności od wyniku, wybierz właściwą drogę przepływu pracy;

* Aby zaktualizować encję Comment wywołaj metodę ``apply()``. Spowoduje to wywołanie metody ``setState()``;

* Wywołaj metodę ``flush()`` w celu zapisania zmian w bazie danych;

* Ponownie wyślij wiadomość (ang. message), aby umożliwić ponowne przejście przepływu pracy.

Ponieważ nie zaimplementowaliśmy walidacji przez osoby posiadające konto administracyjne, następnym razem, gdy wiadomość zostanie przetworzona, zostanie zalogowana wiadomość "Zostawiono komentarz".

Na razie zaimplementujmy automatyczną walidację, którą zmienimy w kolejnym rozdziale:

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

Uruchom ``symfony server:log`` i dodaj komentarz w aplikacji, aby zobaczyć wszystkie przejścia zachodzące jedno po drugim.

Odkrywanie autokonfiguracji
---------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Nigdy nie poinformowaliśmy Symfony o klasie ``CommentWorkflow``, a mimo to obiekt obsługi wiadomości otrzymuje ją w swoim konstruktorze. Jak każda inna klasa w katalogu ``src/``, jest ona usługą, a kontener *automatycznie ją wstrzykuje* (ang. *autowiring*) na podstawie typu argumentu konstruktora.

Jej szczególna rola wynika z *autokonfiguracji* (ang. *autoconfiguration*): dodanie atrybutu (lub zaimplementowanie interfejsu) wystarczy, aby skonfigurować usługę do obsługi danej funkcjonalności. ``#[AsWorkflow]`` rejestruje klasę jako przepływ pracy ``comment``, tak jak ``#[AsMessageHandler]`` zarejestrował obiekt obsługi wiadomości w jednym z poprzednich kroków.

Polecenie ``debug:autoconfiguration`` wyświetla listę atrybutów i interfejsów, które uruchamiają autokonfigurację; przekaż argument, aby wyświetlić tylko te pasujące do słowa kluczowego:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Uruchom je bez żadnego argumentu, aby poznać wszystkie atrybuty i interfejsy, których możesz używać we własnych klasach.

.. sidebar:: Idąc dalej

    * `Przepływy pracy i maszyny stanu`_ oraz informacje, kiedy ich używać;

    * `Dokumentacja Symfony Workflow`_.

.. _`edytora Mermaid Live`: https://mermaid.live/
.. _`Przepływy pracy i maszyny stanu`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Dokumentacja Symfony Workflow`: https://symfony.com/doc/current/workflow.html
