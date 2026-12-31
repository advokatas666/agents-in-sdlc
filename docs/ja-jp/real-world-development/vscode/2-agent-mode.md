---
title: "演習 2 - Copilot Agent Modeで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、複数ファイルの更新やテスト実行などの操作が必要になることが一般的です。開発者は必要なファイルを探し、変更を加え、テストを実行し、デバッグし、見落としたファイルを特定し、再度更新します。

ここで Copilot Agent Mode が役立ちます。

Copilot Agent Mode は IDE 内でより自律的に動作し、開発者に近い方法で既存のプロジェクト構造を調査し、必要な更新を実施し、テストなどのタスクを実行し、発見した問題を自動修正します。

> [!NOTE]
> agent mode と cloud agent は異なる体験向けです。agent mode は IDE内で迅速なフィードバックと操作を提供し、cloud agent はチームメンバーとして非同期に動作し、IssueとPRで対話します。

この演習では、次を学習します。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して調整変更を行う方法
- GitHub Copilot Agent Mode が UI、データ層、テストへ機能を実装する方法
- マージ前に Copilotが生成した変更とテストをレビューする方法

## シナリオ

ゲーム一覧が増えるため、利用者がカテゴリとパブリッシャーでフィルターできるようにします。前の演習でパブリッシャーのヘルパーを追加したため、残りのデータ層、UI、テスト作業を Agent Modeで完了します。

## Tailspin Toys Web サイトを実行する

変更前に、現在の機能を確認します。

この Web サイトは開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一の Astroアプリとしてビルド時に静的 HTMLをレンダリングします。ページはフロントマターから Drizzle ORM経由でローカル SQLiteデータベースを直接照会します。別のバックエンド APIやクライアント側 UIフレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、標準 DOM APIを使った小規模な Astro `<script>`でインタラクションを追加します。

### Web サイトを起動する

実行を容易にするため、単一の Astro開発サーバーを起動する `npm run dev` タスクがあります。

1. Copilot Chatパネルを開き、**New Chat** を選びます。
2. VS Codeでエージェントモードを選びます。
3. 次のプロンプトを送信します。

   ```plaintext
   Start the Tailspin Toys site for me by running npm run dev. Tell me the URL when it is ready.
   ```

4. 開発サーバーが起動したら、ブラウザーで表示された URLを開きます。codespaceではポート転送が必要な場合があります。
5. カテゴリとパブリッシャーのフィルター要件を確認し、現在の動作を比較します。

## フィルター機能を実装する

Agent Modeでフィルター機能を実装します。

1. Copilot Chatで次のプロンプトを送信します。

   ```plaintext
   Add category and publisher filtering to the Tailspin Toys game list. Update the data-access helpers, UI, and tests. Follow the repository instructions.
   ```

2. Copilotが関連ファイルを特定し、変更案を提示し、ファイル編集を適用します。
3. 各差分を確認し、必要に応じて **Keep** または **Undo** を選択します。
4. Copilotがテストやビルドを実行する場合は、結果を確認します。

> [!NOTE]
> Agent Modeは複数ファイルへ変更を加えます。すべての変更をレビューし、要件に一致しない部分や不要な変更を修正します。

## フィルターをレビューする

実装後にフィルター動作を確認します。

1. カテゴリフィルターを選択し、該当カテゴリのゲームだけが表示されることを確認します。
2. パブリッシャーフィルターを選択し、該当パブリッシャーのゲームだけが表示されることを確認します。
3. 両方を組み合わせて両方の条件を満たす結果だけが表示されることを確認します。
4. フィルターをクリアし、元のゲーム一覧に戻ることを確認します。
5. テストとコードを確認し、不一致や失敗があれば Copilotへ修正を依頼します。

## 要約と次のステップ

Copilot Agent Modeを使い、フィルター機能を実装して UI、データ層、テストへ調整変更を適用しました。

- プロジェクトを調査し、関連ファイルを特定しました。
- カテゴリとパブリッシャーフィルターを実装しました。
- テストとブラウザー動作を確認しました。
- マージ前に変更をレビューしました。

次は、[Playwright MCPサーバー][next-lesson]を接続し、ブラウザーでフィルター機能をテストします。

## リソース

- [VS Codeで Agent modeを使用する][agent-mode]
- [Copilot Chatでカスタム指示を使用する][custom-instructions]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[custom-instructions]: https://code.visualstudio.com/docs/copilot/customization/custom-instructions
