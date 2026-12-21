Прийняття рішень за допомогою робочого процесу
=======================================================================================

.. index::
    single: Components;Workflow
    single: Workflow

Наявність стану для моделі є досить поширеним явищем. Стан коментаря визначається лише засобом перевірки на спам. Що, якщо ми додамо більше факторів прийняття рішень?

Ми можемо дозволити адміністратору веб-сайту модерувати всі коментарі після перевірки на спам. Цей процес буде виглядати приблизно так:

* Почнемо зі стану ``submitted``, коли користувач відправив коментар;

* Нехай засіб перевірки на спам проаналізує коментар і перемкне стан на будь-який із наступних: ``potential_spam``, ``ham``, або ``rejected``;

* Якщо не відхилено, зачекаємо, поки адміністратор веб-сайту вирішить, чи достатньо хороший коментар, перемкнувши стан на ``published`` або ``rejected``.

Реалізація цієї логіки не надто складна, але можна уявити, що додавання більшої кількості правил значно збільшить складність. Замість того щоб програмувати логіку самостійно, ми можемо використовувати компонент Symfony Workflow:

.. code-block:: terminal

    $ symfony composer req workflow

Опис робочих процесів
----------------------------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

Спочатку додайте нові стани до переліку:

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

Потім робочий процес коментаря можна описати в PHP-класі, поруч із кодом, який його використовує:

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

Атрибут ``#[AsWorkflow]`` перетворює клас на робочий процес з іменем ``comment`` (ім'я класу без суфікса ``Workflow``). Це *скінченний автомат*: коментар у кожен момент часу перебуває рівно в одному місці (place). Він підтримує об'єкти ``Comment`` і зберігає їхнє поточне місце у властивості ``state`` за допомогою методів ``getState()`` і ``setState()``. Журнал аудиту (audit trail) записує всі переходи.

Кожна константа класу визначає перехід: її значення — це ім'я переходу, а її атрибут ``#[Transition]`` вказує, звідки і куди веде перехід. Аргумент ``places`` вказує, що місцями робочого процесу є варіанти переліку ``CommentState``: Symfony перевіряє, що переходи використовують лише їх, а перший варіант, ``Submitted``, є початковим місцем.

Нарешті, ``WorkflowTrait`` робить методи робочого процесу, як-от ``can()`` і ``apply()``, доступними в самому класі.

.. index::
    single: Command;workflow:dump

Для перевірки робочого процесу згенеруйте візуальне представлення у форматі Mermaid:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

Вставте результат у `редактор Mermaid Live`_, щоб відобразити його; GitHub і GitLab також відображають діаграми Mermaid нативно у файлах Markdown:

.. image:: images/workflow.png
    :align: center

Використання робочого процесу
--------------------------------------------------------

Замініть поточну логіку в обробнику повідомлень на нову, з використанням робочого процесу:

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

Нова логіка виглядає наступним чином:

* Якщо для коментаря у повідомленні доступний перехід у стан ``accept``, перевіряємо повідомлення на спам;

* Залежно від результату, вибираємо правильний перехід для застосування;

* Викликаємо ``apply()``, щоб оновити коментар за допомогою виклику методу ``setState()``;

* Викликаємо ``flush()``, щоб зафіксувати зміни в базі даних;

* Повторно відправляємо повідомлення, щоб запустити робочий процес для визначення наступного переходу.

Оскільки ми не реалізували перевірку адміністратором, наступного разу, коли повідомлення буде опрацьовано, в журнал запишеться "Dropping comment message".

Реалізуймо автоматичну перевірку до наступного розділу:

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

Виконайте ``symfony server:log`` і додайте коментар на фронтенді, щоб побачити всі переходи, що відбуваються один за іншим.

Знайомство з автоконфігурацією
------------------------------------------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Ми ніколи не повідомляли Symfony про ``CommentWorkflow``, проте обробник повідомлень отримує його у своєму конструкторі. Як і будь-який інший клас у ``src/``, він є сервісом, і контейнер *автоматично впроваджує* його (autowiring) на основі типу аргументу конструктора.

Своєї особливої ролі він набуває завдяки *автоконфігурації*: щоб налаштувати сервіс для певної функціональності, достатньо додати атрибут (або реалізувати інтерфейс). ``#[AsWorkflow]`` реєструє клас як робочий процес ``comment`` — так само, як ``#[AsMessageHandler]`` зареєстрував обробник повідомлень на одному з попередніх кроків.

Команда ``debug:autoconfiguration`` виводить список атрибутів та інтерфейсів, які вмикають автоконфігурацію; передайте аргумент, щоб показати лише ті, що відповідають ключовому слову:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

Виконайте її без аргументів, щоб дізнатися про всі атрибути та інтерфейси, які ви можете використовувати у власних класах.

.. sidebar:: Йдемо далі

    * `Робочі процеси і скінченні автомати`_ та коли вибрати кожного з них;

    * `Документація по Symfony Workflow`_.

.. _`редактор Mermaid Live`: https://mermaid.live/
.. _`Робочі процеси і скінченні автомати`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Документація по Symfony Workflow`: https://symfony.com/doc/current/workflow.html
