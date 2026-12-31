---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な準備を整えます。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルの編集と cloud agent の作業レビューに使用できる [Codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間に使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toys template][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択して、リポジトリの自分用コピーを作成します。次に **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを進める場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot へアクセスできる Organization に新しいリポジトリを作成できます。

    ![リポジトリテンプレート設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。ラボ内で後から参照します。

## Codespace を作成する

次に Codespace を使ってラボ演習を実施します。

[GitHub Codespaces][codespaces] はブラウザーでコードの作成、実行、デバッグができるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選び、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールするよりも大幅に短い時間です。この間、次に紹介する GitHub Copilot のほかの機能を確認できます。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今はブラウザーのタブに開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらでもスムーズな利用に必要な前提条件がインストールされています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択します。VS Code は Codespace と同じ dev container をビルドします。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 要約

おめでとうございます。ラボリポジトリのコピーを作成できました。また、Copilot cloud agent と作業するために使用する Codespace の作成を開始しました。

## 次のステップ

cloud agent が従うカスタム指示を追加しましょう。[演習 1 - カスタム指示][next-lesson]へ進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces 入門][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
