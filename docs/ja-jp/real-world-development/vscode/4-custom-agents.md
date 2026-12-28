---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフローの特定のタスクや領域に合わせて調整する AI アシスタントです。リポジトリの `.github/agents` フォルダー内の Markdown ファイルでエージェントを定義し、専門的な指示、ベスト プラクティス、コーディング パターンを提供します。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントを作成できます。

カスタムエージェントはプロジェクト内の `.github/agents`、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を記述する Markdown プロンプトが含まれます。

### カスタムエージェントとエージェント スキル

[エージェント スキル][agent-skills-concept]とは一部重なる点があります。どちらも Markdown ファイルで定義され、AI に操作方法を伝えます。分かりやすく分けると、**カスタムエージェントは作業者**で、**スキルはツール**です。カスタムエージェントは独自のコンテキスト ウィンドウを持ち、スキルやほかのエージェントを調整できます。このラボのアクセシビリティ エージェントは、アクセシビリティ ガイドラインに沿ってサイトをレビュー、更新し、必要に応じて PR やテスト用のスキルを呼び出せます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを利用できるようにしたいと考えています。現在のダーク テーマはテキストと背景のコントラストが不十分で、読みにくいという利用者の声が届いています。デザイン チームは、ユーザーが切り替え可能なハイコントラスト モードを求めています。この機能をカスタムエージェントに作成させます。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用のエージェントがすでに作成されています。Codespace に戻り、次の手順で確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` の frontmatter が必要です。

3. アクセシブルな Web サイトのコード作成に関する主な責務、アクセシビリティのベスト プラクティス、HTML、CSS、JavaScript の例、一般的な落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code では `.github/agents` のカスタムエージェントが Copilot Chat のエージェント一覧に表示されます。エージェントを選ぶと、その指示とツールに沿ったセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

1. エージェント一覧から **Agent** を選びます。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)
2. チャット下部のエージェント一覧 (既定では **default**) を開きます。
3. **Accessibility agent** を選びます。
4. エージェントに次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査して変更を提案し、プロジェクト ファイルを編集します。編集内容はファイル パスと差分とともにチャットに表示されます。
6. 変更が適用されると **Files changed** の表示が更新されます。

> [!NOTE]
> 実際にリポジトリが変更されるため、Astro コンポーネント、CSS、関連テストなどの編集に数分かかることがあります。次の演習では作業中の変更を確認し、追加の指示を出します。

## まとめと次のステップ

カスタムエージェントを確認し、Copilot Chat のエージェント モードで使用しました。カスタムエージェントでチームの専門知識を再利用できるようにします。次は[エージェントの作業を監視して案内し][next-lesson]、変更を確認しながらライト モードも同じセッションに追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
