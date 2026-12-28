---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報がある場合、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、何をするかだけでなく、どのように作業するかも Copilot に伝えられます。

この演習では、リポジトリのカスタム指示とパス別の指示ファイルが、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約を Copilot に伝える方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code と CLI のハーネスとは異なり、ここでは指示を変更する前後で同じプロンプトを試しません。Copilot cloud agent は GitHub issue 上で非同期に動作するため、リアルタイムの比較が難しいためです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、次の開発ガイドラインと要件があります。

- データレイヤーには常に単体テストを用意します。
- UI はダーク モードで、現代的な印象にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらの慣例に沿って作業するための情報を提供します。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件などのコンテキストを Copilot に提供できます。好みのコーディング規約、ライブラリ、コード コメントのスタイルなどを指定して、より適切な提案やコード スニペットを得られます。リポジトリ全体にも、タスクレベルにも指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信されます。技術スタック、構築しているものの概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに役立つプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に適用できます。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などに使います。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルのファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を利用します。Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルもサポートしています。

指示ファイルを管理する際は、`copilot-instructions.md` にプロジェクト全体の説明と規約をまとめ、`*.instructions.md` にファイルの種類やタスク固有の指示を記述します。自然な言葉を使い、明確なガイダンスとコード例を示してください。指示ファイルの作り方は一通りではありません。実際に試しながら、プロジェクトに合う方法を見つけます。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルのセットを用意することをお勧めします。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions] などの指示があります。Copilot 自身にも指示ファイルの生成を依頼できます。たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` を使います。テンプレートや出発点には、指示ファイルやカスタムエージェントを集めた [awesome-copilot][awesome-copilot] もあります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` が用意されています。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針もあります。これらは Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリのルートからの glob で適用対象を定めています。ここでは `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトの単体テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで読み、`unit-tests.instructions.md` などの指示ファイルや、既存ファイルへのリンクを確認します。パスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約がありますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイル先頭のコメントを追加します。

## リポジトリ全体の標準を追加する

この演習で行う編集は、TSDoc コメントとファイルレベルのコメントをコードに追加するプロジェクト全体のルールです。後続の演習で cloud agent が issue に取り組む際に、この指示を参照します。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. 27 行目付近にある **Code formatting requirements** セクションを見つけます。既存の規約を説明していますが、コード内のドキュメント要件はまだありません。
4. 既存の規約のすぐ後に、次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体に適用する `.github/copilot-instructions.md` と、言語、ファイル、タスクごとに適用する `*.instructions.md` のどちらにも指示を作成できます。今回追加したドキュメント コメントのようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は issue の対象ブランチから分岐します。次の演習では Copilot が `main` から分岐するため、指示を `main` にマージしておく必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。次の演習で issue を割り当てると、cloud agent がこの指示を参照します。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチ作成を省略して `main` にコミットできます。ここでは実際のプロジェクトで行う方法に合わせてブランチを使っています。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを得る方法を確認し、リポジトリ全体の標準を追加しました。後続の演習で、cloud agent が作成する PR にその標準が反映されることを確認します。[Copilot cloud agent に最初の issue を割り当てる][next-lesson]に進みます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
