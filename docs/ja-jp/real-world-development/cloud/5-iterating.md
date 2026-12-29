---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

このワークショップでは、ユーザー エクスペリエンスと機能を改善する複数のタスクを GitHub Copilot に依頼しました。コードへのドキュメント追加、関連ゲーム機能の作成、ハイ コントラストとライト モードを含むアクセシビリティ機能を確認し、必要に応じて Copilot に改善を依頼します。

## 作業をレビューする

### シナリオ

生成 AI を使っても、ソフトウェア設計や DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について Copilot の提案を確認します。

## GitHub Copilot クラウド エージェントのセキュリティ

Copilot クラウド エージェントは非同期で、監視されずにタスクを実行します。安全性を保つため、次の制約があります。

- Copilot はリポジトリへの読み取りアクセスと、作業用ブランチへの書き込みアクセスのみを持ちます。
- クラウド エージェントは GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions ワークフローの実行には、人間による承認が必要です。
- 既定では、[外部リソースへのアクセス][agent-firewall]は MCP サーバーを含めて制限されています。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために Copilot クラウド エージェントが作成した最初のプルリクエスト (PR) を、GitHub.com の標準の PR 画面で確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。既定で外部リソースや MCP サーバーへのアクセスが制限されるため、これは想定どおりです。必要に応じて、[クラウド エージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** など、同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。完了まで数分待ちます。

4. PR の準備ができたら、**Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc doc comment などが追加されたコードを確認します。具体的な変更内容は異なります。演習 2 で確認した指示ファイルに由来する TSDoc、TypeScript 規約、コメント ヘッダーを確認してください。
6. **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されます。単一 Astro アプリのプロジェクト チェックが成功するまで数分待ちます。

## GitHub Copilot に変更を依頼する

PR やコードへのコメントで **@copilot** にメンションすると、Copilot に変更を依頼できます。生成結果は確定的ではないため、依頼文を一つに限定する必要はありません。たとえば、次のように依頼できます。

- 各コード ファイルの先頭に、役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. PR のコメントで **@copilot** にメンションし、生成されたドキュメントの修正を依頼します。上記の例や、ほかの希望を使ってください。
2. **View Session** を選択して Copilot の作業を確認します。更新用に新しいセッションが開始されます。
3. **Back to pull request** を選択して PR に戻ります。

    ![Back to pull request ボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブで変更をレビューします。

納得できるまで反復できます。問題がなければ、ドラフト PR をレビュー可能な状態にして `main` にマージします。

![PR をレビュー可能な状態にする画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue のために Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示があることを確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録されます。単一 Astro アプリのチェックが成功するまで待ちます。
9. **任意:** Codespace で Copilot が作成したブランチに切り替え、関連ゲーム機能を手動でテストできます。`<branch-name>` を実際のブランチ名 (例: **copilot/fix-8**) に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。クラウド エージェントにコメントで追加変更を依頼することもできます。たとえば、表示する関連ゲームの数を調整したり、カスタム指示を更新する前に割り当てた Issue について、コメント ヘッダーや TSDoc doc comment を追加するよう依頼できます。PR の **Conversation** タブにコメントすると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で追加依頼したライト モードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。完了まで数分待ちます。

4. **Files changed** タブで生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - 表示モードを切り替える UI コンポーネント
   - ユーザー設定の保存に使う local storage
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript / TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されます。単一 Astro アプリのチェックが成功するまで待ちます。
10. **任意:** Codespace で Copilot が作成したブランチに切り替え、アプリを起動してハイ コントラストとライト モードをテストします。ページを再読み込みしても設定が保持されることを確認してください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

アクセシビリティ エージェントは、ガイドラインに沿ってこれらの機能を実装しました。問題や改善点があれば、前の PR と同様に **@copilot** にコメントして修正を依頼できます。

## 任意の演習 — 作業の委任を続ける

クラウド エージェントに実際のバックログ項目を任せ、その間に別の作業を進める方法を練習しましょう。リポジトリに Issue をいくつか作成し、Copilot に割り当てます。たとえば、次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

クラウド エージェントのワークショップを完了しました。これらのレッスンを通して、次のことを行いました。

- リポジトリに用意されたカスタム指示ファイルを確認し、クラウド エージェントの出力への影響を学んだ。
- Issue を Copilot クラウド エージェントに割り当て、環境の準備、計画、非同期の実行を確認した。
- アクセシビリティ向けのカスタム エージェントを作成、使用し、ハイ コントラストとライト モードの切り替えを追加した。
- Copilot エージェント ページをミッション コントロールとして使い、セッションを監視、誘導した。
- Copilot のプルリクエストをレビューして反復し、**@copilot** に変更を依頼し、ワークフローを承認した。

## 振り返りと次のステップ

クラウド エージェントのワークショップを完了しました。ほかのワークショップでは、次の内容を体験できます。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — Copilot Chat のエージェント モードと MCP 統合を IDE で体験します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan / Autopilot モード、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、クラウド エージェントに戻る任意の `/delegate` ブリッジを使って、ターミナルから 2 つの変更をレビュー、デリバリーします。

自分のリポジトリで、次の案も試してください。

- リファクタリングやテスト カバレッジに関する Issue をクラウド エージェントに割り当てる。
- 別の領域向けにカスタム エージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot クラウド エージェントのファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの監視と管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
