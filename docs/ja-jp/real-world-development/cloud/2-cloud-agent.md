---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ほとんどの組織には、未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残っている機能要求など、技術的負債があります。GitHub Copilot の cloud agent は、コード更新や機能追加を自律的に実施できます。作業完了後は、人間がレビューできるドラフト PR を生成します。定型作業を委任できるため開発が加速し、開発者は大局的な課題に集中できます。

Copilot cloud agentで次の内容を確認します。

- コード生成用の環境をカスタマイズする
- 操作を安全に実施する
- 明確なスコープを持つ Issue の重要性
- Issue を Copilot に割り当てる

## シナリオ

Tailspin Toysには対応する技術的負債があります。サイトの初期版を作成した請負業者はドキュメントを不十分な状態に残しました。実際にはドキュメントがほとんどありません。最初のステップとして、アプリケーションのエクスポートされたすべての関数に TSDoc ドキュメントコメントを追加することを検討しています。

また、デザインチームはゲームの発見体験を改善する準備をしています。各ゲームの詳細ページに、同じカテゴリの関連ゲームを表示し、利用者がほかのタイトルを確認できるようにします。現時点では洗練された実装は不要で、UX の受け入れテストに使えるプロトタイプを求めています。これは現在のブロッカーですが、ほかの Issue の優先度は現在のところそれより高い状態です。

これらはすぐに優先順位が下がる可能性がある作業で、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent はこれらを非同期で処理し、開発者はほかの作業に集中できます。その後、Copilot の作業をレビューし、すべてが期待どおりであることを確認します。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、人間と作業する場合と同じ複数の方法で利用できます。割り当て後、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップし、タスクを開始します。作業中または完了後に Copilot のセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストで通知されます。

## スコープを明確にした指示の重要性

GitHub Copilot を使用しても、思考が不要になるわけではありません。一見簡単な操作でも、詳細を確認すると複雑な場合があります。[Copilot cloud agent 用のタスクのスコープを慎重に設定してください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に作業し、学習し、試行錯誤しながら進めます。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とそれが Copilot を誘導する方法を確認しました。カスタム指示のハンズオン演習を完了している場合は、`.github/copilot-instructions.md` の動作を確認しています。完了していない場合は、ここで簡単に確認してください。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction ファイルを読み取り専用で確認し、後でその効果を特定できるようにします。

リポジトリの GitHub Web UI または実行中の Codespace で、次のファイルを開いてください。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントに関する期待事項を確認します。

[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment

- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターが instruction を `**/*.test.ts` ファイルへスコープしていることを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てる際、生成された PRで TSDocドキュメントコメント、TypeScript規約、コメントヘッダーを確認します。後の演習で PRをレビューする際にも再度確認します。

## Copilot cloud agent用開発環境をセットアップする

コード作成には、誰が作成する場合でも特定の環境とセットアップスクリプトが必要です。Copilotへタスクを割り当てる場合も同じです。

cloud agentは作業環境に[GitHub Actions][github-actions]を使用します。[特別なセットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成し、作業前に実行できます。Copilot に必要な開発ツールと依存関係へのアクセスを与えます。ラボでは事前設定済みです。Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、Astroアプリ用の移行・シード済み SQLiteデータベースへアクセスできます。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHubワークフローと同様ですが、次の点があります。

- `copilot-setup-steps` ジョブが GitHub Actionsで Copilotの作業開始前に実行されます。
- `workflow_dispatch` によりリポジトリの **Actions** タブから手動実行できます。

## ドキュメントを追加する

ドキュメントの重要性は理解されていますが、多くのプロジェクトでは古いか存在しません。これは生産性を低下させ、新しい開発者の参加を難しくする技術的負債です。Copilotはドキュメント作成に優れているため、cloud agentへ割り当てるのに適しています。

1. 新しいブラウザータブで github.comのリポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選びます。
4. **Blank issue** を選びます。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選びます。
8. **Assign to Copilot** を選びます。

  ![Issueへの Copilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを開きます。
11. `[WIP]: Code lacks documentation` に類似する PRを開きます。表示されない場合は数分待って更新します。
12. Copilot が todoリストを作成します。

> [!NOTE]
> todoリストの表示には数分かかる場合があります。環境を作成し、プロジェクトを分析し、最適な方法を決定します。

13. タスクリストを確認します。
14. Copilot が Issueへの作業を開始したことをタイムラインで確認します。
15. **View session** を選択します。

  ![Copilotセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新インジケーターの表示にはブラウザー更新が必要な場合があります。

ライブセッションをスクロールし、Copilot がコードを調査し、計画を考え、コードを作成する様子を確認します。

これは数分かかる場合があります。cloud agent はタスクを非同期で実行し、ほかの作業に集中できるようにします。別のタスクを割り当て、その間にアプリ機能を作成します。

## ゲーム詳細ページへ関連ゲームセクションを追加する

GitHub Copilot cloud agentの利点は作業を分割できることです。

1. github.comのリポジトリへ戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選びます。
4. **Blank issue** を選びます。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次に設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選びます。
8. **Assign to Copilot** を選びます。

  ![Issueへの Copilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issueの最初のコメントに 👀 が表示され、Copilotが作業中であることを示します。

![Issueで作業中を示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilotは 2つ目の要求を処理します。cloud agentは SWEに似た方法で動作するため、完了後にレビューします。

## 要約と次のステップ

このレッスンでは[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agentで Issueを Copilotに割り当て、非同期に実行できます。

学習した内容は次のとおりです。

- コード生成用環境のカスタマイズ
- 操作の安全な実施
- スコープが明確な Issue の重要性
- Issue の Copilotへの割り当て

cloud agentがバックグラウンドで作業する間、カスタムエージェントの作成と使用へ進めます。[Copilot cloud agentは MCPサーバーも使用][cloud-agent-mcp]でき、カスタム指示も利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issueを Copilotへ割り当てる][assign-issue]
- [cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
