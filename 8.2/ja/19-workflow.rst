ワークフローを使って判定する
==========================================

.. index::
    single: Components;Workflow
    single: Workflow

モデルが状態を持つことはよくあります。今はコメントの状態はスパムチェッカーからしか変わりませんが、他の状態の追加を検討してみましょう。

スパムチェックの後に、Webサイトの管理者が全てのコメントをモデレートしたいとしましょう。このプロセスは次の行のようなものです:

* ユーザーがコメントを追加した際の ``submitted`` 状態から始めましょう;

* スパムチェッカーにコメントを分析させ、 ``potential_spam``, ``ham`` (スパムでないメール), ``rejected`` のいずれかの状態にスイッチさせるようにしましょう;

* リジェクトされなければ、Webサイトの管理者がコメントを ``published`` もしくは ``rejected`` の状態に変更するのを待ちましょう。

ロジックを実装するのはそれほど複雑ではありませんが、さらにルールを追加することで複雑になることもあります。ロジックを自分でコーディングするのではなく、Symfony ワークフローコンポーネントを使用してみます:

.. code-block:: terminal

    $ symfony composer req workflow

ワークフローを記述する
---------------------------------

.. index::
    single: Attributes;AsWorkflow
    single: Attributes;Transition

まず、新しい状態を enum に追加します:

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

次に、コメントワークフローを、それを使用するコードのそばに PHP クラスとして記述します:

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

``#[AsWorkflow]`` アトリビュートは、このクラスを ``comment`` という名前のワークフロー（クラス名から ``Workflow`` サフィックスを除いたもの）にします。これは *ステートマシン* です: コメントは常にちょうど 1 つの場所(place)にあります。 ``Comment`` オブジェクトをサポートし、 ``getState()`` と ``setState()`` メソッドを介して、現在の場所を ``state`` プロパティに保存します。監査証跡(audit trail)はすべての遷移をログに記録します。

各クラス定数は 1 つの遷移(transition)を定義します: 定数の値は遷移の名前で、 ``#[Transition]`` アトリビュートは遷移元と遷移先を示します。 ``places`` 引数は、ワークフローの場所が ``CommentState`` enum のケースであることを示します: Symfony は遷移がそれらだけを使用していることをチェックし、最初のケースである ``Submitted`` が初期の場所になります。

最後に、 ``WorkflowTrait`` によって、 ``can()`` や ``apply()`` のようなワークフローのメソッドがクラス自体で使えるようになります。

.. index::
    single: Command;workflow:dump

ワークフローをバリデートするために、Mermaid 形式で視覚的な表現を生成します:

.. code-block:: terminal

    $ symfony console workflow:dump comment --dump-format=mermaid

出力を `Mermaid Live Editor`_ に貼り付けるとレンダリングできます。GitHub や GitLab も、Markdown ファイル内の Mermaid ダイアグラムをネイティブにレンダリングします:

.. image:: images/workflow.png
    :align: center

ワークフローを使用する
---------------------------------

現在のメッセージハンドラーのロジックをワークフローに置き換えます:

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

新しいロジックは以下のようになります:

* メッセージ内のコメントにおいて、``accept`` 遷移が可能であれば、スパムチェックを行います;

* 結果に応じた正しい状態遷移を選んでください;

* ``setState()`` メソッドを介して、コメントを更新するための ``apply()`` を呼んでください;

* ``flush()`` を呼び、データベースに変更をコミットしてください;

* ワークフローの再遷移を許容させるため、メッセージを再ディスパッチしてください。

管理者のバリデーションはまだ実装していないので、メッセージの取得実行をすると "コメントメッセージを削除します" とログが吐かれます。

次の章までに自動バリデーションを実装しましょう:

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

``symfony server:log`` を実行し、フロントエンドでコメントが追加し、順々に状態が遷移することを確認してください。

オートコンフィギュレーションを知る
----------------------------------------

.. index::
    single: Autoconfiguration
    single: Command;debug:autoconfiguration
    single: Container;Debug
    single: Debug;Container

Symfony に ``CommentWorkflow`` のことを一度も伝えていませんが、メッセージハンドラーはコンストラクタでそれを受け取っています。 ``src/`` 配下の他のクラスと同様にこれはサービスであり、コンテナはコンストラクタの引数の型をもとに *オートワイヤリング* (autowire) します。

その特別な役割は *オートコンフィギュレーション* (autoconfiguration) によるものです: アトリビュートを追加する（またはインターフェースを実装する）だけで、ある機能のためにサービスを設定できます。 ``#[AsWorkflow]`` はクラスを ``comment`` ワークフローとして登録します。前のステップで ``#[AsMessageHandler]`` がメッセージハンドラーを登録したのと同じです。

``debug:autoconfiguration`` コマンドは、オートコンフィギュレーションを引き起こすアトリビュートとインターフェースを一覧表示します。引数を渡すと、キーワードに一致するものだけを表示します:

.. code-block:: terminal
    :class: ignore

    $ symfony console debug:autoconfiguration workflow

    Autoconfiguration
    =================

     (only showing rules matching workflow)

     An autoconfigured service is also configured by the following attributes, when they are used on its class or on one of its members.

     Symfony\Component\Workflow\Attribute\AsWorkflow
       Defines a workflow or a state machine from a class.

引数なしで実行すると、自分のクラスで使用できるすべてのアトリビュートとインターフェースを知ることができます。

.. sidebar:: より深く学ぶために

    * `ワークフローとステートマシーン`_ に関しての説明と、どちらを使うかについて;

    * `Symfony ワークフローのドキュメント`_.

.. _`Mermaid Live Editor`: https://mermaid.live/
.. _`ワークフローとステートマシーン`: https://symfony.com/doc/current/workflow/workflow-and-state-machine.html
.. _`Symfony ワークフローのドキュメント`: https://symfony.com/doc/current/workflow.html
