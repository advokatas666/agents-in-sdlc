---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター、instruction、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター実装、instruction 更新、スキル更新、品質保証（QA）プロファイル、テストは 1 つのブランチに保存されています。これらをまとめてレビューし、プルリクエストを作成します。星評価の PR は手動でマージしましたが、今回は **Agent Merge** にマージライフサイクルを管理させます。

> [!NOTE]
> 通常は、機能、instruction 更新、スキル更新、QA エージェントを複数の PR に分割します。ワークショップを効率化するため、フィルターと品質ワークフローを 1つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次の作業を行います。

- Agent Merge とマージライフサイクルの自動化を理解します。
- 機能変更全体と検証証跡を確認します。
- フィルター PR を作成します。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルターワークフロー全体で Copilot を使い、機能の計画、実装、検証を行いました。Tailspin Toys は残りの PR 作業を自動化しつつ、マージ承認を開発者の管理下に置きたいと考えています。

## Agent Merge の概要

**Agent Merge**は、プルリクエストをマージ可能な状態にする残りの作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、PR をブロックする問題を処理し、リポジトリで許可されている場合は GitHub auto-merge を有効にします。

これまでの作業では **Merge pull request** を手動で選択しました。Agent Merge にその責任を任せられます。作業をレビューし、準備ができていると判断してから Agent Merge を有効にしてください。

## Agent Mergeで PR を管理する

コードを作成できたため、まとめてレビューし、PR を作成して残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功したらマージを実行します。
7. `"PR #14 was squash-merged successfully."` に類似した Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みマージを手動で完了します。

## 要約と次のステップ

コード生成、テスト、検証、プルリクエスト処理など、開発プロセスの複数部分を自動化しました。

- Agent Merge とマージライフサイクルの自動化を理解しました。
- 機能変更全体と検証証跡を確認しました。
- フィルター PR を作成しました。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、オプションのクラウド委任に役立つ[Copilot CLI スラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLIでプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
