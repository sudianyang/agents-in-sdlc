---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使う際はコンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報を、参照できるようにします。[指示ファイル][instruction-files]を使って、コード生成の方法を Copilot に伝えます。

この演習では、リポジトリのカスタム指示とパス別の指示がプロジェクト固有の情報、コーディング ガイドライン、ドキュメント標準を伝える方法を確認します。現在の指示のもとでフィルタリング用の publishers ヘルパーを生成し、`.github/copilot-instructions.md` に標準を追加して同じプロンプトを再実行します。その後、指示とヘルパーを `main` にコミットし、次の演習で使えるようにします。

> [!CAUTION]
> Copilot は確率的に動作するため、生成コードが規約から外れる場合があります。この演習では、指示を変更した後の傾向の変化を確認します。出力が文字単位で一致することを期待しないでください。

## 指示ファイル

### シナリオ

Tailspin Toys の開発ガイドラインには、データレイヤーの単体テスト、現代的な印象のダーク モード UI、TSDoc コメントによるコードのドキュメント化、ファイルの先頭に目的を説明するコメント ブロックを加えることが含まれています。指示ファイルを使って Copilot にこれらを伝えます。

### カスタム指示

カスタム指示でコーディング スタイルや要件を伝え、Copilot からより適切な提案やコードを得られます。リポジトリ全体にも、特定のタスクやファイルにも指示を設定できます。

- `.github/copilot-instructions.md` はリポジトリに対する**すべての**リクエストで Copilot に送信され、技術スタックやプロジェクト全体のガイダンスを記述します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などのファイルの種類や、UI コンポーネント、単体テストなど特定のタスク向けの指示を記述します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成に使われ、コード補完や次の編集候補には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` の両方を利用します。AGENTS.md や CLAUDE.md などの指示ファイルもサポートされます。

指示ファイルを管理するときは、`copilot-instructions.md` にプロジェクト全体の概要と規約を記述し、`*.instructions.md` にファイルの種類やタスク固有の指示をまとめます。自然な言葉で明確に書き、コードの例を示します。UI 用の[指示][ui-instructions]や [Astro 用の指示][astro-instructions]も確認してください。Copilot に指示の作成を依頼することもできます (VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。例やテンプレートは [awesome-copilot][awesome-copilot] で確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

1. Codespace で `.github/copilot-instructions.md` を開き、プロジェクトの説明、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。
2. `.github/instructions` フォルダーを見て、Astro、Drizzle、テストなどの指示を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が適用対象を glob で指定していることを確認します。
4. `.github/instructions/drizzle.instructions.md` の関連ファイルへのリンクを確認します。パスは指示ファイルからの相対パスです。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** にはコーディング規約がありますが、コード内のドキュメント規約はありません。次に TSDoc コメントとファイル先頭のコメントを追加します。

## ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルで **New Chat** を選び、新しい会話を始めます。モードとモデルの選択は演習によって異なります。

1. 前の演習のエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を Copilot に示します。
3. Chat ビューのエージェント一覧から **Agent** を選びます。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、ヘルパーとテストを変更する様子を確認します。提案されたヘルパーは `db` クライアントを最初の引数に取り、発行者の型付き配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の指針によるものです。
6. 生成コードに TSDoc コメントとファイル先頭のコメントがないことを確認します。

> [!CAUTION]
> 確率的な動作のため、指示がなくてもコメントが追加されることがあります。その場合も、指示更新後に一貫性が向上することを確認するのが目的です。

## リポジトリの標準を追加する

1. `.github/copilot-instructions.md` を開き、27 行目付近の **Code formatting requirements** を探します。
2. 既存の規約の直後に次の行を追加して保存します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

> [!TIP]
> プロジェクト全体の標準は `.github/copilot-instructions.md` に、言語、ファイル、タスク固有の標準は `*.instructions.md` に記述します。

## プロンプトを再実行して違いを確認する

1. Copilot Chat で **New Chat** を選びます。
2. `src/lib/publishers.ts` を開き、Copilot に対象を示します。
3. 同じプロンプトをもう一度送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成ファイルの先頭に次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、目的、`db` パラメーター、戻り値を説明する次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しい規約を適用させ、次の演習で使う実際のコードに反映しました。

## 指示とブランチをコミットしてプッシュする

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
2. `git status` を実行して指示とヘルパーの変更を確認します。
3. 変更をステージしてコミットします。テストなどの追加ファイルがあれば、それらもステージします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

1. Codespace の Copilot Chat で **Agent** を選択します。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) で Chat ビューを開きます。
3. 指示ファイルの更新と発行者ヘルパーの追加に関連する issue を見つけ、現在のブランチから PR を作成して issue を閉じるよう依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub の操作を許可するよう求めたら、コマンドを確認して適切に **Allow** を選びます。
5. PR 作成後、次のプロンプトで PR をマージし、ローカル ブランチを `main` に戻して最新コードを取得します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作とシェル コマンドの実行許可が求められたら、内容を確認して適切に **Allow** を選びます。

GitHub Copilot の支援を使って PR を作成し、マージしました。

## まとめと次のステップ

既存の指示でコード生成を試し、`.github/copilot-instructions.md` にリポジトリ全体の規約を追加して、同じプロンプトを再実行し、結果を確認しました。指示とヘルパーを `main` にコミットしたので、次は[エージェント モード][next-lesson]でコードベース全体に機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
