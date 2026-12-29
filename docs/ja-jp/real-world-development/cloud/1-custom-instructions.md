---
title: "演習 1 - カスタム指示 (クラウド エージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウド エージェント →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知ってほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使えば、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスを指定した指示ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体で適用する規約を追加する。

> [!NOTE]
> VS Code や CLI の場合とは異なり、この演習ではプロンプトの変更前後をリアルタイムで比較しません。Copilot クラウド エージェントは GitHub Issue に対して非同期に作業するため、指示ファイルの影響を並べて確認するのは困難です。後の演習で、クラウド エージェントが作成したプルリクエストをレビューするときに確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインがあります。

- データ レイヤーには必ずユニット テストを用意する。
- UI はダーク モードにし、現代的な外観にする。
- TSDoc の doc comment でコードを文書化する。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加する。

指示ファイルを使い、Copilot がこれらの方針に沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件などのコンテキストを Copilot に伝えられます。リポジトリ全体、または特定の種類のファイルに適用する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての** Copilot リクエストに送信される単一の指示ファイルです。技術スタック、プロジェクトの概要、一般的なベスト プラクティスなど、ほとんどの依頼に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式に適用する指示ファイルです。TypeScript などの言語や、UI コンポーネント、ユニット テストの作成方法を指定できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot クラウド エージェントは、コード生成時にリポジトリ レベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルにも対応しています。[対応する指示ファイル][custom-instructions-support]を確認してください。

### 指示ファイルを管理するためのベスト プラクティス

この演習では指示ファイルの作成方法をすべて扱いませんが、サンプル プロジェクトには一般的な方法が示されています。

- `copilot-instructions.md` には、作成するもの、プロジェクト構造、全体的なコーディング規約など、プロジェクト レベルの情報を記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなど、ファイル形式や特定のタスク向けの指示を記載します。
- 自然な言葉で、明確なガイダンスと例を示します。

指示ファイルの作成方法は 1 つではありません。試行しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを充実させることをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で操作方法が異なります。必要な場合は、その環境のレッスンで説明します。
>
> テンプレートを探している場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針もあり、Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` を確認します。この glob は適用対象を定めます。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. ユニット テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで確認します。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクト ファイルへのリンクがあります。パスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング規約がありますが、コード内のドキュメント化はまだ指定されていません。次に、TSDoc の doc comment とファイル ヘッダーの規則を追加します。

## リポジトリ規約を追加する

新しいブランチを作成します。クラウド エージェントは Issue の対象ブランチにある指示を読み取りますが、ここでは変更を整理してコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に伝えるファイルです。コーディング規約を追加して、提案の質を高めます。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在は、生成された helper に doc comment がない理由と同様、コード内のドキュメント化に関する規則がありません。
3. 既存の規約の直後に次の Markdown を追加し、ファイル ヘッダーと TSDoc doc comment を要求します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルは、リポジトリ全体に適用する `.github/copilot-instructions.md` と、言語、ファイル形式、タスクに適用する `*.instructions.md` のどちらにも作成できます。doc comment の規則のようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載します。

## 指示の更新後にプロンプトを再実行する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を開き、Copilot が対象ファイルに集中できるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されたことを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に、次のような TSDoc コメントが付いたことを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト規約を Copilot に伝え、次の演習で使う実際のコードに適用しました。

## 指示と変更をコミットしてブランチをプッシュする

指示ファイルもほかのアセットと同様に、ソース管理で管理します。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 更新内容と helper があることを確認します。

   ```bash
   git status
   ```

3. 指示の更新と Copilot が helper 用に変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、GitHub.com で `main` に向けたプルリクエストを作成し、バックログのドキュメント規約 Issue に関連付けます。GitHub ツールはプロジェクトに接続済みなので、Copilot に Issue を探して PR を作成し、マージするよう依頼できます。

> [!NOTE]
> この演習では、Copilot に GitHub 上の操作を依頼します。初めて GitHub ツールを使う際、VS Code から GitHub へのサインインを求められることがあります。画面の指示に従って認証してください。後の演習では、この接続で使われる Model Context Protocol について学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント ピッカーで **Agent** を選択します。
3. 指示ファイル更新の Issue を探し、現在のブランチから PR を作成して、指示の変更と今後のフィルタリング作業に向けた publishers helper の追加を説明するよう依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. GitHub 操作の許可を求められたら、内容を確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージを依頼し、ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェル コマンドの実行許可を求められたら、内容を確認して適切な場合に **Allow** を選択します。

これで、GitHub Copilot の支援を受けてプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code で次の作業を行いました。

- 既存の指示を使ったコード生成プロンプトを送り、Copilot の出力を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加した。
- 同じプロンプトを再実行し、更新された規約が提案コードに反映されることを確認した。
- 次の演習で使えるよう、指示と helper の変更を `main` にコミットした。

次は、[エージェント モード][next-lesson]を使って Copilot にサイトの機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
