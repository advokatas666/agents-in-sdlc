---
title: "レッスン 4 - カスタム指示で Copilot を誘導する"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加してフィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実施する必要がある場合、そのガイダンスを Copilot が参照できるようにします。[Instruction ファイル][instruction-files]は、必要なコードだけでなく、その構造方法も記述します。フィルターを作成したため、Copilot が使用した instruction を確認し、ドキュメント標準を追加してコードへ適用します。

このレッスンでは、次の作業を行います。

- リポジトリ instruction とパススコープ instruction ファイルがエージェントへ届く仕組みを確認します。
- coding standards に従うよう instruction ファイルを更新します。
- instruction ファイルがコードへ与える影響を確認します。

## シナリオ

優れた開発チームと同様に、Tailspin Toys には開発実務のガイドラインと要件があります。

- コメントはコードの言い換えではなく、意図と自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述し、存在する場合は inject可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` 契約を記述し、関連コードを変更した際はコメントも最新に保ちます。
- 既存の formatting と lint guidance を保持します。

instruction ファイルを使うことで、Copilot が強調されたプラクティスに沿ってタスクを実行できる正しい情報を与えます。

## Instruction ファイル

カスタム指示を使うと、コンテキストと設定を Copilot に提供できるため、コーディングスタイルと要件を理解しやすくなります。推奨される提案やコードスニペットへの誘導に役立ちます。リポジトリ全体または特定のタスク向けファイルタイプに instruction を作成できます。

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`：リポジトリへの**すべての**リクエストに Copilotへ送信する単一ファイル。ほとんどのリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`：特定の言語、ファイルタイプ、タスクのガイドラインを提供します。

> [!NOTE]
> その他の instruction形式とサポートは環境によって異なります。特定の形式に依存する前に、[カスタム指示サポートリファレンス][custom-instructions-support]を参照してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには instruction ファイルのセットが含まれています。変更前に既存内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの instruction はリポジトリ内の Copilot 操作すべてに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro、Drizzle データ層、テストなどの instruction があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは instruction の適用対象ファイルを決定する glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存プロジェクトファイルへのリンクを確認します。これにより、大きな instruction セットを再利用可能な小さなファイルへ分割し、Copilot が参照するコード例へ誘導できます。

## チームガイダンスに合わせて instruction ファイルを更新する

既存ファイルは有用ですが、不足があります。コアの `.github/copilot-instructions.md` を変更し、新しく生成する TypeScriptへ TSDoc コメントを追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。およそ 35 行付近です。
2. セクションの最後の bullet として次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話開始時にリポジトリ instruction を読み込みます。更新後は会話を終了して再開し、機能コンテキストを失わずに新しいガイダンスを読み込ませます。

1. フィルター会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新済みガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードを正確に説明していることを確認します。

## 要約と次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能へ適用しました。

- リポジトリ instruction とパススコープ instruction がエージェントへ届く仕組みを確認しました。
- coding standards に従うよう instruction ファイルを更新しました。
- instruction ファイルがコードへ与える影響を確認しました。

次は、lint とテストを一貫して実行できるよう、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示サポート][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルとその他リソースのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
