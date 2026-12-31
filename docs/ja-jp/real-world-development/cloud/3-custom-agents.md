---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフロー内の特定タスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義し、特定作業を効果的に実行する集中 instruction、ベストプラクティス、コーディングパターン、ドメイン知識を Copilotへ提供します。チームの専門知識を再利用可能なエージェントへ変換できます。アクセシビリティエージェントは [WCAG][wcag]を強制し、セキュリティエージェントは安全なコーディングを実施し、テストエージェントは一貫したテストパターンを維持します。

カスタムエージェントはプロジェクトの `.github/agents` または `~/.copilot/agents` の Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAMLフロントマターを設定し、その後に動作、専門知識、instruction を定義する Markdownプロンプトを記述します。

### カスタムエージェントと agent skill の比較

カスタムエージェントと[agent skill][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AIへ操作方法を伝えます。区別は、**カスタムエージェント**が作業者、**スキル**がツールです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに対してサイトをレビュー・更新します。その過程でプルリクエストワークフロースキルやテスト実行スキルを呼び出せます。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AIと同様に、環境とシナリオに合う方法をテストして反復します。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習で確認する内容は次のとおりです。

- カスタムエージェントの定義方法
- カスタムエージェントへタスクを割り当てる方法

## シナリオ

Tailspin Toys は、視覚能力や設定に関係なくすべての利用者がクラウドファンディングプラットフォームを利用できるようにします。最近のフィードバックでは、テキストと背景のコントラスト不足により、現在のダークテーマが読みにくい利用者がいることがわかりました。デザインチームは利用者がオン・オフできるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装します。カスタムエージェントを使って機能を生成します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用カスタムエージェントはすでに作成されています。内容をレビューし、Copilotの誘導方法を理解します。

Codespace に戻り、アクセシビリティカスタムエージェントファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` のフロントマターが必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成する際の中核責任
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と問題

## Issue を作成して割り当てる

ミッションコントロールは、環境内のすべてのエージェントを扱う中央場所です。タスクを Copilot cloud agentへ割り当て、監視し、追加ガイダンスを提供できます。ハイコントラストモードを作成するタスクを割り当てます。

1. リポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選び、新しい Issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選び Issue を作成します。
8. 右側で **Assign to Copilot** を選びます。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティを強調した cloud agent割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## 要約と次のステップ

このレッスンでは、特定タスクやドメイン向けの専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。

次は、ミッションコントロールで[エージェントセッションを監視・誘導][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [Enterpriseでカスタムエージェントを使用する準備][enterprise-custom-agents]

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
