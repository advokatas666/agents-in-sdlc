---
title: "レッスン 2 - 星評価を追加する：迅速な改善"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のインストールと会話を試したため、プロジェクトに最初の変更を加えます。変更は小規模にします。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次の作業を行います。

- 機能ブランチで Copilot との会話を絞り込んで開始します。
- エージェントにプロジェクトへ小さな変更を依頼します。
- `/diff` を使って変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームは星評価を持て、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲームカードにはタイトル、カテゴリ、パブリッシャー、説明だけが表示されています。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは自己完結した小さな変更で、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLI でタスクを処理する場所です。Copilot app と異なり、通常の CLI 会話では専用 worktree を作成せず、ターミナルで現在チェックアウトしているリポジトリと Git ブランチを使用します。保存した会話を使えば後で同じやり取りを再開できますが、ファイルとブランチはディスク上の通常の Git 状態として保持されます。

会話では、次の 3 点を確認します。プロンプトとエージェントの回答、調査やファイル編集中のツール操作、`/diff` で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を始めます。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押します。
3. 開いていない場合は、次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. スラッシュコマンド `/new` を使用し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査し、ゲーム詳細の表示に使用するファイルを特定して、必要なコードを作成します。これで Copilot CLI を使って新機能を追加できました。

## 差分をレビューする

AI が生成した変更は、小規模なものでもマージ前にレビューしてください。

1. `/diff` を入力し、変更されたすべてのファイルを確認します。
2. 星評価がある場合は数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェック結果をレビューし、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot はほかの生成 AI と同様に確率的に動作するため、生成されるコードは異なる場合があります。一致する実装ではなく、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を想定せず、アプリを起動して Codespaces の転送ブラウザーで更新されたユーザーインターフェイス（UI）を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**ブラウザーで開く**を選択します。
3. ゲームカードに 5 満点の評価が表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できたため、新しいコードをプロジェクトへマージするプルリクエスト（PR）を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は PR 作成時に既存のコミットをプッシュし、PR URL を表示します。
3. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更ファイルとチェックをレビューします。
5. 準備ができたら、**Merge pull request** を選択し、マージを確認します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## 要約と次のステップ

おめでとうございます。GitHub Copilot CLI を使って最初の変更を提供しました。具体的には、次を実施しました。

- 機能ブランチで対象を絞った Copilot 会話を開始しました。
- エージェントにゲームカードへの小さな変更を依頼しました。
- `/diff` を使って変更をレビューしました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初のプルリクエストを作成してマージしました。

次は、[フィルター Issue を起点に Plan モードと Autopilot モードを使用][next-lesson]して、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
