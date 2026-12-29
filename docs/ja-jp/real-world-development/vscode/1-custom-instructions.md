---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法で進める必要があるタスクや、Copilot に知ってほしい背景情報がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の方法を Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスを指定した指示ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約を Copilot に伝える方法を確認する。
- 現在の指示で publishers helper を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加する。
- 同じプロンプトをもう一度送り、生成コードに新しい規約が反映されることを確認する。
- 指示の変更とフィルタリングの基礎となる変更を `main` にコミットし、次の演習で使えるようにする。

> [!CAUTION]
> 生成コードが設定した規約から外れることがあります。Copilot の出力は確率的です。変更前後の動作の傾向を確認することが目的であり、文字単位で同じ出力になることではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインがあります。

- データ レイヤーには必ずユニット テストを用意する。
- UI はダーク モードにし、現代的な外観にする。
- TSDoc doc comment でコードを文書化する。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加する。

指示ファイルを使い、Copilot がこれらの方針に沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件などのコンテキストを Copilot に伝えられます。リポジトリ全体、または特定の種類のファイルに適用する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストとともに Copilot に送信される単一ファイルです。技術スタック、作成するもの、ベスト プラクティスなど、ほとんどの依頼に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式に適用するファイルです。TypeScript などの言語や、UI コンポーネント、ユニット テストの作成方法を指定できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウド エージェントは、コード生成時にリポジトリ レベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルにも対応しています。[対応する指示ファイル][custom-instructions-support]を確認してください。

### 指示ファイルを管理するためのベスト プラクティス

この演習では指示ファイルの作成方法をすべて扱いませんが、サンプル プロジェクトには一般的な方法が示されています。

- `copilot-instructions.md` には、プロジェクトの概要、構造、全体的なコーディング規約などを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなど、ファイル形式やタスク固有の指示を記載します。
- 自然な言葉を使い、明確なガイダンスと例を示します。

指示ファイルの作成方法は 1 つではありません。試行しながらプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを充実させることをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]などの指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、環境ごとに方法が異なります。必要な場合は該当するレッスンで説明します。
>
> テンプレートを探している場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリには中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針もあります。
3. `.github/instructions` フォルダーを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` を確認します。この glob は適用対象を定めます。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. ユニット テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで確認します。`unit-tests.instructions.md` などの指示ファイルや既存ファイルへのリンクがあります。パスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング規約がありますが、コード内のドキュメント化はまだ指定されていません。次に TSDoc doc comment とファイル ヘッダーの規則を追加します。

## 変更用のブランチを作成する

変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の手順を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

カスタム指示の影響を確認するため、まず現在の指示ファイルを使ってプロンプトを送信します。後で指示を更新し、同じプロンプトをもう一度送ります。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを取得できるようにします。
2. `src/lib/publishers.ts` を開き、helper の配置先を Copilot に示します。
3. Chat ビューのエージェント選択から **Agent** を選び、ファイルを変更できるようにします。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べて変更を適用します。helper とテストなど、複数ファイルに変更が及ぶ場合があります。
6. 提案された helper が、Drizzle のデータ レイヤー規約に従い、最初の引数として `db` クライアントを受け取る型付き関数であることを確認します。この規約は `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` に記載されています。
7. 提案コードに TSDoc doc comment とファイル コメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。指示を更新した後に一貫性が向上することがポイントです。

## リポジトリ規約を追加する

`.github/copilot-instructions.md` は、プロジェクト全体の情報を Copilot に提供します。コーディング規約を追加します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近の **Code formatting requirements** セクションを探します。現在はコード内のドキュメント化に関する規則がありません。
3. 既存の規約の直後に次の行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで学んだように、リポジトリ全体の指示は `.github/copilot-instructions.md` に、言語、ファイル形式、タスク固有の指示は `*.instructions.md` に記載できます。doc comment の規則のようなプロジェクト全体の標準は、リポジトリ レベルのファイルに適しています。

## プロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を開き、Copilot が正しいファイルに注目できるようにします。
3. **同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト規約を Copilot に伝え、次の演習で使うコードに適用しました。

## 指示とブランチをコミットしてプッシュする

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 指示と helper の変更があることを確認します。

   ```bash
   git status
   ```

3. 指示の更新と helper 用に Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、GitHub.com で `main` 向けのプルリクエストを作成し、バックログのドキュメント規約 Issue に関連付けます。Copilot に Issue の検索、PR の作成、マージを依頼できます。

> [!NOTE]
> この演習では初めて Copilot に GitHub 操作を依頼します。GitHub ツールはテンプレートで設定済みですが、初回使用時に VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従ってください。後の演習では、この接続で使われる Model Context Protocol について学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Chat ビューを開き、エージェント ピッカーで **Agent** を選択します。
3. 指示ファイルの更新に関連する Issue を探し、現在のブランチから PR を作成します。指示の更新と、今後のフィルタリング作業に向けた publishers helper の追加を説明するよう依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を検索して PR を作成します。
5. GitHub 操作の許可を求められたら、内容を確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを送り、PR をマージしてローカル ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェル コマンドの実行許可を求められたら、内容を確認して適切な場合に **Allow** を選択します。

これで、GitHub Copilot の支援を受けてプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code で次の作業を行いました。

- 既存の指示でコード生成プロンプトを送り、提案を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加した。
- 同じプロンプトを再実行し、新しい規約がコードに反映されることを確認した。
- 次の演習で使えるよう、指示と helper の変更を `main` にコミットした。

次は、[エージェント モード][next-lesson]で Copilot にコードベース全体の機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
