---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフロー内の特定タスクやドメイン向けの専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdownファイルでエージェントを定義し、集中した instruction、ベストプラクティス、コーディングパターン、ドメイン知識を提供できます。

カスタムエージェントは `.github/agents` または `~/.copilot/agents` の Markdownファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAMLフロントマターを設定し、動作、専門知識、instructionを定義する Markdownプロンプトを記述します。

### カスタムエージェントと agent skill の比較

カスタムエージェントと[agent skill][agent-skills-concept]は論理的に重複します。どちらも Markdownで定義し、AIへ操作方法を伝えます。区別は、カスタムエージェントが作業者、スキルがツールです。

カスタムエージェントは独自コンテキストウィンドウを持ち、作業中にスキルやほかのエージェントを調整できます。このラボではアクセシビリティカスタムエージェントがアクセシビリティガイドラインに対してサイトをレビュー・更新します。

> [!NOTE]
> カスタムエージェント作成の唯一の正解はありません。AIと同様に、テストと反復で環境やシナリオに合う方法を見つけます。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## シナリオ

Tailspin Toysは、視覚能力や設定に関係なくすべての利用者が利用できるクラウドファンディングプラットフォームを目指しています。テキストと背景のコントラスト不足により、ダークテーマが読みにくいというフィードバックがあります。デザインチームは利用者がオン・オフできるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、カスタムエージェントを使って機能を生成します。

この演習では、次の作業を行います。

- 既存のアクセシビリティカスタムエージェントをレビューします。
- Copilot Chatでアクセシビリティエージェントを使用し、ハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用カスタムエージェントが作成されています。内容をレビューして、Copilotの誘導方法を理解します。

Codespaceに戻り、ターミナルを開いて `main` から新しいブランチを作成します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAMLフロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` のフロントマターが必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイト生成時の主要責任
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScriptのコード例
   - よくある落とし穴と問題

## Copilot Chatでカスタムエージェントを使用する

VS Codeは `.github/agents` のカスタムエージェントをエージェントドロップダウンに表示します。エージェントを選択すると、instructionとツールにスコープされたチャットセッションになります。

> [!TIP]
> **Copilot Chatを開く**
>
> Copilot Chatパネルを開き、**New Chat** を選択して新しい会話を開始します。

1. エージェントドロップダウンで **Agent** を選択します。

   ![Chatビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャット下部のエージェントドロップダウンを開きます。
3. **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chatがコードベースを調査し、変更案を提示し、ファイルへ編集を適用します。
6. 編集が適用されると **Files changed** インジケーターが更新されます。

> [!NOTE]
> この処理には数分かかる場合があります。Astroコンポーネント、CSS、テストなどの既存ファイルを実際に編集します。

次の演習で進行中の作業をレビューして誘導します。

## 要約と次のステップ

このレッスンでは、特定タスクやドメインに合わせた専門 AI アシスタントである[カスタムエージェント][custom-agents]を確認しました。

次は、[エージェントの作業を監視・誘導][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Codeのカスタムエージェント][custom-agents-vscode]
- [カスタムエージェント設定][custom-agents-config]
- [awesome-copilotのカスタムエージェント][awesome-copilot-agents]

| [← 前のレッスン: Playwright MCPサーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
