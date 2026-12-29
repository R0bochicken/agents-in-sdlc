---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、特定の作業を効果的に進めるための指示、ベスト プラクティス、コーディング パターン、ドメイン知識を Copilot に与えます。チームの専門知識を再利用可能なエージェントとして形式化できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングに従うセキュリティ エージェント、一貫したテスト パターンを保つテスト エージェントを作成できます。

カスタム エージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門性、指示を定義する Markdown プロンプトが含まれます。

### カスタム エージェントとエージェント スキルの違い

カスタム エージェントと[エージェント スキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。簡潔に言うと、**カスタム エージェントは作業者、スキルはツール**です。

カスタム エージェントは独自のコンテキスト ウィンドウを持ち、作業の一環としてスキルやほかのエージェントを調整します。この演習では、アクセシビリティ エージェントがガイドラインに沿ってサイトをレビュー、更新します。その際に、プルリクエストのワークフロー スキルやテストを実行、管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI を使うほかの場面と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次のことを行います。

- カスタム エージェントの定義方法を確認する。
- カスタム エージェントにタスクを割り当てる。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての人がクラウドファンディング サイトを利用できるようにしたいと考えています。現在のダーク テーマは、文字色と背景色のコントラストが十分でなく、読みにくいという利用者の声が寄せられています。デザイン チームは、切り替え可能なハイ コントラスト モードを求めています。

アクセシビリティは重要なので、カスタム エージェントを使って機能をすばやく実装します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ向けのカスタム エージェントが用意されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを確認します。アクセシブルな Web サイトのコードを生成する際の責任、ベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある問題が記載されています。

## Issue を作成して割り当てる

ミッション コントロールでは、エージェントにタスクを割り当て、進行状況を監視し、追加の指示を出せます。まず、ハイ コントラスト モードを実装する Issue を Copilot に割り当てます。

1. リポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![カスタム エージェントを選択する画面](../../../_images/shared-assign-copilot.png)

9. 一覧から **Accessibility agent** を選択します。
10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた GitHub Copilot のカスタム エージェントを確認しました。チームの専門知識や標準を再利用可能なエージェントとして定義できます。

次の内容を確認しました。

- カスタム エージェントの定義方法。
- カスタム エージェントにタスクを割り当てる方法。

Copilot がハイ コントラスト モードを実装している間に、次は[エージェント セッションの監視と誘導][next-lesson]を行います。

## リソース

- [カスタム エージェントについて][custom-agents]
- [組織でカスタム エージェントを利用する準備][org-custom-agents]
- [エンタープライズでカスタム エージェントを利用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot クラウド エージェント][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
