---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数ファイルの変更やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストして、問題をデバッグし、見落としたファイルを見つけて修正する、という作業が続きます。

ここで役立つのが Copilot エージェント モードです。

エージェント モードは IDE でより自律的に動作します。開発者のようにプロジェクト構造を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を修正します。エージェント モードでサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードとクラウド エージェントは異なる体験を提供します。エージェント モードは IDE 内で実行されるため、すばやくやり取りできます。クラウド エージェントはチームの開発者のように非同期で作業し、Issue とプルリクエストを介して連携します。

この演習では、次の方法を学びます。

- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを特定して、複数ファイルを連携して変更する。
- UI とデータ レイヤーにまたがる機能を実装する。
- コードベースにマージする前に、生成された変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で publishers helper を追加しました。Copilot エージェント モードを使って、残りのデータ レイヤー、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Web サイトを表示して現在の機能を確認します。

Tailspin Toys は、ボードゲームを扱うクラウドファンディング サイトです。ゲームの一覧と詳細を表示します。サイトは Astro アプリ 1 つで、ビルド時に静的 HTML を生成します。ページの frontmatter で Drizzle ORM を使ってローカル SQLite データベースに直接クエリし、独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` にあり、インタラクティブな機能には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで単一の Astro 開発サーバーを起動できます。

1. Codespace に戻ります。前の演習後なので、`main` にいるはずです。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザーで開くか確認するダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上で動作する Web サーバーへのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、主な機能を確認します。

- **ホームページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は手順に記載します。

サイトは動作していますが、新しい機能を追加します。まずバックログを確認しましょう。テンプレートからプロジェクトを作成すると Issue のバックログも自動的に作成されています。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント選択から **Agent** を選びます。エージェントは複数ファイルを自律的に計画、変更し、ターミナル コマンドとツールを実行します。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、同様の体験になるよう手順に記載しています。LLM は確率的に動作するため、提案内容が異なる場合があります。これは想定どおりです。

> [!NOTE]
> 確率的な性質により、Copilot が別の MCP コマンドを使うことがありますが、同じタスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって有用な順に Issue を並べてくれます。

## 指示ファイルを確認する

コードを生成する前に、Copilot にコンテキストを伝える指示ファイルを確認します。[ユーザー インターフェイス (UI) 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)には、サイトの機能を追加する際の進め方が記載されています。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加のガイダンスを確認します。アーキテクチャ、コンポーネント設計、テスト容易性、アクセシビリティの原則や、Astro、Tailwind CSS、Drizzle の指示ファイルへのリンクがあります。

> [!TIP]
> 指示ファイルからほかの指示ファイルやプロジェクト ファイルを参照できます。パスは指示ファイルからの相対パスです。複雑な指示を小さく再利用しやすいファイルに分けたり、例やテンプレートを示したりできます。

## フィルタリング機能を実装する

フィルタリングには、アプリケーションに少なくとも 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、成功を確認します。Copilot エージェント モードに作業を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択します。

   ![UI 指示ファイルを追加する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

4. **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づき、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ レイヤー、UI、テストのファイルを見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査している画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は調査、ファイル変更、テスト実行を行うため、完了まで数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。作業が完了すると、すべての変更に対して選択できるようになります。作業中に選択する必要はありません。

7. Copilot に促されたら **Continue** を選択し、テストを実行します。

   ![テスト実行の確認を求める Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。Copilot はコード生成とテストを反復し、エラーがなくなるまで進めます。

   ![完了した Copilot エージェント モードの Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot エージェント モードで Tailspin Toys に機能を追加する方法を確認しました。

- エージェント モードで UI とデータ レイヤーに機能を実装する。
- プロジェクトを調査し、関連ファイルを特定して、連携して変更する。
- コードベースにマージする前に、生成された変更とテストをレビューする。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲームが増えたら、ページネーションが必要になります。学んだ内容を使って、Copilot にサイトのページネーションを依頼してください。既存の指示ファイルを使い、ページ サイズをユーザーが選べるようにするか固定するかを検討し、必要な指示をプロンプトに含めます。希望どおりの実装になるまで Copilot と反復するのは、通常の作業手順です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
