---
title: "演習 2 - GitHub Copilot クラウド エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織が、未解決のセキュリティ問題、更新が必要なレガシー コード、バックログに残った機能要望などの技術的負債を抱えています。GitHub Copilot のクラウド エージェントは、コードの更新や機能追加などを自律的に実行できます。作業が完了すると、人間がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

この演習では、Copilot クラウド エージェントを使って次のことを行います。

- コード生成環境をカスタマイズする。
- 操作を安全に行うための方法を確認する。
- 範囲を明確にした Issue の重要性を学ぶ。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者は、コードのドキュメントを十分に記述しませんでした。まず、アプリケーション内のすべてのエクスポート関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲームの詳細ページに同じカテゴリのゲームを表示し、ユーザーがさらに閲覧できるようにします。まずは UX の受け入れテストに使える簡易版を求めています。ほかに優先度の高い Issue があるため、この作業は後回しになっています。

このように優先順位が下がりやすい作業は、Copilot クラウド エージェントに適しています。非同期に作業を任せ、ほかの作業を進めてから結果をレビューできます。

## GitHub Copilot クラウド エージェントについて

[GitHub Copilot クラウド エージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][start-session]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備してタスクを開始します。作業中でも完了後でもセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業でも、詳細を確認すると複雑な場合があります。[クラウド エージェントに依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして扱い、段階的に進めて学び、試し、調整します。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習で、カスタム指示が Copilot に与える影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、クラウド エージェントに作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認してください。

リポジトリの GitHub Web UI または Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションで、TypeScript の規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` ファイルに適用されることを確認します。

次のセクションで `Code lacks documentation` Issue をクラウド エージェントに割り当てると、指示ファイルに由来する TSDoc doc comment、TypeScript 規約、コメント ヘッダーを PR で確認できます。後の演習で PR をレビューするときにも取り上げます。

## Copilot クラウド エージェントの開発環境をセットアップする

コードを作るときは、必要なツールや依存関係を使えるように環境を準備します。Copilot にタスクを割り当てる場合も同様です。クラウド エージェントは、作業前に実行する[セットアップ ワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成することで、環境をカスタマイズできます。このワークショップでは、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、単一 Astro アプリ用のマイグレーション済み・シード済み SQLite データベースを使えるように事前設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできるようにする
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを取得します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。手順内でクローンしない場合は、完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub Actions ワークフローと同じ形式ですが、次の点に注目してください。

- `copilot-setup-steps` という 1 つのジョブがあります。これは Copilot が PR に取り組む前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うため、リポジトリの **Actions** タブから手動で実行できます。Copilot の実行を待たずにセットアップをテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く知られていますが、情報が古かったり、ドキュメントが不足していたりするプロジェクトは少なくありません。生産性が下がり、保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメント作成を得意としており、クラウド エージェントに依頼するのに適した Issue です。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しい PR を開きます。表示されない場合は少し待ち、ブラウザーを更新してください。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかることがあります。Copilot は環境を作成し、プロジェクトを分析して、タスクの進め方を決めています。

13. リストと、これから実行されるタスクを確認します。
14. PR のタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態を表示するために、ブラウザーの更新が必要になる場合があります。

16. ライブ セッションを確認します。Copilot はコードを調べて現状を把握し、計画を検討してコードを作成します。

作業には数分かかります。クラウド エージェントの利点は、非同期にタスクを任せてほかの作業を続けられることです。次にもう 1 つのタスクを割り当て、その間にアプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲーム セクションを追加する

クラウド エージェントを使えば、作業を分担できます。デザイン チーム向けの関連ゲーム セクションは短時間で済むかもしれませんが、その時間をほかの作業に使うため、Copilot クラウド エージェントに依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組みます。クラウド エージェントは SWE と同様に作業するため、常に監視する必要はありません。完了後にレビューできます。次はカスタム エージェントを作成して使います。

## まとめと次のステップ

このレッスンでは [GitHub Copilot クラウド エージェント][copilot-agents]を確認しました。Issue を割り当て、非同期に作業を任せることができます。技術的負債への対応、新機能の作成、フレームワーク間のコード移行などに活用できます。

次の内容を確認しました。

- コード生成環境のカスタマイズ。
- 操作を安全に行う方法。
- 範囲を明確にした Issue の重要性。
- Issue を Copilot に割り当てる方法。

クラウド エージェントが作業している間に、次はカスタム エージェントを作成して使います。[Copilot クラウド エージェントは MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示にも対応しています。

## リソース

- [Copilot クラウド エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
