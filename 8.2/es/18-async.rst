Volviéndonos asíncronos
=========================

.. index::
    single: Async

La comprobación del correo no deseado durante la gestión del envío del formulario puede dar lugar a algunos problemas. Si el modelo de IA se vuelve lento, nuestro sitio web también lo será para los usuarios. Pero lo que es peor, si tenemos un timeout o si el modelo no está disponible, podemos perder comentarios.

Lo ideal sería que almacenáramos los datos enviados sin publicarlos y devolviéramos inmediatamente una respuesta. La comprobación de spam se puede hacer de forma separada.

Marcando comentarios
--------------------

.. index::
    single: Command;make:entity

Tenemos que introducir un ``state`` para los comentarios: ``submitted``, ``spam`` y ``published``.

.. index::
    single: Enum

Un comentario solo puede estar en uno de estos estados. Un *enum* de PHP es la forma perfecta de describir una lista fija de valores como esta:

.. code-block:: php
    :caption: src/Enum/CommentState.php

    namespace App\Enum;

    enum CommentState: string
    {
        case Submitted = 'submitted';
        case Spam = 'spam';
        case Published = 'published';
    }

El *enum* está *respaldado* por cadenas (*backed*): cada caso tiene un valor que se almacena en la base de datos.

Agrega la propiedad ``state`` a la clase ``Comment``; elige el tipo ``enum`` y usa la nueva clase *enum*:

.. code-block:: terminal
    :class: answers(state||enum||App\\Enum\\CommentState||no||no)

    $ symfony console make:entity Comment

.. index::
    single: Attributes;ORM\\Column

También debemos asegurarnos de que, por defecto, el valor de ``state`` sea ``submitted``:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Entity/Comment.php
    +++ w/src/Entity/Comment.php
    @@ -40,8 +40,8 @@ class Comment
         #[ORM\Column(length: 255, nullable: true)]
         private ?string $photoFilename = null;

    -    #[ORM\Column(enumType: CommentState::class)]
    -    private ?CommentState $state = null;
    +    #[ORM\Column(enumType: CommentState::class, options: ['default' => CommentState::Submitted->value])]
    +    private ?CommentState $state = CommentState::Submitted;

         public function getId(): ?int
         {

.. index::
    single: Command;make:migration

Crea una migración de base de datos:

.. code-block:: terminal

    $ symfony console make:migration

Modifica la migración para actualizar todos los comentarios existentes para que sean ``published`` de forma predeterminada:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Migrations/Version00000000000000.php
    +++ w/src/Migrations/Version00000000000000.php
    @@ -21,6 +21,7 @@ final class Version00000000000000 extends AbstractMigration
         {
             // this up() migration is auto-generated, please modify it to your needs
             $this->addSql('ALTER TABLE comment ADD state VARCHAR(255) DEFAULT \'submitted\' NOT NULL');
    +        $this->addSql("UPDATE comment SET state='published'");
         }

         public function down(Schema $schema): void

.. index::
    single: Command;doctrine:migrations:migrate

Migra la base de datos:

.. code-block:: terminal
    :class: answers(y)

    $ symfony console doctrine:migrations:migrate

Actualiza la lógica de visualización para evitar que aparezcan comentarios no publicados en el frontend:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Repository/CommentRepository.php
    +++ w/src/Repository/CommentRepository.php
    @@ -4,6 +4,7 @@ namespace App\Repository;

     use App\Entity\Comment;
     use App\Entity\Conference;
    +use App\Enum\CommentState;
     use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
     use Doctrine\Persistence\ManagerRegistry;
     use Doctrine\ORM\Tools\Pagination\Paginator;
    @@ -24,7 +25,9 @@ class CommentRepository extends ServiceEntityRepository
         {
             $query = $this->createQueryBuilder('c')
                 ->andWhere('c.conference = :conference')
    +            ->andWhere('c.state = :state')
                 ->setParameter('conference', $conference)
    +            ->setParameter('state', CommentState::Published)
                 ->orderBy('c.createdAt', 'DESC')
                 ->setMaxResults(self::COMMENTS_PER_PAGE)
                 ->setFirstResult($offset)

Actualiza la configuración de EasyAdmin para poder ver el estado del comentario; un campo de selección lista automáticamente los casos del *enum*:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Controller/Admin/CommentCrudController.php
    +++ w/src/Controller/Admin/CommentCrudController.php
    @@ -7,6 +7,7 @@ use EasyCorp\Bundle\EasyAdminBundle\Config\Crud;
     use EasyCorp\Bundle\EasyAdminBundle\Config\Filters;
     use EasyCorp\Bundle\EasyAdminBundle\Controller\AbstractCrudController;
     use EasyCorp\Bundle\EasyAdminBundle\Field\AssociationField;
    +use EasyCorp\Bundle\EasyAdminBundle\Field\ChoiceField;
     use EasyCorp\Bundle\EasyAdminBundle\Field\DateTimeField;
     use EasyCorp\Bundle\EasyAdminBundle\Field\EmailField;
     use EasyCorp\Bundle\EasyAdminBundle\Field\IdField;
    @@ -53,6 +54,7 @@ class CommentCrudController extends AbstractCrudController
                 ->setLabel('Photo')
                 ->onlyOnIndex()
             ;
    +        yield ChoiceField::new('state');

             $createdAt = DateTimeField::new('createdAt')->setFormTypeOptions([
                 'years' => range(date('Y'), date('Y') + 5),

No olvides también actualizar las factorías de prueba: los comentarios creados por ``CommentFactory`` deben estar publicados por defecto para que aparezcan en las páginas de las conferencias (una prueba siempre puede sobrescribir el estado cuando necesite un comentario moderado):

.. code-block:: diff
    :caption: patch_file

    --- i/src/Factory/CommentFactory.php
    +++ w/src/Factory/CommentFactory.php
    @@ -3,6 +3,7 @@
     namespace App\Factory;

     use App\Entity\Comment;
    +use App\Enum\CommentState;
     use Zenstruck\Foundry\Persistence\PersistentObjectFactory;

     /**
    @@ -38,6 +39,7 @@ final class CommentFactory extends PersistentObjectFactory
                 'conference' => ConferenceFactory::new(),
                 'createdAt' => \DateTimeImmutable::createFromMutable(self::faker()->dateTime()),
                 'email' => self::faker()->email(),
    +            'state' => CommentState::Published,
                 'text' => self::faker()->text(),
             ];
         }

.. index::
    single: Test;Container
    single: Container;Test

Para las pruebas del controlador, simula la validación:

.. code-block:: diff
    :caption: patch_file

    --- i/tests/Controller/ConferenceControllerTest.php
    +++ w/tests/Controller/ConferenceControllerTest.php
    @@ -2,8 +2,11 @@

     namespace App\Tests\Controller;

    +use App\Enum\CommentState;
     use App\Factory\CommentFactory;
     use App\Factory\ConferenceFactory;
    +use App\Repository\CommentRepository;
    +use Doctrine\ORM\EntityManagerInterface;
     use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
     use Zenstruck\Foundry\Test\Factories;
     use Zenstruck\Foundry\Test\ResetDatabase;
    @@ -33,10 +36,16 @@ class ConferenceControllerTest extends WebTestCase
             $client->submitForm('Submit', [
                 'comment[author]' => 'Fabien',
                 'comment[text]' => 'Some feedback from an automated functional test',
    -            'comment[email]' => 'me@automat.ed',
    +            'comment[email]' => $email = 'me@automat.ed',
                 'comment[photo]' => dirname(__DIR__, 2).'/public/images/under-construction.gif',
             ]);
             $this->assertResponseRedirects();
    +
    +        // simulate comment validation
    +        $comment = self::getContainer()->get(CommentRepository::class)->findOneByEmail($email);
    +        $comment->setState(CommentState::Published);
    +        self::getContainer()->get(EntityManagerInterface::class)->flush();
    +
             $client->followRedirect();
             $this->assertSelectorExists('div:contains("There are 2 comments")');
         }

A partir de una prueba de PHPUnit, puedes obtener cualquier servicio del contenedor a través de ``self::getContainer()->get()``; también da acceso a servicios no públicos.

Entendiendo Messenger
---------------------

.. index::
    single: Messenger
    single: Components;Messenger

El componente Messenger es el encargado de la gestión de código asíncrono cuando usamos Symfony:

.. code-block:: terminal

    $ symfony composer req doctrine-messenger

Cuando alguna lógica deba ser ejecutada de forma asíncrona, se envía un mensaje (*message*) a un bus de mensajería (*message bus*). El bus almacena el mensaje en una cola (*queue*) y vuelve inmediatamente para permitir que el flujo de operaciones se reanude lo más rápido posible.

Un *consumidor* se ejecuta continuamente en segundo plano para leer nuevos mensajes en la cola y ejecutar la lógica asociada. El consumidor puede ejecutarse en el mismo servidor que la aplicación web o en un servidor separado.

Es muy similar a la forma en que se manejan las peticiones HTTP, excepto que no tenemos respuestas.

Creando un manejador de mensajes (*Message handler*)
----------------------------------------------------

Un mensaje es una clase de objeto de datos que no debe contener ninguna lógica. Será serializado para ser almacenado en una cola, por lo que sólo se almacenarán datos serializables "simples".

Crea la clase ``CommentMessage``:

.. code-block:: php
    :caption: src/Message/CommentMessage.php

    namespace App\Message;

    class CommentMessage
    {
        public function __construct(
            private int $id,
            private array $context = [],
        ) {
        }

        public function getId(): int
        {
            return $this->id;
        }

        public function getContext(): array
        {
            return $this->context;
        }
    }

En el mundo de Messenger, no tenemos controladores, sino manejadores de mensajes.

Crea una clase ``CommentMessageHandler`` bajo un nuevo espacio de nombres ``App\MessageHandler`` que sepa cómo manejar los mensajes ``CommentMessage``:

.. code-block:: php
    :caption: src/MessageHandler/CommentMessageHandler.php

    namespace App\MessageHandler;

    use App\Enum\CommentState;
    use App\Message\CommentMessage;
    use App\Repository\CommentRepository;
    use App\SpamChecker;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;

    #[AsMessageHandler]
    class CommentMessageHandler
    {
        public function __construct(
            private EntityManagerInterface $entityManager,
            private SpamChecker $spamChecker,
            private CommentRepository $commentRepository,
        ) {
        }

        public function __invoke(CommentMessage $message): void
        {
            $comment = $this->commentRepository->find($message->getId());
            if (!$comment) {
                return;
            }

            if (2 === $this->spamChecker->getSpamScore($comment, $message->getContext())) {
                $comment->setState(CommentState::Spam);
            } else {
                $comment->setState(CommentState::Published);
            }

            $this->entityManager->flush();
        }
    }

``AsMessageHandler`` ayuda a Symfony a auto-registrar y auto-configurar la clase como un manejador de Messenger. Por convención, la lógica de un manejador vive en un método llamado ``__invoke()``. El *type-hint* ``CommentMessage`` en el único argumento de este método le dice a Messenger qué clase manejará.

Actualiza el controlador para utilizar el nuevo sistema:

.. code-block:: diff
    :caption: patch_file

    --- i/src/Controller/ConferenceController.php
    +++ w/src/Controller/ConferenceController.php
    @@ -5,9 +5,9 @@ namespace App\Controller;
     use App\Entity\Comment;
     use App\Entity\Conference;
     use App\Form\CommentType;
    +use App\Message\CommentMessage;
     use App\Repository\CommentRepository;
     use App\Repository\ConferenceRepository;
    -use App\SpamChecker;
     use Doctrine\ORM\EntityManagerInterface;
     use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
     use Symfony\Component\DependencyInjection\Attribute\Autowire;
    @@ -16,6 +16,7 @@ use Symfony\Component\HttpFoundation\Request;
     use Symfony\Component\HttpFoundation\Response;
     use Symfony\Component\HttpKernel\Attribute\MapQueryParameter;
     use Symfony\Component\HttpKernel\Attribute\RateLimit;
    +use Symfony\Component\Messenger\MessageBusInterface;
     use Symfony\Component\RateLimiter\Exception\RateLimitExceededException;
     use Symfony\Component\Routing\Attribute\Route;

    @@ -23,6 +24,7 @@ final class ConferenceController extends AbstractController
     {
         public function __construct(
             private EntityManagerInterface $entityManager,
    +        private MessageBusInterface $bus,
         ) {
         }

    @@ -40,7 +42,6 @@ final class ConferenceController extends AbstractController
             Request $request,
             Conference $conference,
             CommentRepository $commentRepository,
    -        SpamChecker $spamChecker,
             #[Autowire('%photo_dir%')] string $photoDir,
             #[MapQueryParameter(options: ['min_range' => 0])] int $offset = 0,
             ?RateLimitExceededException $rateLimitExceeded = null,
    @@ -59,6 +60,7 @@ final class ConferenceController extends AbstractController
                 }

                 $this->entityManager->persist($comment);
    +            $this->entityManager->flush();

                 $context = [
                     'user_ip' => $request->getClientIp(),
    @@ -66,11 +68,7 @@ final class ConferenceController extends AbstractController
                     'referrer' => $request->headers->get('referer'),
                     'permalink' => $request->getUri(),
                 ];
    -            if (2 === $spamChecker->getSpamScore($comment, $context)) {
    -                throw new \RuntimeException('Blatant spam, go away!');
    -            }
    -
    -            $this->entityManager->flush();
    +            $this->bus->dispatch(new CommentMessage($comment->getId(), $context));

                 return $this->redirectToRoute('conference', ['slug' => $conference->getSlug()]);
             }

En lugar de depender del Spam Checker, ahora enviamos un mensaje al bus. El manejador entonces decide qué hacer con él.

Hemos logrado algo inesperado. Hemos desacoplado nuestro controlador del Spam Checker y hemos movido la lógica a una nueva clase, el manejador. Es un caso de uso perfecto para el bus. Prueba el código, funciona. Todo se sigue haciendo sincrónicamente, pero el código probablemente ya sea "mejor".

Volviéndonos asíncronos de verdad
-----------------------------------

Por defecto, los manejadores son llamados sincrónicamente. Para ser asíncronos, es necesario configurar explícitamente qué cola utilizar para cada manejador en el fichero de configuración ``config/packages/messenger.yaml``:

.. code-block:: diff
    :caption: patch_file

    --- i/config/packages/messenger.yaml
    +++ w/config/packages/messenger.yaml
    @@ -16,4 +16,4 @@ messenger:
             Symfony\Component\Notifier\Message\SmsMessage: async

             # Route your messages to the transports
    -        # 'App\Message\YourMessage': async
    +        App\Message\CommentMessage: async

La configuración le dice al bus que envíe instancias de ``App\Message\CommentMessage`` a la cola ``async``, que está definida por un DSN (``MESSENGER_TRANSPORT_DSN``), que apunta a Doctrine como está configurado en ``.env``. En pocas palabras, estamos usando PostgreSQL como una cola para nuestros mensajes.

.. tip::

    Por detrás, Symfony utiliza el sistema de publicación, de alto rendimiento, escalable y transaccional de PostgreSQL (``LISTEN``/``NOTIFY``). También puedes leer el capítulo RabbitMQ si deseas utilizarlo en lugar de PostgreSQL como intermediario de mensajes.

.. index::
    single: Test;Messenger
Las pruebas funcionales no necesitan almacenar los mensajes en la base de datos. En su lugar, usa un transporte en memoria en el entorno ``test``:

.. code-block:: diff
    :caption: patch_file

    --- i/config/packages/messenger.yaml
    +++ w/config/packages/messenger.yaml
    @@ -17,3 +17,8 @@ messenger:

             # Route your messages to the transports
             App\Message\CommentMessage: async
    +
    +when@test:
    +    messenger:
    +        transports:
    +            async: 'in-memory://'

Los mensajes enviados a un transporte en memoria se pueden inspeccionar desde las pruebas. Comprueba que el envío de un comentario manda un mensaje al transporte ``async``:

.. code-block:: diff
    :caption: patch_file

    --- i/tests/Controller/ConferenceControllerTest.php
    +++ w/tests/Controller/ConferenceControllerTest.php
    @@ -5,6 +5,7 @@ namespace App\Tests\Controller;
     use App\Enum\CommentState;
     use App\Factory\CommentFactory;
     use App\Factory\ConferenceFactory;
    +use App\Message\CommentMessage;
     use App\Repository\CommentRepository;
     use Doctrine\ORM\EntityManagerInterface;
     use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
    @@ -40,6 +41,7 @@ class ConferenceControllerTest extends WebTestCase
                 'comment[photo]' => dirname(__DIR__, 2).'/public/images/under-construction.gif',
             ]);
             $this->assertResponseRedirects();
    +        $this->assertQueuedMessageCount(1, 'async', CommentMessage::class);

             // simulate comment validation
             $comment = self::getContainer()->get(CommentRepository::class)->findOneByEmail($email);

Una prueba también puede procesar los mensajes en cola llamando a ``consumeQueuedMessages('async')``; esto ejecuta un *worker* real, por lo que cualquier fallo de un manejador hace que la prueba falle.

Consumiendo mensajes
--------------------

Si intentas enviar un nuevo comentario, ya no se llamará al verificador de spam. En su lugar, un mensaje está esperando en la cola, listo para ser consumido por algunos procesos.

.. index::
    single: Command;messenger:show

Lista los mensajes pendientes del transporte ``async`` para confirmarlo:

.. code-block:: terminal
    :class: ignore

    $ symfony console messenger:show async

Pasa el ID de un mensaje como segundo argumento para ver sus detalles.

.. index::
    single: Command;messenger:consume

Como te puedes imaginar, Symfony viene con un comando de consumidor. Ejecútalo ahora:

.. code-block:: terminal
    :class: ignore

    $ symfony console messenger:consume async -vv

Debe consumir inmediatamente el mensaje despachado para el comentario enviado:

.. code-block:: text
    :class: ignore

     [OK] Consuming messages from transports "async".

     // The worker will automatically exit once it has received a stop signal via the messenger:stop-workers command.

     // Quit the worker with CONTROL-C.

    11:30:20 INFO      [messenger] Received message App\Message\CommentMessage ["message" => App\Message\CommentMessage^ { …},"class" => "App\Message\CommentMessage"]
    11:30:20 INFO      [http_client] Request: "POST https://api.openai.com/v1/responses"
    11:30:20 INFO      [http_client] Response: "200 https://api.openai.com/v1/responses"
    11:30:20 INFO      [messenger] Message App\Message\CommentMessage handled by App\MessageHandler\CommentMessageHandler::__invoke ["message" => App\Message\CommentMessage^ { …},"class" => "App\Message\CommentMessage","handler" => "App\MessageHandler\CommentMessageHandler::__invoke"]
    11:30:20 INFO      [messenger] App\Message\CommentMessage was handled successfully (acknowledging to transport). ["message" => App\Message\CommentMessage^ { …},"class" => "App\Message\CommentMessage"]

La actividad del consumidor de mensajes se registra, pero obtendrás información en tiempo real en la consola si le pasas el parámetro ``-vv``. Incluso deberías ser capaz de detectar la llamada a la API de OpenAI.

Para detener al consumidor, pulsa ``Ctrl+C``.

Ejecutando *workers* en segundo plano
-------------------------------------

En lugar de lanzar al consumidor cada vez que publicamos un comentario y detenerlo inmediatamente después, queremos ejecutarlo continuamente sin tener demasiadas ventanas de terminal o pestañas abiertas.

Symfony CLI puede administrar dichos procesos en segundo plano, llamados *workers* (trabajadores), junto con el servidor web local. Se declaran en el archivo ``.symfony.local.yaml`` en la raíz del proyecto, que ya contiene un *worker* para el transporte ``async``; descoméntalo:

.. index::
    single: Command;messenger:consume
    single: Symfony CLI;Workers

.. code-block:: diff
    :caption: patch_file

    --- i/.symfony.local.yaml
    +++ w/.symfony.local.yaml
    @@ -7,6 +7,6 @@ http:
     # Processes that automatically run with the server (https://symfony.com/doc/current/setup/symfony_cli.html#configuring-workers)
     workers:
         # Consume async messages, and restart the worker when the code changes
    -    #messenger_consume_async:
    -    #    cmd: ['symfony', 'console', 'messenger:consume', 'async']
    -    #    watch: ['config', 'src', 'templates', 'vendor/composer/installed.json']
    +    messenger_consume_async:
    +        cmd: ['symfony', 'console', 'messenger:consume', 'async']
    +        watch: ['config', 'src', 'templates', 'vendor/composer/installed.json']

La opción ``watch`` le dice a Symfony CLI que el comando debe ser reiniciado siempre que haya un cambio en el sistema de archivos en los directorios ``config/``, ``src/``, ``templates/`` o ``vendor/``.

Reinicia el servidor web para que arranque el *worker* junto con él:

.. code-block:: terminal

    $ symfony server:stop
    $ symfony server:start -d

Si el consumidor dejara de trabajar por alguna razón (por quedarse sin memoria, por un fallo...), se reiniciará automáticamente. Y si el consumidor falla demasiado rápido, el comando Symfony desistirá de reiniciarlo.

.. index::
    single: Symfony CLI;server:log

Usando ``symfony server:log`` los registros generados se unirán a todos los demás registros procedentes de PHP, el servidor web y la aplicación:

.. code-block:: terminal
    :class: ignore

    $ symfony server:log

.. index::
    single: Command;messenger:consume
    single: Symfony CLI;server:status

Utiliza el comando ``server:status`` para listar todos los *workers* en segundo plano pertenecientes al proyecto actual:

.. code-block:: terminal
    :class: ignore

    $ symfony server:status

    Local Web Server
        Listening on https://127.0.0.1:8000

    Workers
        PID 15774: symfony console messenger:consume async (watching config/, src/, templates/, vendor/composer/installed.json)

Los *workers* se detienen con el servidor web.

Reintentando cuando los mensajes fallan
---------------------------------------

¿Qué pasa si la base de datos se cae mientras se consume un mensaje? Las personas que envían comentarios no notarán nada, pero el mensaje falla y el spam no se controla.

Messenger tiene un mecanismo de reintento para cuando ocurre una excepción mientras se maneja un mensaje:

.. code-block:: yaml
    :caption: config/packages/messenger.yaml
    :emphasize-lines: 2,7-9
    :class: ignore

    messenger:
        failure_transport: failed

        transports:
            # https://symfony.com/doc/current/messenger.html#transport-configuration
            async: '%env(MESSENGER_TRANSPORT_DSN)%'
            failed:
                dsn: 'doctrine://default?queue_name=failed'
                sign: true
            # sync: 'sync://'

.. index::
    single: Command;messenger:failed:show
    single: Command;messenger:failed:retry

Si ocurre un problema mientras se maneja un mensaje, el consumidor volverá a intentarlo 3 veces (la estrategia de reintento predeterminada) antes de darse por vencido. Pero en lugar de descartar el mensaje, lo almacenará permanentemente en la cola ``failed``. La opción ``sign`` hace que Messenger firme estos mensajes, de modo que se rechaza un mensaje que haya sido manipulado mientras esperaba en la base de datos.

Inspecciona los mensajes fallidos y vuelve a intentarlo mediante los siguientes comandos:

.. code-block:: terminal
    :class: ignore

    $ symfony console messenger:failed:show

    $ symfony console messenger:failed:retry

Ejecutando *workers* en Upsun
------------------------------------

.. index::
    single: Upsun;Workers
    single: Workers

Para consumir mensajes de PostgreSQL, necesitamos ejecutar el comando ``messenger:consume`` continuamente. En Upsun, este es el rol de un *worker*:

.. code-block:: yaml
    :caption: .upsun/config.yaml
    :emphasize-lines: 1,5
    :class: ignore

    workers:
        messenger:
            commands:
                # Consume "async" messages (as configured in the routing section of config/packages/messenger.yaml)
                start: symfony console --time-limit=3600 --memory-limit=64M messenger:consume async

Al igual que hace el comando Symfony, Upsun también gestiona los reinicios y los registros.

.. tip::

    Comprobar si un comentario es spam consiste sobre todo en esperar la respuesta del modelo de IA. Para gestionar varios mensajes a la vez en un mismo *worker*, instala el paquete ``amphp/parallel`` y añade la opción ``--concurrency=4`` al comando ``messenger:consume``.

.. index::
    single: Symfony CLI;cloud:log

Para obtener *logs* de un *worker*, usa:

.. code-block:: terminal
    :class: ignore

    $ symfony cloud:log --worker=messenger all

.. sidebar:: Yendo más allá

    * `Tutorial de SymfonyCasts Messenger`_ ;

    * La arquitectura del `Enterprise service bus`_ y el `patrón CQRS`_ ;

    * La `documentación de Symfony Messenger`_ ;

.. _`Tutorial de SymfonyCasts Messenger`: https://symfonycasts.com/screencast/messenger
.. _`Enterprise service bus`: https://en.wikipedia.org/wiki/Enterprise_service_bus
.. _`patrón CQRS`: https://martinfowler.com/bliki/CQRS.html
.. _`documentación de Symfony Messenger`: https://symfony.com/doc/current/messenger.html
