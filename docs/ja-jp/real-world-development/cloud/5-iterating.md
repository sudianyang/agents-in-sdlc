---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験と機能を改善するため、GitHub Copilot にコードのドキュメント追加、関連ゲーム機能の作成、ハイコントラストとライト モードによるアクセシビリティ改善を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックを送り、チームのレビューを開始します。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進めます。チームでのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot の提案を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ人間の監視なしにタスクを実行します。安全性を保つため、次の制約があります。

- Copilot はリポジトリの読み取りのみが可能で、書き込みはコード作成に使うブランチに限られます。
- cloud agent は GitHub Actions 内で、一時的な独立環境を作成して実行します。
- GitHub Actions ワークフローの実行には、人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限][agent-firewall]されており、MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

Copilot cloud agent がコードにドキュメントを追加した最初のプルリクエスト (PR) を、GitHub.com の標準 PR 画面で確認します。

> [!NOTE]
> PR で Copilot がファイアウォールにブロックされたという警告が表示される場合があります。外部リソースや外部 MCP サーバーへのアクセスは既定で制限されているため、これは想定どおりです。必要に応じて、[cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** タブを選びます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。完了するまで待ちます。

4. **Files changed** タブを開き、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc コメントなどを確認します。演習 2 で確認したカスタム指示に由来する TSDoc コメント、TypeScript 規約、ファイル先頭のコメントにも注目します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示があれば、**Approve and run workflows** を選びます。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録され、単一の Astro アプリのチェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot とやり取りできます。チーム メンバーと同じように、PR やコードのインライン コメントで Copilot にメンションすると、コメントを確認して新しいセッションで対応します。結果は確定的ではないため、依頼文を一つに決めることはできません。たとえば、各コード ファイルの先頭に目的のコメントを追加する、TypeScript と Astro に TSDoc コメントを追加する、Astro アプリの構成を説明する README を作成する、といった依頼ができます。

1. 例を参考に、または独自の希望を使って、`@copilot` をメンションしたコメントでドキュメントの変更を依頼します。
2. **View Session** を選んで作業を確認します。Copilot が変更用の新しいセッションを開始します。
3. **Back to pull request** で PR に戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)
4. Copilot の変更完了後、新しいコミットが追加されたことを確認します。
5. **Files changed** タブで変更をレビューします。

納得できるまで反復できます。問題がなければドラフト PR をレビュー可能な状態にし、`main` にマージします。

![ドラフト PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. github.com のリポジトリで **Pull Requests** を選びます。
2. **Show related games on the game details page** などのタイトルが付いた PR を開き、**Files changed** タブでコードを確認します。
3. 変更に問題がなければ **Conversation** タブに戻り、ワークフローの承認待ちを確認します。
4. 必要に応じて **Approve and run workflows** を選び、単一の Astro アプリのチェックが成功するまで待ちます。
5. **任意:** Codespace で Copilot のブランチに切り替えて手動テストできます。`<branch-name>` は Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を実装しました。表示するゲーム数の調整や、カスタム指示を追加する前に割り当てたため不足しているコメント ヘッダーと TSDoc の追加など、会話の **Conversation** タブにコメントを書いて追加変更を依頼できます。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントが作成した PR を確認します。演習 3 で依頼したハイコントラスト モードと、演習 4 で追加依頼したライト モードの両方が含まれているはずです。

1. github.com のリポジトリで **Pull Requests** タブを選びます。
2. **Add high contrast mode to website** などのタイトルが付いた PR を開きます。
3. Copilot が作業中でタイトルに **[WIP]** がある場合は、完了を待ちます。
4. **Files changed** タブでコードを確認します。
5. 特に次の点をレビューします。
   - モードを切り替える UI
   - ユーザー設定を保持する local storage
   - ハイコントラストとライト モードの CSS またはスタイル
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript
6. 変更に問題がなければ **Conversation** タブに戻り、ワークフローの承認待ちを確認します。
7. 必要に応じて **Approve and run workflows** を選び、プロジェクトのチェックが成功するまで待ちます。
8. **任意:** Codespace でブランチをチェックアウトし、アプリを起動してハイコントラストとライト モードを手動でテストします。ページの再読み込み後も設定が保持されることを確認します。

アクセシビリティ用のカスタムエージェントが、ガイドラインに従って機能の実装を案内したことを確認します。問題や改善点があれば、前の PR と同様にコメントで `@copilot` に変更を依頼します。

## 任意の演習 — さらに委任する

cloud agent に実際のバックログ項目を任せ、その間に別の作業を進める習慣を身につけましょう。リポジトリに issue を追加して Copilot に割り当てます。例:

- ゲーム詳細ページに支援者の関心フォームを作成します。
- ゲーム一覧ページにページネーションを実装します。
- データ アクセス ヘルパーに入力検証とエラー処理を追加します。

## まとめ

cloud agent のハーネスを完了しました。カスタム指示を確認し、issue を割り当て、環境設定から非同期の計画、実行までを確認しました。アクセシビリティ用のカスタムエージェントを作成し、ハイコントラストとライト モードを追加し、Copilot agents ページでセッションを監視して案内しました。最後に PR をレビューして反復し、`@copilot` に変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

cloud agent のハーネスを完了しました。ほかの環境のハーネスでは、VS Code から Copilot Chat のエージェント モードと MCP を試したり、ターミナルから Plan/Autopilot、スキル、QA エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` を使って変更を公開したりできます。

自分のリポジトリでも、リファクタリングやテスト カバレッジ改善の issue を cloud agent に割り当てたり、別領域のカスタムエージェントを作成したり、別の技術スタック用に `copilot-setup-steps.yml` を設定したりしてみてください。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
