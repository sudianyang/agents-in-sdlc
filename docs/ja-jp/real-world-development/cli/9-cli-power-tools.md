---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意のクラウドへの委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、操作に使う多くのスラッシュコマンドがあります。高度な機能、内部情報、追加の構成オプションを利用できます。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。このレッスンでは、ほかの便利なコマンドを確認します。

## シナリオ

CLI の中心的なワークフローを終えたので、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、追加機能を調べます。

## Copilot CLI のコンテキストを確認する

大規模または複雑な作業では、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的にコンパクト化します。また、スラッシュコマンドを使って状態を確認し、自分でコンパクト化することもできます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域へのコンテキストの割り当てを確認します。
4. 会話をコンパクト化します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話が短い場合は大きな変化がないこともあります。

> [!NOTE]
> Copilot CLI はコンテキスト ウィンドウが埋まると自動でコンパクト化します。タイミングを選びたい場合は `/compact` を使います。無関係なタスクに切り替えて新しい会話を始める場合は `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示して選択できます。

1. `/model` を入力します。
2. 利用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> で一覧を閉じます。

## セッションを共有する

チームで作業して学びを共有すると、AI ツールの使い方を改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクや GitHub gist を作成したりできます。

1. `/help` を入力し、インストール済みのバージョンで利用できる `/share` オプションを確認します。
2. セッションを共有する場合は、`/share file` によるローカルの Markdown エクスポートなど、適切な保存先を選びます。
3. エクスポートにはプロンプト、応答、プロジェクトの詳細が含まれる場合があります。送信または公開する前に内容を確認します。

リンクや gist の公開は任意です。チームが共有する予定のないリポジトリや会話の内容を公開しないでください。

## オプション: 規模を拡大する、または委任する

中心的なワークショップは完了しました。Copilot CLI には、大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントに分配して並行実行できます。
- `/worktree` は別タスク用の独立した Git worktree を作成できます。
- `/delegate` は非同期に作業する Copilot cloud agent にタスクを送信し、プルリクエストを作成させることができます。

これらのコマンドは、追加の作業ツリーやリモート作業が発生する可能性があるため任意です。試す場合は、範囲を明確にした新しいタスクから始め、通常のワークフローで結果を確認してください。非同期のエージェント作業を詳しく学ぶには、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

スラッシュコマンドで Copilot CLI を構成し、セッションを共有し、内部の動作を確認しました。次は[学んだ内容を振り返り][next-lesson]、今後の学習方法を確認します。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
