---
title: "演習 3 - Playwright MCPサーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent modeでフィルター機能を作成しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCPサーバー**を接続し、Copilot に実際のブラウザーで機能をテストさせます。その後、ブランチを公開して PRを作成します。

この演習では、次の作業を行います。

- Model Context Protocol（MCP）の概要と MCPサーバーによる新ツール拡張を理解します。
- Playwright MCPサーバーをワークスペースへ追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター作業のプルリクエストを作成します。

## Model Context Protocol（MCP）とは

エディターを超えた操作が可能になると、agent modeは大幅に強力になります。MCPはその標準的な方法です。

![agent modeの内部と、MCPサーバーや VS Code拡張機能のツールを含むコンテキスト、LLM、ツールとの相互作用を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AIエージェントに外部ツールやサービスとの通信手段を提供します。MCPを使うとリアルタイムで通信でき、リソースから最新情報へアクセスし、ツールで利用者に代わって操作できます。

MCPサーバーは AIエージェントと外部ツール・サービスを橋渡しします。既存 APIや NPMパッケージなどのローカルツールとの通信を管理します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：GitHubリポジトリ、Issue、プルリクエストを管理する APIへアクセスできます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：Playwrightによるブラウザー自動化機能を提供します。

ほかにも多数の MCPサーバーがあります。GitHubは[ MCP registry](https://github.com/mcp)を提供しています。

> [!CAUTION]
> MCPサーバーはほかの依存関係と同じように扱ってください。ソースコードを確認し、公開元を検証し、セキュリティ影響を考慮します。

## MCP設定を確認する

`.vscode/mcp.json` はこの VS Codeワークスペースで利用可能な MCPサーバーを設定します。

1. Codespaceで `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーが設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

このエントリはプロジェクトテンプレートに含まれるため、前の演習で Copilot がバックログIssueを読むことができました。[リモート GitHub MCPサーバー][remote-github-mcp-server]を使用し、ローカルインストールは不要です。

## Playwright MCPサーバーを追加する

2つ目のサーバーを追加します。[Playwright MCPサーバー][playwright-mcp-server]は機能テストに必要なブラウザーを提供します。

1. `.vscode/mcp.json` に `playwright` を追加し、次の形式にします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモート `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Codeが `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーに表示ウィンドウを使わせません。

> [!NOTE]
> Tailspin Toysプロジェクトはすでにエンドツーエンドテストで Playwrightを使用しています。ブラウザーがない場合は、`npx playwright install chromium` を実行します。

## サーバーを起動して信頼する

VS Codeは MCPサーバーをオンデマンドで起動します。初回にツールが必要になった際、起動して信頼確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示される **Start** を選びます。
2. 信頼確認が表示されたら設定を確認し、サーバーを信頼します。

手動起動は任意です。スキップした場合、次のステップでツールが必要になった際に VS Codeが起動して信頼確認します。

## フィルター機能をテストする

Playwright MCPサーバーは Copilot に実ブラウザーを提供します。利用者と同様にページを開き、フィルターを適用し、結果を報告できます。

サーバーとアプリを接続したら、次のプロンプトでフィルター機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot はブラウザーを起動し、各ステップを実行し、結果を報告します。Issueの受け入れ基準と比較し、問題があれば修正を依頼します。

> [!NOTE]
> テストにはアプリが `http://localhost:4321`で動作している必要があります。サーバーを停止した場合は再起動します。ブラウザーがない場合は `npx playwright install chromium` を実行します。

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたため、チームがレビューできる PRを作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespaceの **Source Control** パネルで Copilotの変更を確認します。
2. **+** アイコンで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更を示す Source Controlパネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選んでブランチをリポジトリへプッシュします。

1. Copilot Chatで **New Chat** を選び、新しいセッションを開始します。
2. エージェントドロップダウンで **Agent** を選びます。
3. 次のプロンプトで PR作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、情報収集と操作を許可します。
5. Copilot が Issueを検索し、PRを作成します。
6. 生成されたリンクを選び PRをレビューします。今は**マージしないでください**。

## 要約と次のステップ

この演習では、MCPが Copilotのツールを拡張する仕組みを学び、ブラウザーでフィルター機能をテストし、ブランチを公開して PRを作成しました。

次は、アクセシビリティレビューなどの専門タスクを効率化する[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPと注目される理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Codeの MCPサーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
