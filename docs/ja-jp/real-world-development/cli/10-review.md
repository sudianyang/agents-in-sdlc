---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。Codespace を準備して Copilot CLI をインストールし、プロジェクトを調べて、用意されていたフィルタリング issue を見つけました。ゲームに星評価を追加し、転送ブラウザーで確認して、最初の PR を手動でマージしました。続いて Plan モードでフィルタリングの方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。

さらに、カスタム指示でエージェントを案内し、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行しました。Playwright Model Context Protocol (MCP) サーバーで実際のブラウザーを操作し、要件、カバレッジ、スキルの結果、ブラウザーの根拠を評価する QA カスタムエージェントを作成しました。フィルタリングの変更全体をレビューして、Agent Merge による PR のマージを承認し、コンテキスト、モデル、共有、任意のクラウドへの委任に使うスラッシュコマンドを確認しました。

## 提出した成果

このワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価であることを示す表示をゲームカードに追加します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、関連作業を 1 つの PR にまとめています。

## 検証方法

自動テスト、自分で行うブラウザー確認、MCP を介した Copilot のブラウザー確認でコードを検証しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは要件とテスト カバレッジのレビューと合わせて、それらの結果をまとめました。

追加のテストは、実際に不足している箇所を補う必要があります。追加テストが不要という QA の結果も適切な場合があります。マージを承認する前にコードと根拠を確認し、変更後は影響を受ける根拠を更新します。

## ベスト プラクティス

Copilot に提供するコンテキストとツールが、その作業内容を形作ります。このワークショップでは指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームの必要に応じて調整してください。指示は標準を定め、スキルは繰り返し実行するタスクをまとめ、カスタムエージェントは専門の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけではなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。構築前に方針を検討するには **Plan**、範囲を絞った変更を対話しながら行うには **Interactive**、十分に範囲を定めたタスクには **Autopilot** を使います。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらいコンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えることで、出力は大きく変わります。

## さらに試す

- `/review` でコードレビュー エージェントに変更を分析させます。
- `/rubber-duck` で問題について話し合い、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して処理します。
- `/worktree` で別タスクを独立させます。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールも、使い続けることが上達への近道です。本番コード、趣味のコード、長い間作ろうと思っていた小さなアプリなどで試してください。学びをチームと共有し、お互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
