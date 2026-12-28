---
title: "レッスン 4 - カスタム指示で Copilot を案内する"
description: "リポジトリの指示を確認し、ドキュメント規約を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクの進め方を指定したい場合は、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]には、作成してほしいコードだけでなく、その構成方法も記述します。フィルタリングを実装したので、Copilot が参照した指示を確認し、ドキュメント規約を追加してコードに適用します。

このレッスンでは、リポジトリの指示とパス別の指示ファイルがエージェントに適用される方法を確認し、コーディング規約が守られるように指示を更新し、指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発に関するガイドラインがあります。

- コメントでは、コードの内容を繰り返すのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述します。`db` 引数を注入できる場合は、その旨も記載します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を記述し、関連するコードの変更時にはコメントも最新に保ちます。
- 既存の書式設定と lint の指針を維持します。

指示ファイルを使って、Copilot がこれらの慣例に沿って作業できる情報を提供します。

## 指示ファイル

カスタム指示は、Copilot がコーディングスタイルや要件を理解するためのコンテキストを提供します。リポジトリ全体、または特定のファイルやタスクに対する規約を指定できます。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての** Copilot リクエストに送られる、プロジェクト全体の情報を含む単一の指示ファイルです。
- `.github/instructions/*.instructions.md` は、言語、ファイルの種類、タスクに応じたガイドラインを指定します。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定形式を使う前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの指示ファイルを確認する

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この指示は、リポジトリ内の Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドで指示の適用対象を指定していることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存のプロジェクト ファイルへのリンクを確認します。これらを使うと、大きな指示セットを再利用可能なファイルに分け、参考例を Copilot に示せます。

## チームの指針に合わせて指示ファイルを更新する

既存ファイルはよい出発点ですが、追加の指示が必要です。`copilot-instructions.md` を変更して、新しく生成する TypeScript に TSDoc コメントが付くようにします。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション (35 行目付近) を探します。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存した後、フィルタリングの会話を終了して再開し、機能のコンテキストを維持したまま更新済みの指示を読み込ませます。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動保存します。
2. リポジトリのルートで `game-filters-cli` ブランチにいることを確認し、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新済みガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行して変更された TypeScript ファイルを読みます。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを参照する方法を確認し、新しい規約を機能に適用しました。次は[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
