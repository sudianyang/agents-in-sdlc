---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、指示、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、すべて同じブランチに保存されています。これらをまとめてレビューし、プルリクエストを作成します。星評価の PR は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理させます。

> [!NOTE]
> 通常は機能、指示、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡略化するため、フィルタリングと品質ワークフロー全体を 1 つの会話とブランチで行い、1 つの PR にまとめています。

このレッスンでは、Agent Merge と PR ライフサイクルの自動化を学び、機能の変更と検証の根拠を確認して PR を作成し、レビュー後に Agent Merge を有効にしてマージを確認します。

## シナリオ

フィルタリング機能の作業を通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys は、マージの承認権限を開発者が保ったまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、PR をマージするために必要な残りの作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースなど、PR を妨げている問題を解決します。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **Merge pull request** を選択しました。Agent Merge に任せる場合も、有効にする前に作業をレビューし、問題がないことを確認してください。

## Agent Merge で PR を管理する

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を実行して PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の CI を監視します。すべて成功すると、マージが実行されます。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。操作がブロックされた場合は理由を確認し、リポジトリで可能な場合は、レビュー後に手動でマージしてください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの手順を自動化しました。Agent Merge を学び、機能全体と検証の根拠を確認し、レビュー後に PR を作成してマージしました。

次は[GitHub Copilot CLI の便利なスラッシュコマンド][next-lesson]を調べ、コンテキスト、モデル、共有、任意のクラウド委任について学びます。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
