---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、GitHub Copilot クラウド エージェントに、ユーザー エクスペリエンスの改善や機能追加に関する 3 つのタスクを依頼しました。クラウド エージェントは非同期かつ自律的に動作しますが、タスクの監視も重要です。

GitHub.com の[エージェント ページ][agents-page]など、クラウド エージェントに割り当てたタスクを管理するツールがあります。ミッション コントロールでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を出したりできます。

このレッスンでは、次のことを行います。

- エージェント ページでクラウド エージェントのタスクを監視する。
- 実行中のセッションに指示を出し、機能を追加で依頼する。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに更新中なので、エージェントを誘導し、ハイ コントラストとライト モードの両方を追加してもらいます。

## Copilot クラウド エージェントのタスクを確認する

Copilot クラウド エージェントに割り当てたタスクの状況を確認します。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側のペインに表示されるタスクを確認します。コードのドキュメント化、ゲームを更新する API の生成、Web サイトへのハイ コントラスト モード追加など、割り当てたタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。コードのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスクを完了するための各種手順などが含まれます。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインで、PR と変更されたファイルを確認します。

## クラウド エージェントに追加の指示を出す

進行中のタスクを確認したので、ハイ コントラスト モードに加えてライト モードも実装するよう依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。Copilot が付けたタイトルや作業状況によって表示は異なります。

    ![ミッション コントロールに表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![アクティブなクラウド エージェント セッションへの追加指示を示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業に反映することを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。送信時に進めていた手順が完了した後、新しい依頼を作業に取り込みます。

完了まで数分かかるため、ここまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot クラウド エージェントのタスクを監視、誘導するための中心的な場所である Copilot エージェント ページを確認しました。進行中および完了済みのタスクを追跡し、作業内容をレビューし、進行中のセッションに追加の指示を出せます。

次の内容を確認しました。

- ミッション コントロールとエージェント ページでタスクを監視する。
- 進行中のセッションに指示し、機能を追加する。

アクセシビリティ機能の作業が進む間に、次は Copilot が作成したプルリクエストを[反復して改善][next-lesson]します。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
