---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルタリング機能を作成しました。プルリクエストを作成する前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する方法を学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot にブラウザーでフィルタリング機能をテストしてもらう。
- ブランチを公開し、フィルタリング作業の PR を作成する。

## Model Context Protocol (MCP) とは

MCP を使うと、エージェントはエディターの外部にあるツールやサービスを利用できます。外部ツールやサービスとやり取りするための標準的な方法です。

![コンテキスト、LLM、MCP サーバーや VS Code 拡張機能のツールと連携するエージェント モードの図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、エージェントは最新情報にアクセスし (resources)、代わりに操作を実行できます (tools)。

ツールとリソースには MCP サーバー経由でアクセスします。サーバーは AI エージェントと外部サービスをつなぎ、既存 API や NPM パッケージなどのローカル ツールとの通信を管理します。各 MCP サーバーは、エージェントが使える別々のツールとリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ、Issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。Web ページへの移動、フォーム入力、ボタンの操作などを行えます。

ほかにも、さまざまなツールやリソースを提供する MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進するために [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> MCP サーバーは、プロジェクトのほかの依存関係と同様に扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティ上の影響を検討します。信頼できるサーバーのみを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` で、この VS Code ワークスペースが使用する MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` 設定はプロジェクト テンプレートに含まれているため、前の演習で Copilot は Issue のバックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot がブラウザーを操作して機能をテストできます。

1. `.vscode/mcp.json` の `github` と並べて `playwright` を追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

`github` サーバーと異なり、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面に表示せず実行します。Codespace には表示用のデスクトップがないため、この指定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストに Playwright を使っているため、必要なブラウザーは通常インストール済みです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要になったときに**起動します。Copilot が初めてサーバーのツールを必要とするとき、VS Code はサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` 設定の上に **Start** が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するよう求められたら、設定を確認して信頼を選択します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot がツールを必要とした時点でサーバーを起動し、信頼を確認します。

## フィルタリング機能をテストする

Playwright MCP サーバーを使うと、エージェントはブラウザーを開き、ページを移動してフィルターを適用し、結果を読み取って要約できます。会話を離れずに機能を確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの [アクセシビリティ ツリー][playwright-mcp-server]を基に動作します。エージェントは支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を扱います。そのため、機能の確認はアクセシビリティの簡易チェックにもなります。

サーバーを接続してアプリを起動したら、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。報告を Issue の受け入れ条件と照らし合わせ、問題があれば追加で質問するか、PR を作成する前に修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で動作している必要があります。開発サーバーを停止していた場合は、プロンプト送信前に再起動してください。Playwright MCP サーバーの初回利用時にブラウザーのダウンロードが必要な場合があります。見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームがレビューできるようプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。

   ![Copilot の変更を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI など、複数の方法で PR を作成できます。ここでは GitHub ツールに接続済みの Copilot に依頼します。関連 Issue を探し、Issue に関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択します。
2. GitHub ツールを使えるよう、エージェント選択で **Agent** を選びます。
3. 次のプロンプトを Copilot に送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、情報の取得や操作を許可します。初回の GitHub ツール使用時に認証を求められる場合があります。
5. Copilot が Issue を探して PR を作成することを確認します。
6. Copilot が作成したリンクを選択して PR をレビューします。まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol と、MCP サーバーが Copilot にツールを追加する方法を学んだ。
- Playwright MCP サーバーをワークスペースに追加した。
- ブラウザーで機能をテストしてからリリースした。
- ブランチを公開し、フィルタリング作業の PR を作成した。

MCP サーバーで機能をテストしました。MCP は Copilot を拡張する方法の 1 つです。次は、アクセシビリティ レビューなどのタスクを効率化する[カスタム エージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
