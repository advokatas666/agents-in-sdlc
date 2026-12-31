---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実施する必要がある場合や、Copilot に共有すべき背景情報がある場合は、そのコンテキストを参照可能にします。特定コンテキストを共有する方法はいくつかあり、主なものが[ instruction ファイル][instruction-files]です。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパススコープ instruction ファイルを介して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- フィルターの最初のデータスライス（パブリッシャーのヘルパー）を現在の instruction を使って生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、新しい標準を使用したコードへの変化を確認します。
- instruction更新とフィルタースライスを `main` にコミットし、次の演習で更新ガイダンスを使用できるようにします。

> [!CAUTION]
> 生成コードは設定した基準と完全には一致しない場合があります。Copilot は確率的に動作します。この演習の目的は、instruction 更新後の動作傾向を確認することであり、出力を文字単位で一致させることではありません。

## Instruction ファイル

### シナリオ

優れた開発チームと同様に、Tailspin Toysには開発実務のガイドラインと要件があります。

- データ層には常にユニットテストが必要です。
- UI はダークモードでモダンな外観にします。
- TSDoc ドキュメントコメントでコードへドキュメントを追加します。
- 各ファイルの先頭に目的を説明するコメントブロックを追加します。

instruction ファイルを使うことで、Copilot が強調されたプラクティスに沿ったタスクを実行できる情報を与えます。

### カスタム指示

カスタム指示は Copilot にコンテキストと設定を提供し、コーディングスタイルと要件の理解を支援します。リポジトリ全体または特定ファイルタイプ向けの instruction を作成できます。

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`：リポジトリへの**すべての**リクエストに送信する単一ファイル。プロジェクトレベル情報とグローバルガイダンスを記述します。
- `.github/instructions/*.instructions.md`：特定言語、ファイルタイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> IDEで作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent はリポジトリレベルと `applyTo` フロントマターを持つ `*.instructions.md` の両方を使用します。

### instruction ファイル管理のベストプラクティス

- `copilot-instructions.md` は構築内容、プロジェクト構造、グローバルコーディング基準などに集中します。
- `*.instructions.md` はユニットテスト、Astroコンポーネント、データ層などのファイルタイプやタスク向けに使用します。
- 自然言語で明確に記述し、コードの期待例と避ける例を示します。

> [!TIP]
> instruction ファイルのセットには、[UI更新][ui-instructions]や [Astro][astro-instructions]など多数のタスク用ファイルがあります。
>
> Copilot は instructionファイルの生成も支援します。VS Codeでは **Configure Chat → Generate Agent Instructions**、Copilot CLIでは `/init` が利用できます。
>
> 開始テンプレートとして [awesome-copilot][awesome-copilot]を確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる instruction ファイルを読みます。コアの `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md`があります。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内の **GitHub Actions Workflows** ガイダンスも確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの instructionを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。たとえば `**/*.test.ts` に一致する TypeScriptテストファイルへ適用されます。
5. このプロジェクトのユニットテスト作成に固有の instructionを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instructionファイルや既存ファイルへのリンクを確認します。

> [!NOTE]
> **Code formatting requirements** はコーディング基準を記述しますが、コード内ドキュメントはまだ要求していません。次の手順で TSDocコメントとファイルコメントヘッダーを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用ブランチを作成します。

1. 前の演習から Codespaceへ戻ります。
2. 次のショートカットでターミナルを開きます。<kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction更新前に Copilot Chatを使用する

> [!TIP]
> **Copilot Chatを開く**
>
> Codespaceへ戻り、Copilot Chatパネルを開いて **New Chat** を選び、新しい会話を開始します。

現在の instructionファイルを使ってプロンプトを送信し、影響を確認します。

1. 前の演習で開いたエディタータブを閉じます。
2. `src/lib/publishers.ts` を開きます。
3. Chatビューのエージェントドロップダウンで **Agent** を選択します。

   ![Chatビューのエージェントピッカー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilotがプロジェクトを調査し、ヘルパーファイルとテストへ変更を適用します。
6. 提案されたヘルパーは `db` クライアントを第1引数に持つ型付き関数です。これは Drizzle規約の影響です。
7. 提案コードに TSDocコメントとファイルレベルコメントヘッダーがないことを確認します。

> [!CAUTION]
> instructionなしでも docコメントが追加される場合があります。その場合でも、instruction更新後の一貫性向上を確認してください。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` はプロジェクトレベル情報を Copilot に提供します。リポジトリコーディング標準を文書化します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 約 27 行目付近の **Code formatting requirements** を探します。
3. ファイルコメントヘッダーと TSDocドキュメントコメントを追加する次の Markdownを既存基準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chatに戻り、**New Chat** を選びます。
2. `src/lib/publishers.ts` に戻ります。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案ファイルの先頭に次のようなコメントブロックが表示されることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案関数に次のような TSDocコメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## instructionとプッシュブランチをコミットする

1. 新しいターミナルウィンドウで次のショートカットを使用します。
2. 次を実行して更新とヘルパー変更を確認します。

   ```bash
   git status
   ```

3. stageしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたため、バックログのドキュメント基準 Issue に関連付けたプルリクエストを作成します。

1. Codespace内の Copilot Chatを開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）で Chatビューを開きます。
3. Issue検索と PR作成を Copilotに依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. **Allow** プロンプトで GitHub操作を許可します。
5. PR作成後、マージを依頼し、`main`へ戻るよう指示します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## 要約と次のステップ

Copilotが instructionファイルからコンテキストを取得する仕組みを確認し、VS Codeの Copilot Chatで次を実施しました。

- instruction更新前のコード生成を確認しました。
- リポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案コードへの影響を確認しました。
- 更新とヘルパー基盤を `main`へコミットしました。

次は、[Agent mode][next-lesson]で instructionを利用し、新機能をコードベースへ追加します。

## リソース

- [GitHub Copilotカスタマイズ用 instruction ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [カスタム指示を記述する5つのヒント][copilot-instructions-five-tips]
- [個人用カスタム指示][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
