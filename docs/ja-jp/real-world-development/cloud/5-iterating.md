---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加に関する複数のタスクで GitHub Copilot を使用しました。コードへのドキュメント追加、デザインチーム向け関連ゲーム機能の実装、ハイコントラストモードとライトモード切り替えを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じて Copilotへフィードバックを送って改善します。

### シナリオ

繰り返し強調したように、生成 AI を追加してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを実施します。ドキュメント、関連ゲーム機能、アクセシビリティ機能について Copilot の提案をレビューし、チームへレビューを依頼します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を確保する制約があります。

- Copilot はリポジトリへの読み取り権限を持ち、コード用ブランチにのみ書き込みできます。
- cloud agent は GitHub Actions内で、作業用の別の一時環境を作成します。
- GitHub Actionsワークフローは実行前に人間の承認が必要です。
- MCPサーバーを含む外部リソースへのアクセスはデフォルトで制限されています。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が生成した最初の PR、コードへのドキュメント追加を確認します。github.comの標準 PRインターフェイスを使用します。

1. github.comのリポジトリへ戻ります。
2. **Pull Requests** を選択して一覧を開きます。
3. **Add missing documentation** に類似するタイトルの PR を開きます。

> [!NOTE]
> PRでは、Copilot がファイアウォールによりブロックされた警告が表示される場合があります。外部リソースへのアクセスはデフォルトで制限されるため、これは想定どおりです。

4. 準備ができたら **Files changed** タブを選び、変更を確認します。
5. 新しい TSDocドキュメントコメントとドキュメントを含む更新コードを確認します。変更の正確な内容は異なる場合があります。
6. **Conversation** タブへ戻り、ワークフロー承認待ちがあるか確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

## GitHub Copilotへ変更を依頼する

PRで Copilot へチームメンバーと同様にコメントを付け、インラインコメントを追加できます。Copilot はコメントを確認し、新しいセッションを開始して対応します。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加します。
- TypeScript と Astro ファイルへ TSDocドキュメントコメントを追加します。
- Astroアプリ構造を説明する README を作成します。

コメントで変更を依頼し、`@copilot` をタグ付けします。完了後に新しいコミットが作成されることを確認し、**Files changed**で変更をレビューします。満足するまで反復し、PRを draftから readyへ変更して mainへマージします。

![PRを readyへ変更](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページへ関連ゲームを表示する Issue の PRを確認します。

1. GitHub.comのリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** に類似する PRを選択します。
4. **Files changed**で生成コードを確認します。
5. ワークフロー承認待ちがあれば **Approve and run workflows** を選択します。

オプションで Codespace のこのブランチへ切り替え、関連ゲーム機能を手動テストできます。

## アクセシビリティ機能をレビューする

カスタムアクセシビリティエージェントが実装した機能をレビューします。

1. リポジトリへ戻り、アクセシビリティ機能を含む PRを開きます。
2. **Files changed**で実装を確認し、次に注意します。
   - モード切り替え UIコンポーネント
   - ユーザー設定を保持する local storage
   - ハイコントラストモードとライトモードの CSS
   - ARIAラベル、キーボードナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
3. ワークフロー承認待ちがあれば承認します。
4. オプションでブランチを Codespace へチェックアウトし、高コントラストモードとライトモードをブラウザーでテストして、リロード後も設定が保持されることを確認します。

アクセシビリティ上の懸念がある場合は、前の PRと同様にコメントで `@copilot` をタグ付けして更新を依頼できます。

## 要約

Cloud agent ハーネスを完了しました。具体的には次を実施しました。

- リポジトリのカスタム instructionを確認し、後の cloud agent出力への影響を確認しました。
- Issue を Copilot cloud agentへ割り当て、環境セットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使用し、ハイコントラストモードとライトモードを追加しました。
- Copilot agents ページをミッションコントロールとして使用し、セッションを監視・誘導しました。
- cloud agentの PRをレビューし反復し、`@copilot` で変更を依頼し、ワークフローを承認しました。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agentsについて][copilot-agents]
- [Issue を Copilotへ割り当てる][assign-issue]
- [cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [cloud agentファイアウォールの設定][agent-firewall]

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
