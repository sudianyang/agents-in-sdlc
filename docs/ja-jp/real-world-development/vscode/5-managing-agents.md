---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

GitHub Copilot をエージェント モードで使うと、コードベースを調べ、変更を提案し、ファイルを編集して、コマンドを実行します。作業はローカルでリアルタイムに進むため、VS Code の Copilot Chat ではツール呼び出しと編集を確認できます。差分をインラインでレビューし、個別の変更を採用または取り消し、エディターを離れずに追加プロンプトで作業の範囲を調整できます。

この演習では、アクセシビリティ エージェントの作業をリアルタイムで監視し、提案された編集をレビューして採用し、ハイコントラストと並行してライト モードを追加するようセッション中に指示します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用カスタムエージェントが、ハイコントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマを暗く感じる利用者向けにライト モードも追加したいという要望が届きました。新しい会話を始めずに、進行中のセッションに追加依頼します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調べたファイル、実行したコマンド、提案した編集が表示されます。各編集は差分と **Keep** / **Undo** 操作とともにインライン表示されます。

1. 演習 4 の Copilot Chat ビューに戻ります。
2. チャットをスクロールして、ファイルの読み取り、編集、ターミナル コマンドなどの操作を確認します。
3. 編集の差分が表示されたら、**Keep** で採用し、**Undo** で取り消して再度作業させます。
4. チャット上部の **Files changed** を開くと、このセッションで変更されたファイルを確認できます。

> [!NOTE]
> ターミナル コマンドなどの実行に許可が必要な場合、エージェントは一時停止して **Allow** を表示します。実行してよいコマンドだけを承認してください。

5. ハイコントラスト モードの実装が完了し、変更の概要が表示されるまで待ちます。

## ライト モードを追加するようエージェントに指示する

同じ会話を続けると、エージェントは以前の作業、編集したコンポーネント、スタイルの方法、local storage の使い方をコンテキストとして保持します。

1. Copilot Chat の入力欄に次のプロンプトを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントが既存の変更を調べ、ライト モード用の編集を提案します。
3. ハイコントラストの場合と同様に各差分を確認し、**Keep** または **Undo** を選びます。
4. 望まない変更 (例: トグル UI の意図しないリファクタリング) が始まった場合は、入力欄の横にある **Stop** で停止し、明確な指示を送ります。

> [!TIP]
> セッション中に追加指示を出すと、最初からやり直すより早く作業を修正できます。たとえば、CSS 変数を使うよう依頼したり、3 つ目のトグルを増やさず既存の設定パネルにまとめるよう伝えたり、両方のトグルにキーボード ショートカットを追加するよう依頼したりできます。

## 作業内容をレビューする

1. VS Code で **Source Control** ビューを開きます。
2. エージェントが変更したファイル全体を確認します。Astro コンポーネント、スタイル、関連テストなどが含まれます。
3. 変更されたファイルをいくつか開き、差分を確認します。ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定の保持など、カスタムエージェントの指針が反映されていることを確認します。
4. 問題がなければ **Source Control** パネルで変更をステージしてコミットします。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat のエージェント モードで進行中のセッションを監視して案内し、ファイル編集を確認して採用または取り消し、コンテキストを維持したまま追加プロンプトで作業を拡張しました。次は[アクセシビリティの変更を PR として公開][next-lesson]し、このラボで作成したカスタムエージェントの変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [エージェント モードを使う][agent-mode]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
