---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスを利用したり、Copilot に追加の自動化機能を提供したりする作業があります。MCP サーバーを使うと、Copilot CLI に組み込まれた機能を超えて、ツールやサービスを利用できます。

このレッスンでは、Model Context Protocol (MCP) と Copilot CLI での使い方を学び、まだ利用できない場合は Playwright MCP サーバーを追加して、エージェントにブラウザーを操作させ、フィルタリング機能を確認します。

## シナリオ

単体テストとエンドツーエンド テストは重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot に開発中の Web サイトをユーザーと同じように使わせ、変更が期待どおりに動く確信を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部のツールやサービスと通信する仕組みです。MCP を使うと、最新情報にアクセスしたり、ユーザーに代わって操作したりできます。

MCP サーバーはエージェントと外部ツールやサービスの橋渡しをします。サーバーごとに、エージェントが利用できるツールやリソースのセットが異なります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、プルリクエストを管理する API を利用できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化を提供します。

ほかにも多くの MCP サーバーがあります。GitHub の [MCP registry][mcp-registry] でサーバーを見つけたり、エコシステムに貢献したりできます。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同じように扱ってください。利用前にソースコードを確認し、発行元を検証して、セキュリティへの影響を検討します。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ Copilot CLI で利用できない場合は、次の手順で追加します。すでに設定済みなら、手順を飛ばして次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを実行して、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前として `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバーの種類 **STDIO** を <kbd>Enter</kbd> で確定してから、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を試す

1. Copilot に Playwright MCP サーバーを使い、機能を検証するよう依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常、Copilot はどの MCP サーバーを使うか自動で判断するため、MCP サーバーを明示しなくてもかまいません。ただし、利用してほしいサーバーを指定すると、より安定した結果につながり、トークンの節約にもなります。

2. Copilot がブラウザー内で機能を検証する手順を確認します。
3. 結果を読み、期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作して、サーバーを停止し、結果を報告します。

## まとめと次のステップ

Copilot CLI から実際のブラウザーで Playwright MCP サーバーを使って機能を確認しました。次は[QA カスタムエージェントを作成][next-lesson]して、スキルとブラウザーツールを専門の役割にまとめます。

## リソース

- [MCP が注目されている理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
