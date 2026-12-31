---
title: "レッスン 3 - エージェントモード：Plan と Autopilot"
description: "Plan モードで方法を合意し、Autopilot モードで Issue からフィルターを実装し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まずプロジェクトに小さな機能を追加しました。より大きな変更には堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存フローに沿って動作し、適切なものを適切な方法で作成できるよう設計されています。これは、Issue を使って新機能を作成し、コードが有効であること、機能が期待どおりに動作すること、最終的にプロジェクトへ正常にマージされることを確認する一連のエージェント主導開発レッスンの第1回です。

> [!NOTE]
> 機能ワークフローを進める間、同じ会話とブランチを使用します。通常は扱うファイルタイプごとに別のブランチや PR を使用しますが、コアコンセプトに集中できるよう、このワークショップでは手順を簡略化します。

このレッスンでは、次の作業を行います。

- GitHub Issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

機能を続ける間、リポジトリのカスタム指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP 検証を追加し、QA エージェントを作成し、機能 PR を作成します。

## シナリオ

Tailspin Toys のカタログは増加しており、利用者はカテゴリとパブリッシャーでゲームを絞り込む必要があります。バックログ Issue には機能要件がありますが、カテゴリの組み合わせなどの詳細はコーディング前に合意しておく必要があります。Plan モードで決定事項を解消し、Autopilot モードで範囲を限定した実装を承認します。

## 背景

AI コーディングエージェントを開発フローに導入しても基本は変わりません。むしろ重要性が高まります。多くの開発者は次のようなフローに従います。

1. 実施内容を記述した Issue を起点にします。
2. 作成する内容の計画を立てます。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新機能を手動で検証します。
6. プルリクエスト（PR）を作成します。
7. コードをレビューし、継続的インテグレーションが成功したらマージします。

> [!NOTE]
> チームや組織により具体的な手順は異なりますが、多くは上記の流れの一形式です。

この標準的な方法に従うことで、AI が生成したコードが要件を満たし、手作業のコードと同じ検証プロセスを通ることを確保できます。

## 会話モード

**会話モード**は、エージェントの自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**：利用者とエージェントが協力します。エージェントは変更案を提示し、次へ進む前に入力を待ちます。
- **Plan**：エージェントが最初に計画を作成し、プロジェクトファイルの編集を制限します。
- **Autopilot**：エージェントがコード作成、テスト実行、タスク完了までの反復を自律的に行います。

最初に Plan モードで計画を確認し、続いて Autopilot モードで実装します。

## Issue から開始する

フィルター作業を開始する前に Codespace に戻り、リポジトリとターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は継続前に再起動します。
2. 星評価 PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、フィルター作業用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで、**Allow users to filter games by category and publisher** という Issue を選びます。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または類似の番号）が表示されます。`#` を使うと、GitHub の Issue またはプルリクエスト（PR）をコンテキストに取り込めます。

## フィルター機能を計画する

計画を作成することで、Copilot に引き渡す前に機能実装やタスク実行の方法を定められます。複雑な作業では計画に時間を使うことを推奨します。Plan モードに切り替えて計画を作成します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードへ切り替えます。プロンプト下のモード表示が **Plan** になっていることを確認します。
2. 前の手順で追加した Issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画作成を開始します。最初にプロジェクトを調査し、最適な方法を決定します。

3. フィルター機能の動作について Copilot が質問する場合があります。好みに基づいて回答します。正解は 1つではありません。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. 決定事項と一致しない部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画を作成してレビューできたため実装します。Copilot に実装を任せるには Autopilot を使用します。

Autopilot はタスクが完了したと判断するまで問題への反復を続けます。

1. **Accept plan and build on autopilot (recommended)** または、インストール済みバージョンに表示される類似のオプションを選択します。
2. プロンプト下のモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に沿って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装を開始する場合があります。先に計画を確認してください。依存関係の不足やポート競合が報告された場合は、チェック完了として扱う前にセットアップを解消します。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同様にマージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードへ切り替えます。モード表示に **Plan** または **Autopilot** が表示されなくなることを確認します。
2. `/diff` を入力し、フィルター実装とテストを確認します。
3. 結果を Issue と計画中に決定した事項と比較します。
4. コードレビューが完了したら、<kbd>Esc</kbd> を押して差分ビューを終了します。
5. プロジェクトチェックの出力を確認し、失敗を Copilot に修正させます。

## 新機能を確認する

コードは問題なさそうですが、実際に動作しますか。前回と同じようにアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**ブラウザーで開く**を選択します。
3. カテゴリフィルター、パブリッシャーフィルター、計画で決定した組み合わせを試します。
4. リセット動作と空の結果の動作が Issue と決定事項に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## 要約と次のステップ

複数の会話モードを使って機能を実装し、レビューしました。具体的には次を実施しました。

- GitHub Issue から新しい Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は、[カスタム指示を使用][next-lesson]して、コード生成がドキュメント化されたプラクティスに従う仕組みをさらに詳しく確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
