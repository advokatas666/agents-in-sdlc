---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

GitHub Copilot を agent modeで使用すると、コードベースを調査し、変更案を提示し、ファイルを編集し、コマンドを実行します。作業はマシン上でリアルタイムに進行するため、VS Codeの Copilot Chatではツール呼び出しとファイル編集を確認できます。差分をインラインでレビューし、変更を承認または拒否し、フォローアッププロンプトで作業を調整できます。

この演習では、次の作業を行います。

- アクセシビリティエージェントの作業をリアルタイムで監視します。
- 提案されたファイル編集をレビューして承認します。
- セッション中にエージェントへライトモード切り替えを追加させます。

## シナリオ

[演習 4][previous-lesson]で使用したアクセシビリティカスタムエージェントはハイコントラストモードを実装しています。作業中にデザインチームが、デフォルトテーマが暗すぎる利用者向けのライトモード切り替えも求めました。新しい会話ではなく、既存セッションを誘導して作業を拡張します。

## Copilot の進捗を監視する

Copilot Chatビューにはエージェントが実行する各ステップが表示されます。

1. 演習 4の Copilot Chatビューへ戻ります。
2. エージェントの作業中にチャットをスクロールし、ツール呼び出しとファイル編集を確認します。
3. ファイル編集を提案されたら差分が表示されます。
    - **Keep**で変更を承認します。
    - **Undo**で変更を取り消し、別の案を依頼します。
4. チャット上部の **Files changed** を開いて、セッション中に変更されたファイル全体を確認します。

> [!NOTE]
> ターミナルコマンドなどのツール呼び出しに許可が必要な場合、エージェントは **Allow** プロンプトを表示します。実行に問題がないコマンドだけ承認します。

5. ハイコントラストモードの実装完了を待ちます。

## エージェントにライトモードを追加させる

ハイコントラストモードが実装できたため、同じ会話を続けてライトモード切り替えを追加します。

1. Copilot Chat入力欄に次のフォローアップを送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. エージェントは既存の変更を確認し、ライトモード用の追加を提案します。
3. ハイコントラストモードと同様に各編集をレビューし、**Keep**または **Undo**を選択します。
4. 不要な方向へ進む場合はチャット入力横の **Stop**ボタンで停止し、フォローアップで修正を依頼します。

> [!TIP]
> 実行中セッションの誘導は最初からやり直すより高速です。フォローアップで調整、方向修正、スコープ拡張を依頼できます。

## 作業セットをレビューする

コミット前にエージェントが変更した内容を確認します。

1. VS Codeの **Source Control**ビューを開きます。
2. 変更ファイルの一覧を確認します。
3. いくつかのファイルを開き、ARIA属性、キーボードナビゲーション、セマンティックHTML、local storageによる永続化などを確認します。
4. 問題なければ [次のレッスン][next-lesson]で公開する変更をステージしてコミットします。

## 要約と次のステップ

Copilot Chat agent modeで実行中セッションを監視・誘導し、各ファイル編集をレビューし、承認または拒否し、フォローアップで作業を拡張しました。

- エージェントの作業をリアルタイムで監視しました。
- 個別のファイル編集を承認または拒否しました。
- フォローアッププロンプトで実行中セッションを誘導しました。

[次のレッスン][next-lesson]ではアクセシビリティ作業をプルリクエストとして公開し、変更をレビューします。

## リソース

- [VS Codeの Copilot Chat][copilot-chat-vscode]
- [agent modeの使用][agent-mode]

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
