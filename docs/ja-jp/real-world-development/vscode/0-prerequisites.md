---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、環境を準備します。Tailspin Toys リポジトリの自分用コピーを作成し、作業用の [Codespace][codespaces] を起動し、エディターで GitHub Copilot Chat が動作していることを確認します。

## ラボリポジトリをセットアップする

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間に使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toys template][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、**Create a new repository** を選択してコピーを作成します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環として進める場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilotへアクセスできる Organization にリポジトリを作成できます。

    ![リポジトリテンプレート設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動生成されます。ワークショップ全体でこの Issue を使用します。

## Codespace を作成する

次に Codespace を使ってラボ演習を完了します。

[GitHub Codespaces][codespaces] は、ブラウザーでコードを作成、実行、デバッグできるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選び、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

作成には数分かかりますが、手動でサービスをインストールする場合よりも短い時間です。この間、GitHub Copilot のほかの機能を確認できます。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今はブラウザータブに開いたままにします。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらでも必要な前提条件が揃います。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chatと agent modeを使用する

GitHub Copilot Chat の agent modeを使用するには、IDEに Copilot Chat拡張機能をインストールします。GitHub Codespace を使う場合は通常すでにインストールされています。

> [!TIP]
> Copilot Chat拡張機能がない場合は、[Visual Studio Code Marketplaceからインストール][copilot-chat-extension]するか、VS Code の Extensions ビューを開いて **GitHub Copilot Chat** を検索して **Install** を選択します。

インストール後、GitHubアカウントでの認証が必要になる場合があります。

1. Codespace に戻ります。
2. エディター右側に Copilot Chatが表示されない場合は、Codespace 上部の Copilot Chatアイコンを選択します。
3. Copilot Chatウィンドウに「Hello world」などのメッセージを入力し、Enter を押します。
4. 未認証の場合は GitHubアカウントへのサインインを求められるため、案内に従って認証します。

    ![Copilot Chat認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chatウィンドウが表示されます。

## 要約

おめでとうございます。ラボリポジトリのコピーを作成し、コード作成に使用する Codespaceの準備を開始しました。

## 次のステップ

Copilot に作業をさせましょう。[演習 1 - カスタム指示][next-lesson]へ進み、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces 入門][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
