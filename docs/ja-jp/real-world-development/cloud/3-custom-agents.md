---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフローの特定のタスクや領域に合わせて調整できる AI アシスタントです。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義し、特定の作業を効果的に行うための指示、ベスト プラクティス、コーディング パターン、専門知識を Copilot に提供します。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントを作成できます。

カスタムエージェントはプロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を記載する Markdown プロンプトが含まれます。

### カスタムエージェントとエージェント スキルの違い

カスタムエージェントと[エージェント スキル][agent-skills-concept]には一部重なる点があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を伝えます。分かりやすく分けると、**カスタムエージェントは作業者**で、**スキルはツール**です。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、スキルやほかのエージェントを調整して作業できます。このラボでは、アクセシビリティ用のカスタムエージェントがアクセシビリティ ガイドラインに沿ってサイトをレビュー、更新します。その際に、プルリクエストのワークフロー スキルやテストを実行、管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI のほかの用途と同じく、環境とシナリオに合わせて試行、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、カスタムエージェントの定義方法と、タスクの割り当て方法を学びます。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。背景色とテキストのコントラストが不十分なため、現在のダーク テーマが読みにくいというフィードバックが寄せられています。デザイン チームは、ユーザーが切り替えられるハイコントラスト モードを実装することにしました。アクセシビリティは重要なので、カスタムエージェントに機能を作成させます。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントがすでに用意されています。Codespace に戻り、次のファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` の frontmatter が必要です。

3. 続くセクションを確認します。アクセシブルな Web サイトのコードを生成する際の主な責務、アクセシビリティのベスト プラクティス、HTML、CSS、JavaScript のコード例、一般的な落とし穴が記載されています。

## issue を作成して割り当てる

ミッション コントロールは、環境内のエージェントを操作する中心的な場所です。cloud agent にタスクを割り当て、進捗を監視し、追加の指示を出せます。Copilot にハイコントラスト モードを作成するタスクを割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選びます。
3. **New issue**、続いて **Blank issue** を選びます。
4. **Title** に `Add high contrast mode to website` と入力します。
5. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. **Create** を選びます。
7. 右側の **Assign to Copilot** を選びます。
8. カスタムエージェント一覧から **Accessibility agent** を選びます。

   ![アクセシビリティ エージェントを選択した cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

9. **Assign** を選びます。Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot のカスタムエージェントを確認しました。チームの専門知識と標準を再利用可能なエージェントにまとめ、Copilot が特定のタスクを効果的に行えるようにします。次は[ミッション コントロールからエージェント セッションを監視して案内][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使う準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
