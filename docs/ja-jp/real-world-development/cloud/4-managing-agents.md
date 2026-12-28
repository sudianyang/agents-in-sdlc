---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー体験の改善と機能追加を目的に、Copilot cloud agent に 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。ミッション コントロールでは、オープンなプルリクエスト (PR) があるエージェントのタスクを確認し、実行された操作を調べ、進行中のセッションに追加の指示を出せます。

このレッスンでは、エージェント ページを使ってタスクを監視し、進行中のセッションに追加機能を依頼します。

## シナリオ

エージェントにハイコントラスト モードを実装させた後、チームはライト モードも追加したいと考えました。サイトのスタイル更新と切り替え機能をすでに作業中なので、同じ作業に含めるのが妥当です。ハイコントラストに加えてライト モードも実装するよう、エージェントに指示します。

## Copilot cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインにあるタスクの一覧を確認します。割り当てたタスクとして、コードベースのドキュメント更新、ゲーム変更用 API の生成、Web サイトへのハイコントラスト モード追加などが表示されます。
3. 実行中のタスクを選び、Copilot が行った作業を確認します。リポジトリのチェックアウト、環境の準備、MCP サーバーの設定、タスク完了に向けた手順などを確認できます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側の PR ペインも確認します。PR と変更ファイルを表示し、進捗をさらに監視できます。

## cloud agent に追加の指示を出す

ハイコントラスト モードの作業と同時にライト モードも追加するよう依頼します。

1. ハイコントラスト モードを追加するセッションを選びます。タイトルは Copilot が付けた名前や作業状況によって異なります。

    ![ミッション コントロールでのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わって作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

    ![Copilot agents ページで、作業中の cloud agent セッションに指示を出すダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が依頼を受け取り、作業に追加したことを確認します。

## Copilot に作業を続けさせる

Copilot は、送信時に進めていた手順を完了した後、更新されたタスクをワークフローに反映します。これにも数分かかるため、待ち時間にこれまでの学びを振り返ってください。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して案内する中心的な場所として、Copilot agents ページを使いました。進行中と完了済みのタスクを追跡し、作業を確認し、進行中のタスクの範囲を調整するために指示を出しました。次は[Copilot が作成したプルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
