Zmienianie rozmiaru obrazów
============================

Na stronie konferencji zdjęcia są ograniczone do maksymalnego rozmiaru 200 × 150 px. A co z optymalizacją obrazów i pomniejszaniem ich, jeśli przesłany oryginał jest większy niż ustalony limit?

Jest to doskonałe zadanie, które można dodać do przepływu pracy (ang. workflow) nad komentarzami, prawdopodobnie zaraz po zatwierdzeniu komentarza i tuż przed jego opublikowaniem.

Dodajmy zatem nowy stan: ``ready`` oraz przejście: ``optimize``:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Enum/CommentState.php
    +++ w/src/Enum/CommentState.php
    @@ -9,5 +9,6 @@ enum CommentState: string
         case PotentialSpam = 'potential_spam';
         case Spam = 'spam';
         case Rejected = 'rejected';
    +    case Ready = 'ready';
         case Published = 'published';
     }
    --- i/src/Workflow/CommentWorkflow.php
    +++ w/src/Workflow/CommentWorkflow.php
    @@ -22,15 +22,18 @@ class CommentWorkflow
         #[Transition(from: CommentState::Submitted, to: CommentState::Spam)]
         public const REJECT_SPAM = 'reject_spam';

    -    #[Transition(from: CommentState::PotentialSpam, to: CommentState::Published)]
    +    #[Transition(from: CommentState::PotentialSpam, to: CommentState::Ready)]
         public const PUBLISH = 'publish';

         #[Transition(from: CommentState::PotentialSpam, to: CommentState::Rejected)]
         public const REJECT = 'reject';

    -    #[Transition(from: CommentState::Ham, to: CommentState::Published)]
    +    #[Transition(from: CommentState::Ham, to: CommentState::Ready)]
         public const PUBLISH_HAM = 'publish_ham';

         #[Transition(from: CommentState::Ham, to: CommentState::Rejected)]
         public const REJECT_HAM = 'reject_ham';
    +
    +    #[Transition(from: CommentState::Ready, to: CommentState::Published)]
    +    public const OPTIMIZE = 'optimize';
     }

.. index::
    single: Command;workflow:dump

Wygeneruj wizualną reprezentację nowej definicji przepływu pracy, aby sprawdzić, czy opisuje ona to, czego chcemy:

.. code-block:: terminal
    :class: ignore

    $ symfony console workflow:dump comment | dot -Tpng -o workflow.png

.. image:: images/workflow-final.png
    :align: center

Optymalizowanie obrazów z wykorzystaniem pakietu Imagine
---------------------------------------------------------

.. index::
    single: Imagine

Optymalizacja obrazów zostanie wykonana przy pomocy rozszerzenia `GD`_ (sprawdź, czy lokalna instalacja PHP posiada włączone to rozszerzenie) oraz pakietu `Imagine`_:

.. code-block:: terminal

    $ symfony composer req "imagine/imagine:^1.6"

Zmiana rozmiaru obrazu może być wykonana za pośrednictwem następującego serwisu:

.. code-block:: php
    :caption: src/ImageOptimizer.php

    namespace App;

    use Imagine\Gd\Imagine;
    use Imagine\Image\Box;

    class ImageOptimizer
    {
        private const MAX_WIDTH = 200;
        private const MAX_HEIGHT = 150;

        private readonly Imagine $imagine;

        public function __construct()
        {
            $this->imagine = new Imagine();
        }

        public function resize(string $filename): void
        {
            [$iwidth, $iheight] = getimagesize($filename);
            $ratio = $iwidth / $iheight;
            $width = self::MAX_WIDTH;
            $height = self::MAX_HEIGHT;
            if ($width / $height > $ratio) {
                $width = $height * $ratio;
            } else {
                $height = $width / $ratio;
            }

            $photo = $this->imagine->open($filename);
            $photo->resize(new Box($width, $height))->save($filename);
        }
    }

Po zoptymalizowaniu zdjęcia, nowy plik zapisujemy jako oryginalny, jednak jeśli chcesz, możesz zachować również wersję sprzed optymalizacji.

Dodawanie nowego kroku (ang. step) w przepływie pracy (ang. workflow)
----------------------------------------------------------------------

Zmodyfikuj przepływ pracy tak, aby obsługiwał nowy stan:

.. code-block:: diff
    :caption: patch_file

    --- i/src/MessageHandler/CommentMessageHandler.php
    +++ w/src/MessageHandler/CommentMessageHandler.php
    @@ -2,6 +2,7 @@

     namespace App\MessageHandler;

    +use App\ImageOptimizer;
     use App\Message\CommentMessage;
     use App\Repository\CommentRepository;
     use App\SpamChecker;
    @@ -25,6 +26,8 @@ class CommentMessageHandler
             private CommentWorkflow $commentWorkflow,
             private MailerInterface $mailer,
             #[Autowire('%admin_email%')] private string $adminEmail,
    +        private ImageOptimizer $imageOptimizer,
    +        #[Autowire('%photo_dir%')] private string $photoDir,
             private ?LoggerInterface $logger = null,
         ) {
         }
    @@ -54,6 +57,12 @@ class CommentMessageHandler
                     ->to($this->adminEmail)
                     ->context(['comment' => $comment])
                 );
    +        } elseif ($this->commentWorkflow->can($comment, CommentWorkflow::OPTIMIZE)) {
    +            if ($comment->getPhotoFilename()) {
    +                $this->imageOptimizer->resize($this->photoDir.'/'.$comment->getPhotoFilename());
    +            }
    +            $this->commentWorkflow->apply($comment, CommentWorkflow::OPTIMIZE);
    +            $this->entityManager->flush();
             } elseif ($this->logger) {
                 $this->logger->debug('Dropping comment message', ['comment' => $comment->getId(), 'state' => $comment->getState()]);
             }

Zauważ, że zmienna ``$photoDir`` jest automatycznie wstrzykiwana, ponieważ zdefiniowaliśmy *parametr* kontenera z tą zmienną w poprzednim kroku:

.. code-block:: yaml
    :caption: config/services.yaml
    :class: ignore

    parameters:
        photo_dir: "%kernel.project_dir%/public/uploads/photos"

Przechowywanie przesłanych danych w środowisku produkcyjnym
-------------------------------------------------------------

.. index::
    single: Upsun;File Service

W pliku ``.upsun/config.yaml`` domyślnie mamy już skonfigurowany katalog dla przesłanych plików, jednak katalog ten jest zainstalowany (ang. mount) lokalnie w kontenerze aplikacji. Jeśli chcemy, aby kontener i robotnik (ang. worker) odbierający polecenia mieli dostęp do tego samego katalogu, musimy utworzyć *serwis obsługi plików*:

.. code-block:: diff
    :caption: patch_file

    --- i/.upsun/config.yaml
    +++ w/.upsun/config.yaml
    @@ -15,6 +15,9 @@ services:
                     type: string
                     path: config.vcl

    +    files:
    +        type: network-storage:2.0
    +
     applications:

Użyj go jako katalogu dla przesłanych zdjęć:

.. code-block:: diff
    :caption: patch_file

    --- i/.upsun/config.yaml
    +++ w/.upsun/config.yaml
    @@ -54,7 +54,7 @@ applications:
             mounts:
                 "/var/cache": { source: instance, source_path: var/cache }
                 "/var/share": { source: storage, source_path: var/share }
    -            "/public/uploads": { source: storage, source_path: uploads }
    +            "/public/uploads": { source: service, service: files, source_path: uploads }


             relationships:

To powinno wystarczyć, aby funkcja zadziałała w środowisku produkcyjnym.

.. _`GD`: https://libgd.github.io/
.. _`Imagine`: https://github.com/avalanche123/Imagine
