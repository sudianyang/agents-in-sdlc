---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェント モードでフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザー上で動作を確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加して、ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼します。

## Model Context Protocol (MCP) とは

エディターの外部にもアクセスできると、エージェント モードはさらに強力になります。Model Context Protocol (MCP) は、エージェントが外部のツールやサービスと通信するための標準です。

![コンテキスト、LLM、ツール、および MCP サーバーや VS Code 拡張機能のツールとのやり取りを示すエージェント モードの図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントが外部のツールやサービスと通信できます。リソースから最新情報を取得し、ツールを使ってユーザーに代わり操作できます。MCP サーバーはエージェントと外部ツール (既存の API や NPM パッケージなどのローカル ツール) の橋渡しをし、エージェントが利用できるツールとリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理 API を提供し、リポジトリの作成・更新、issue とプルリクエストの管理などを行います。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供し、Web ページの移動、フォーム入力、ボタン選択などを行います。

ほかにもさまざまな MCP サーバーがあります。GitHub の [MCP registry](https://github.com/mcp) で検索したり、エコシステムに貢献したりできます。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同様に扱ってください。利用前にソースコードと発行元を確認し、セキュリティへの影響を検討します。信頼できるサーバーだけを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` で、この VS Code ワークスペースで利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot はバックログの issue を確認できました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用します。ローカルにインストールする必要はなく、VS Code は HTTP で接続し、Copilot が初めてツールを使う際に GitHub 認証を行います。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を追加すると、Copilot がブラウザーを操作でき、機能のテストに使えます。

1. `.vscode/mcp.json` の `github` と並べて `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` と異なり、`playwright` はローカル サーバーです。VS Code がマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面に表示せずに実行するオプションです。デスクトップ画面がない Codespace で必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストに Playwright を使うため、必要なブラウザーがすでにインストールされている場合があります。ブラウザーがないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再度試すよう依頼します。

## サーバーを起動して信頼する

VS Code は Copilot がサーバーのツールを初めて必要としたときに、MCP サーバーを**必要に応じて**起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code から信頼の確認を求められたら、設定をレビューしてサーバーを信頼します。

手動での起動は任意です。省略した場合は、次の手順で Copilot がツールを初めて必要としたときに VS Code が起動し、信頼の確認を表示します。

## フィルタリング機能をテストする

Playwright MCP サーバーを使うと、Copilot はブラウザーでページを開き、移動してフィルターを適用し、結果を読み取って概要を報告できます。さらに、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使うため、支援技術と同じように、ラベル付きのボタン、リンク、リスト項目などの構造化要素に基づいて判断できます。機能テストと簡易なアクセシビリティ確認を同時に行えます。

サーバーを接続しアプリを実行した状態で、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、手順を実行して結果を報告します。issue の受け入れ基準とレポートを照合してください。問題があれば、プルリクエストを作成する前に追加で質問するか、コードの修正を依頼します。

> [!NOTE]
> テストするには `http://localhost:4321` でアプリを実行しておく必要があります。開発サーバーを停止した場合は再起動します。Playwright MCP サーバーを初めて使う際にブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行するよう依頼します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能の動作を確認したので、チームがレビューできるよう `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** アイコンを選んで変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを作成します。

   ![Copilot が変更したファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

   ![Source Control パネルの変更一覧](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選んでブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI から PR を作成できますが、Copilot に関連 issue を探させ、関連付けた PR を作成させます。

1. Copilot Chat パネルで **New Chat** を選びます。
2. GitHub ツールを使えるよう、エージェント一覧で **Agent** を選びます。
3. 次のプロンプトで PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、情報の取得や操作を許可します。GitHub ツールを初めて使う場合、認証が必要になることがあります。
5. Copilot が issue を検索し、適切なものを見つけて PR を作成したことを確認します。
6. Copilot が作成したリンクから PR を確認します。まだマージしないでください。

## まとめと次のステップ

MCP と MCP サーバーが Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加して、機能をブラウザーで手動テストし、ブランチを公開して PR を作成しました。MCP サーバーをテストに使いましたが、Copilot を拡張する方法はほかにもあります。次は[カスタムエージェントを作成][next-lesson]し、アクセシビリティ確認などの作業を効率化します。

## リソース

- [MCP が注目されている理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
