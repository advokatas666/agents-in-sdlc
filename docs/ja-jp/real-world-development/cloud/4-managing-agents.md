---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加という 3 件のタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

cloud agentに割り当てたタスクを管理するツールが複数あります。GitHub.com の[エージェントページ][agents-page]がその中心です。ミッションコントロールでは、オープンなプルリクエスト（PR）を持つすべてのエージェントタスクを確認し、実行内容を調査し、進行中のセッションを誘導できます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agentタスクを監視します。
- 実行中セッションを誘導して追加機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加した方がよいと判断しました。サイトのスタイル更新と切り替え機能の実装がすでに進行中のため、ライトモードも含めるのが自然です。エージェントにハイコントラストとライトモードの両方を追加させます。

## Copilot cloud agentタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)へ移動します。
2. メインペインと左ペインのタスク一覧を確認します。割り当てたタスクが表示されます。たとえば次です。
    - コードベースのドキュメント更新
    - ゲーム変更用 API の生成
    - Web サイトへのハイコントラストモード追加
3. 実行中のタスクを 1つ選び、Copilot が実行した操作を確認します。
    - リポジトリからコードをチェックアウト
    - Copilot用環境の作成
    - MCPサーバーのセットアップ
    - 割り当てタスク完了のための各ステップ

> [!NOTE]
> 表示される正確なステップは、Copilot の作業状態と採用した方法により異なります。

4. 右側のプルリクエスト（PR）ペインも確認します。追加監視用に PR と変更ファイルを確認できます。

## cloud agent を誘導する

アクティブなタスクを確認したため、ハイコントラストモードの作業中にライトモード切り替えを追加するよう Copilotへ依頼します。

1. ハイコントラストモード追加セッションを選択します。タイトルは Copilot の名前と現在の作業状態により異なります。

    ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップ完了と作業開始が表示されるまで数分間セッションを確認します。次のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![誘導ダイアログを表示した Copilot agents ページの cloud agent タスク](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに組み込むことを確認します。

## Copilot に作業を任せる

前と同様に、Copilot が更新されたタスクを処理します。メッセージ送信時に進行中だったステップが完了した後、新しい要求を作業フローへ組み込みます。

これにも数分かかるため、ここで学習内容を振り返るのに適しています。

## 要約と次のステップ

このレッスンでは、GitHub Copilot cloud agentタスクを監視して誘導する中心ハブである Copilot agents ページを確認しました。ミッションコントロールでアクティブおよび完了タスクを追跡し、作業をレビューし、進行中タスクのスコープや追加ガイダンスを調整できます。

学習した内容は次のとおりです。

- エージェントページとミッションコントロールで cloud agentタスクを監視しました。
- 実行中セッションを誘導して追加機能を依頼しました。

Copilot がアクセシビリティ機能の作業を完了したため、次は[Copilot が作成したプルリクエストを反復改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
