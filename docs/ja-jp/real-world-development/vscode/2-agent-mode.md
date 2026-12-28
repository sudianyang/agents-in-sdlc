---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

単純なアプリの更新でも、複数ファイルの変更やテスト実行が必要になることがあります。開発者はファイルを探して変更し、テストを実行してデバッグし、見落としたファイルを見つけて再度更新します。Copilot Agent Mode は IDE 内でより自律的に動作し、プロジェクトを調査し、必要な更新を行い、テストを実行し、見つかった問題を修正します。この演習では Agent Mode でサイトに機能を追加します。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる体験を提供します。エージェント モードは IDE 内で素早く対話しながら作業します。cloud agent は issue とプルリクエストを使い、チーム メンバーのように非同期で作業します。

この演習では、プロジェクトを調査して関連ファイルを特定する方法、UI とデータレイヤーにまたがる機能を実装する方法、マージ前に Copilot の変更とテストをレビューする方法を学びます。

## シナリオ

ゲーム一覧が増えてきたため、カテゴリと発行者で絞り込めるようにします。前の演習で発行者ヘルパーを追加しました。Copilot Agent Mode で残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys Web サイトを起動する

Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディング サイトです。ゲームの一覧と詳細を表示します。単一の Astro アプリがビルド時に静的 HTML を生成し、ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、対話機能は標準 DOM API を使う範囲の限られた Astro `<script>` で実装します。

1. 前の演習後の `main` ブランチにいることを確認します。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) で Codespace のターミナルを開きます。
3. フィルタリング用ブランチを作成してサイトを起動します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   npm run dev
   ```

4. Astro 開発サーバーが起動したら、`http://localhost:4321` の URL が表示されます。ダイアログでこの URL を開くかどうか尋ねられた場合は **x** で閉じます。
5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながらターミナルの `http://localhost:4321` を選択して、Web サイトを開きます。

Codespace の場合、localhost のリンクは `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。ホームページにはタイトル、画像、説明を含むゲーム一覧があり、ゲームを選ぶとタイトル、説明、発行者、カテゴリなどの詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Chat パネルで **New Chat** を選択し、新しい会話を開始します。モードとモデルの指定は手順に従ってください。

1. Chat ビューのエージェント一覧から **Agent** を選びます。Agent は複数ファイルを計画、編集し、ターミナル コマンドやツールを実行します。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)
2. 利用可能なモデルから **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> このワークショップの作成時には Claude Sonnet 4.5 を使ったため、手順ではこのモデルを例として挙げています。特定のモデルを推奨するものではありません。LLM は確率的に動作するため、提案は手順と異なる場合がありますが、これは正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトで GitHub issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue 一覧を表示するコマンドを実行するため **Continue** を選びます。
5. Copilot が作成した優先順位付きの一覧を確認します。

## 指示ファイルを確認する

コードを生成する前に、`.github/instructions/ui.instructions.md` を確認します。これは Web サイトに機能を追加する際の指針です。

1. `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャ、コンポーネント設計、テスト容易性、アクセシビリティに関する原則を確認します。
3. Astro、Tailwind CSS、Drizzle などのファイル向け指示へのリンクも確認します。

> [!TIP]
> 指示ファイルからほかの指示ファイルやプロジェクト ファイルを参照できます。パスは指示ファイルの場所からの相対パスです。これにより指示を再利用可能な小さなファイルに分け、例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングには、データレイヤー (`src/lib/`) のロジック、動作テスト、ゲーム一覧ページの UI という少なくとも 3 つの更新が必要です。マージ前にテストを実行して成功を確認します。

1. 現在の Copilot 会話を続けるか、**New Chat** を選びます。
2. **Add Context**、**Instructions**、**ui** を選びます。
3. エージェント一覧で **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて、次のプロンプトで機能を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、関連するデータレイヤー、UI、テストを見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)
7. テスト実行時に **Continue** を選ぶよう求められたら選択します。
8. 処理に時間がかかり、一時的にテストが失敗することもあります。Copilot はコードとテストを反復し、エラーがないと判断するまで修正します。

   ![Copilot Chat でテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

   ![Copilot Agent Mode の完了したチャット セッション](../../../_images/ex3-agent-mode-proposed-changes.png)
9. 生成コードを確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. 実行中の Web サイトに戻って新機能を試します。
11. 動作とコードを確認したら Copilot Chat の **Keep** を選びます。

## まとめと次のステップ

Copilot Agent Mode で UI とデータレイヤーをまたぐ機能を実装し、関連ファイルの調査、変更とテストのレビューを行いました。次は[Playwright MCP サーバーで機能をテスト][next-lesson]し、PR を作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えた場合にページネーションが必要です。既存の指示ファイルなどのベスト プラクティスに従い、ページ サイズをユーザーが選べるか固定するかを決め、必要なガイダンスをプロンプトに含めて Copilot に実装を依頼します。必要に応じてコンテキストを補いながら変更を反復します。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
