---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任に使用するスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLIツールと同様に、GitHub Copilot CLIには操作用のスラッシュコマンドがあります。高度な機能、内部情報、追加設定を利用できます。`/diff`、`/mcp`、`/skills`、`/agent`、`/pr` をすでに使用しました。ここではほかの便利なコマンドを確認します。

このレッスンでは、次の作業を行います。

- `/context` と `/compact`で Copilot の会話コンテキスト管理を確認します。
- `/model`で利用可能なモデルを確認します。
- `/share`によるセッションのエクスポートや共有を学びます。
- 並列作業、worktree、cloud agentへの委任に関するオプションコマンドを確認します。

## シナリオ

コア CLIワークフローを完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた[Copilot cloud agent][about-cloud-agent]への委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動圧縮し、スラッシュコマンドで確認や圧縮を手動実行できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリルートから Copilot CLIを起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム instruction、ツール、メッセージ、空き領域によるコンテキストの分割を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話が小さい場合は大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はウィンドウが満杯になるとコンテキストを自動圧縮します。タイミングを選びたい場合は `/compact` を使用します。無関係なタスクへ切り替えて新しい会話を開始する場合は `/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野と利用者の好みが異なります。Copilot CLIでは利用可能なモデルを一覧表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを保持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有すると、すべての人のAIツール活用が向上します。`/share` はセッションを Markdown または HTML ファイルへエクスポートしたり、共有リンクや GitHub gistを作成したりできます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカル Markdownエクスポートなら `/share file` など、目的に合う宛先を選びます。
3. 他者へ送信または公開する前にエクスポート内容を確認します。セッションエクスポートにはプロンプト、回答、プロジェクト詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## オプション：スケールアウトまたは委任

コアワークショップは完了です。Copilot CLIには大規模タスク向けのコマンドがあります。

- `/fleet`は独立したサブタスクをサブエージェントへ分割し、並列実行できます。
- `/worktree`は別タスク用の隔離された Git worktree を作成できます。
- `/delegate`はタスクを非同期で動作し、プルリクエストを作成する場合がある Copilot cloud agentへ送ります。

これらは追加の worktree またはリモート作業を発生させる場合があるため任意です。試す前に範囲を明確にした新しいタスクを開始し、通常のワークフローで結果をレビューします。非同期エージェント作業を詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]へ進んでください。

## 要約と次のステップ

Copilot CLI のスラッシュコマンドを使うと、設定、セッション共有、内部の処理を確認できます。

- `/context` と `/compact`で会話コンテキストの管理を確認しました。
- `/model`で利用可能なモデルを確認しました。
- `/share`によるセッションのエクスポートや共有を学びました。
- 並列作業、worktree、cloud agent委任のオプションコマンドを確認しました。

Copilot CLIにはほかにもスラッシュコマンドがあります。[学習内容を振り返り][next-lesson]、学習を続ける次のステップを確認します。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
