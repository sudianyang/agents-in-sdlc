---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織は、未解決のセキュリティ問題、更新が必要なレガシー コード、バックログに残った機能要望などの技術的負債を抱えています。GitHub Copilot cloud agent は、コード更新や機能追加のようなタスクを自律的に実行します。完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

この演習では、コード生成環境のカスタマイズ、安全な操作、範囲を明確にした issue の重要性、Copilot への issue の割り当てを学びます。

## シナリオ

Tailspin Toys では、初期バージョンのサイトを作成した開発会社がドキュメントをほとんど残していないため、技術的負債になっています。まず、アプリケーションのすべてのエクスポート関数に TSDoc コメントを追加します。

また、デザイン チームはゲームの発見方法を改善したいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームも閲覧できるようにします。完成度の高い実装ではなく、UX の受け入れテストに使えるものが必要です。現在は作業が止まっていますが、優先度がさらに高い issue もあります。優先順位が下がりやすいこれらの作業を cloud agent に任せ、非同期で進めている間にほかの作業に取り組み、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業します。[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)などの方法で作業を依頼できます。割り当て後、Copilot は進捗を記録するドラフト PR を作成し、環境を準備してタスクを開始します。作業中または完了後にセッションを確認でき、提案された解決策をレビューできる状態になると PR で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作にも複雑さがあるため、[cloud agent のタスク範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階を踏み、学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

これまでの演習では、カスタム指示が Copilot を案内する方法を学びました。まだ確認していない場合は、作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその影響を確認できるようにします。

- `.github/copilot-instructions.md` の **Code standards** を確認します。特に TypeScript の規約と TSDoc コメントを確認します。
- `.github/instructions/unit-tests.instructions.md` の `applyTo` frontmatter が `**/*.test.ts` に適用されることを確認します。

次の手順で `Code lacks documentation` issue を cloud agent に割り当てます。PR で TSDoc コメント、TypeScript 規約、ファイル先頭のコメントを確認してください。これらは後の演習でもレビューします。

## cloud agent の開発環境を設定する

Copilot にタスクを依頼するときも、開発環境やセットアップ スクリプトが必要です。cloud agent は作業環境に GitHub Actions を使います。`.github/workflows/copilot-setup-steps.yml` に[セットアップ ワークフロー][setup-workflow]を作ると、必要な開発ツールと依存関係を利用できるようになります。このラボでは、単一の Astro アプリ用に Node.js、依存関係、エンドツーエンド テスト用のブラウザー、マイグレーションとシード済みの SQLite データベースを使えるよう、事前に設定されています。

```yaml
name: "Copilot Setup Steps"
# リポジトリの Actions タブからセットアップ手順をテストするために使用します。
on: workflow_dispatch
env:
  ASTRO_TELEMETRY_DISABLED: "1"
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # この手順に必要な最小限の権限を設定します。Copilot は操作用に独自のトークンを受け取ります。
    permissions:
      # たとえば依存関係のインストールのためにセットアップ中にリポジトリをクローンする場合は contents: read が必要です。ここでクローンしない場合は、完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro と Drizzle/libSQL です)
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
      # ビルドとテスト用にローカル SQLite データベースをマイグレーションし、シードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローと同様ですが、次の点に注目してください。

- `copilot-setup-steps` という単一のジョブがあり、Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、Copilot の実行を待たずにリポジトリの **Actions** タブからワークフローを手動で実行し、動作をテストできます。

## ドキュメントを追加する issue を割り当てる

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選びます。
3. **New issue** を選んで新しい issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選んで issue を作成します。
8. 右側の **Assign to Copilot** を選びます。

   ![Copilot に issue を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の issue 割り当て詳細](../../../_images/ex4-assign-copilot-details.png)
10. **Pull Requests** タブを選びます。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しい PR を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した todo リストが表示されます。

> [!NOTE]
> todo リストの表示まで数分かかる場合があります。Copilot は事前に説明したワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo リストと Copilot が実行するタスクを確認します。
14. PR のタイムラインを下にスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選びます。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、画面を再読み込みする必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot がコードを調査し、プロジェクトの状態を把握し、計画を考え、コードを作成する様子を確認します。

この処理には数分かかる場合があります。Copilot cloud agent の主な目的は、ほかのタスクに集中できるよう作業を非同期で実行することです。この機能を活用し、もう 1 つのタスクを cloud agent に割り当てている間に、アプリの機能を作成します。

## ゲーム詳細ページに関連ゲームを追加する

作業を分担できることも cloud agent の利点です。デザイン チーム向けに関連ゲームを追加する作業を Copilot に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選びます。
3. **New issue** を選んで新しい issue ダイアログを開きます。
4. 空のテンプレートを使うため **Blank issue** を選びます。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の要件を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選んで issue を作成します。
8. 右側の **Assign to Copilot** を選びます。

   ![Copilot に issue を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選びます。

まもなく issue の最初のコメントに 👀 が表示され、Copilot が作業中であることがわかります。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent は SWE と同じように作業するため、完了まで積極的に監視せず、完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当てて、技術的負債への対応、新機能の追加、別のフレームワークへのコード移行などを非同期に実行させる方法を学びました。環境をカスタマイズし、安全な操作と明確な issue の重要性を確認して、Copilot に作業を割り当てました。次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も利用します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
