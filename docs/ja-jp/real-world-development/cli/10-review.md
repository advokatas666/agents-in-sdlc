---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2件のプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、継続した Tailspin Toys ワークフローを実践しました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認し、フィルター Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認し、最初の PR を手動でマージしました。
- フィルター Issue を起点に、Plan モードで方法を定め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを誘導し、既存の `quality-checks` スキルをカスタマイズしてユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 要件、カバレッジ、スキル結果、ブラウザー証跡を評価する QAカスタムエージェントを作成して選択しました。
- フィルター変更全体をレビューし、フィルター PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に関するスラッシュコマンドを確認しました。

## 作成した成果

ワークショップには、更新済み `main` から作成する 2件の PRマイルストーンがあります。

1. **星評価:** 既存の `starRating` と評価なしの明示的な状態をゲームカードへ表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、instructionを更新して機能へ適用し、`quality-checks` レポートをカスタマイズし、QAプロファイルを作成し、関連テストを含めます。

フィルターの計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を 1件の PR にまとめました。

## 検証の種類

自動テスト、ブラウザー確認、MCP経由の Copilot ブラウザー探索など、複数の方法でコードを確認しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、新しい形式で報告しました。QAは、その結果を要件レビューとテストカバレッジと合わせて PR 作成前に統合しました。

テストは本当に不足している箇所を埋めるべきです。新規テストを追加せずに完了した QA実行も正しい場合があります。マージ承認前にコードと証跡を確認し、変更後は影響を受ける証跡を更新してください。

## ベストプラクティス

Copilotに与えるコンテキストとツールが作業を左右します。このワークショップでは、instruction、スキル、QAプロファイル、MCPサーバーを更新または設定しました。会話間でこれらを再利用し、チームのニーズに合わせて調整します。instructionは基準、スキルは反復可能なタスク、カスタムエージェントは専門ロール、MCPサーバーは外部ツール接続を定義します。エージェントの要約だけでなく、実際の変更とツール結果を確認してください。

タスクに合う**モードとモデル**を選びます。構築前の方法検討には **Plan**、対象を絞った変更への介入には **Interactive**、スコープが明確なタスクには **Autopilot** を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様にコンテキストも重要です。作成するもの、理由、方法を明確に記述すると出力は大きく変わります。

## さらに確認する機能

コアワークフローは完了しました。確認する価値がある CLI機能は次のとおりです。

- `/review`でコードレビューエージェントに変更分析を依頼します。
- `/rubber-duck`で問題を話しながら別の視点を得ます。
- `/fleet`で独立したサブタスクを並列に調整します。
- `/worktree`で別タスクを隔離します。
- `/delegate`でタスクを Copilot cloud agentへ送ります。

## 次のステップ

ツールで成長する最善の方法は継続して使うことです。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリに使用してください。チームと学習内容を共有し、チームの学びから学びます。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの[Foundry Backer Conciergeシリーズ][foundry]へ進んでください。ほかの環境と比較する場合は、[VS Codeワークショップ][vscode]、[GitHub Copilot appワークショップ][app]、[Copilot cloud agentワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLIをカスタマイズする][customize-cli]
- [Copilot CLIでプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
