---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を操作します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに強調したように、コードを書くこと以上に、データや外部サービスの利用が必要で、追加の自動化を Copilot に利用させることがあります。ここで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot は CLI に組み込まれた機能を超えて、さらに多くのツールとサービスを利用できます。

このレッスンでは、次の作業を行います。

- Model Context Protocol（MCP）の概要と Copilot CLI の使用方法を理解します。
- 未設定の場合は Playwright MCP サーバーを追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認させます。

## シナリオ

ユニットテストとエンドツーエンドテストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot が作業中の Web サイトを利用者として操作できるようにし、変更をさらに自動化して更新が期待どおりに動作する確信を高めます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントに外部ツールやサービスとの通信手段を提供します。MCP を使うと、AI エージェントはリアルタイムで外部ツールやサービスと通信できます。最新情報へのアクセスや利用者に代わる操作を実行できます。

これらのツールとリソースには MCP サーバーを介してアクセスします。MCP サーバーは AI エージェントと外部ツール・サービスの橋渡しです。MCP サーバーごとに、AI エージェントがアクセスできるツールとリソースのセットが異なります。

よく使われる既存 MCP サーバーには次があります。

- **[GitHub MCP Server][github-mcp]**：GitHub リポジトリ、Issue、プルリクエストを管理する API へアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**：Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステムの発見と貢献を高めるため、[MCP registry][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を考慮してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は追加し、Copilot が利用者と同じ方法で Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI にすでに Playwright MCP が設定されている場合は、セットアップを省略して次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLIで次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプ **STDIO** を <kbd>Enter</kbd> で確定し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Copilot に Playwright経由で機能を確認させる

前は機能が期待どおり動作することを手動で確認しました。ここでは、Copilot の Playwright MCP サーバーを使って同じ確認を行います。

1. Copilot に Playwright MCP を使って機能を検証させるプロンプトを送信します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーの使用方法を自動判断するため、明示的に指示する必要はありません。ただし、使用すべきツールを既知なので、方向を示すことによるメリットがあります。一貫性が高まり、トークンも節約できます。

2. Copilot がブラウザーで実行する各ステップを確認します。
3. レポートを読み、すべてが期待どおり動作するか確認します。

Copilot はサーバーを起動し、PlaywrightでWebサイトを操作し、サーバーを停止してレポートを提供します。

## 要約と次のステップ

おめでとうございます。Copilot CLIから実際のブラウザーで Playwright MCP サーバーを使い、機能を確認しました。

- Model Context Protocol（MCP）と Copilot CLI の使用方法を学びました。
- 未設定の場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を確認させました。

次は、スキルとブラウザーツールを専門ロールへ統合する[QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
