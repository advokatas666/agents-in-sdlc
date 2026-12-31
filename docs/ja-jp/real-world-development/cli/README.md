---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエスト自動化を学びながら、Tailspin Toys の 2 件の変更を作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型コーディングアシスタントとして利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続します。コマンドラインだけで完結するため、グラフィカルエディターに切り替えずに作業を続けられます。

このワークショップでは、1つの継続した Tailspin Toys ワークフローを実践します。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして概要を把握します。
2. 星評価に小規模な変更を加え、ブラウザーでレビューして、最初のプルリクエストを手動でマージします。
3. フィルター Issue を起点に、Plan モードで方法を定め、Autopilot モードで実装し、Interactive モードでレビューします。
4. リポジトリのカスタム指示を更新し、フィルター作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトチェックを実行します。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルター機能を確認します。
7. 品質保証（QA）カスタムエージェントを作成し、要件、カバレッジ、検証証跡をレビューします。
8. フィルターの変更全体をレビューし、フィルター PR で Agent Merge を使用します。
9. コンテキスト、モデル、共有、オプションのクラウド委任に役立つスラッシュコマンドを確認します。

ワークショップの対象を絞るため、星評価とフィルター機能の 2 件の PR を作成します。フィルター機能にはカスタム指示の更新、スキル更新、QA プロファイル、テストを含めます。フィルターと品質のワークフローは、作業を引き継げるよう、1つの会話とブランチで進めます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、概要を把握します |
| [2. 星評価を追加する: 迅速な改善][ex2] | 最初の変更 | 既存の評価と null フォールバックを表示し、最初の PR をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で実装し、Interactive モードでレビューします |
| [4. カスタム指示で Copilot を誘導する][ex4] | コンテキスト | 指示を確認・更新し、フィルター機能に適用します |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 再利用可能なチェック | 既存スキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCPで機能を検証する][ex6] | ブラウザー観測 | CLIでMCPを設定し、フィルター動作を確認します |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成・選択し、最終的な検証証跡を収集します |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、PR を作成して Agent Merge を使用します |
| [9. GitHub Copilot CLI のスラッシュコマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、クラウドエージェントへの任意の委任を確認します |
| [10. まとめと次のステップ][ex10] | 要約 | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認します |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログを基にしたエージェントをデプロイして Web サイトに接続します |

## 前提条件

このワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランが設定された GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナルまたはコマンドライン操作の基本的な知識

> [!TIP]
> 有料プランを利用していませんか？認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれます。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/

