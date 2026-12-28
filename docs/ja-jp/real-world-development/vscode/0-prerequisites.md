---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーと作業用の [Codespace][codespaces] を作成し、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボ用リポジトリを設定する

コードを保存するリポジトリを、[テンプレート][template-repository]から作成します。新しいリポジトリにはラボに必要なファイルが含まれています。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template**、続いて **Create a new repository** を選びます。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントで参加している場合はメンターの指示に従います。それ以外の場合は、Copilot にアクセスできる組織に新しいリポジトリを作成します。

    ![リポジトリ テンプレートの設定画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を控えてください。ラボの後半で参照します。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこれらの issue を使うため、自分で作成する必要はありません。

## Codespace を作成する

1. 作成したリポジトリを開き、緑色の **Code** ボタンを選びます。
2. **Codespaces** タブを選び、**+** ボタンを選択して新しい Codespace を作成します。

    ![Code ボタンを選ぶ](../../../_images/ex0-code-button.png)

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

[GitHub Codespaces][codespaces] は、ブラウザーでコードを作成、実行、デバッグできるクラウドベースの開発環境です。複数の言語、拡張機能、ツールをサポートするフル機能の IDE を提供します。作成には数分かかりますが、必要なサービスを手動でインストールするより早く完了します。

> [!CAUTION]
> 今後の演習で Codespace を再利用します。ブラウザーのタブを閉じずに開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できるように構成されています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選びます。Codespace と同じ dev container が作成されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat とエージェント モードを使う

Copilot Chat のエージェント モードを使うには、IDE に GitHub Copilot Chat 拡張機能が必要です。GitHub Codespace を使う場合は、通常すでにインストールされています。

> [!TIP]
> 拡張機能がない場合は、[Visual Studio Code Marketplace からインストール][copilot-chat-extension]するか、Visual Studio Code の Extensions ビューで **GitHub Copilot Chat** を検索して **Install** を選択します。

有効化のために GitHub アカウントでの認証が必要な場合があります。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat がない場合は、Codespace 上部の **Copilot Chat** アイコンを選びます。
3. Copilot Chat ウィンドウで「Hello world」のようなメッセージを入力して <kbd>Enter</kbd> を押します。
4. 認証されていない場合は GitHub アカウントへのサインインが求められるため、画面の手順に従います。

    ![Copilot Chat の認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証が完了すると Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ用リポジトリを作成し、コード作成で使う Codespace の準備を始めました。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]に進み、Copilot にプロジェクトの慣例を伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces の使用を開始する][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
