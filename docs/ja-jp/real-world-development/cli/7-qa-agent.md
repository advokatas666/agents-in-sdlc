---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCPでブラウザーのフィルター操作を確認しました。ここでは、明確に定義された QA プロセスを持つカスタムエージェントへこれらの機能を統合します。

このレッスンでは、次の作業を行います。

- カスタムエージェントが instruction、スキル、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューします。

## シナリオ

Tailspin Toys は、プルリクエスト（PR）を作成する前に要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューします。カスタムエージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは Markdown プロファイルで定義する Copilot の専門的なバージョンです。目的、instruction、利用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA ロールを定義し、Copilot CLI で選択します。

カスタマイズには異なる役割があります。リポジトリ instruction はチーム基準を記述し、`quality-checks` スキルは反復可能なチェックをパッケージ化し、Playwright MCP はブラウザーツールを提供し、QA プロファイルは要件評価と結果報告にこれらを使用する方法を Copilotへ伝えます。ほかの機能を置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

フィルター PR を作成する前に、再利用可能な QA プロファイルを作成します。実行するチェックと遵守する境界を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、意図した QA ワークフローと境界を Copilot が取得したことを確認します。これにより、不完全または過度に広いエージェントが検証目的のみで機能を変更することを防ぎます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須で、`name` は任意ですが、エージェントの表示名を明確にします。
3. プロファイルの instruction を読み、QA が要件から開始し、リポジトリ instruction に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が証跡を報告し、実装コード変更前に確認し、コミットや PR 作成を行わないことを確認します。
5. 責任または境界が不足している場合は、継続前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトエージェントを読み込みます。プロファイル作成後に同じフィルター会話を再開し、QA を選択して Issue と計画決定をコンテキストに使えるようにします。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので利用可能エージェント一覧に表示されない場合があります。コマンドで有効化できます。

2. 次のプロンプトで QA エージェントに機能をレビューさせます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されたレポートを確認します。

## 要約と次のステップ

ワークフローに再利用可能な専門ロールを追加し、作業をレビューしました。

- カスタムエージェントが instruction、スキル、MCPツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューしました。

実装、スキル更新、QA プロファイル、テスト、検証レポートをレビュー可能な状態にしました。次は、[これらを機能 PRにまとめて Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI用カスタムエージェントを作成する][create-agents]
- [カスタムエージェント設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
