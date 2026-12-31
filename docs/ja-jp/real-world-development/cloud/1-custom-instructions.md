---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実施する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストを参照可能にします。[Instruction ファイル][instruction-files]で Copilot に対し、実行内容だけでなく実行方法も伝えます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパススコープ instruction ファイルを介して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code と CLIのハーネスと異なり、この演習では before/after プロンプトを実行しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムで並べて影響を示すことは困難です。このハーネスの後半で cloud agent が作成した PR をレビューし、instruction ファイルの影響を確認します。

## Instruction ファイル

### シナリオ

優れた開発チームと同様に、Tailspin Toysには開発実務のガイドラインと要件があります。

- データ層には常にユニットテストが必要です。
- UI はダークモードでモダンな外観にします。
- TSDoc ドキュメントコメントの形式でコードへドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの目的を説明するコメントブロックを追加します。

instruction ファイルを使うことで、Copilot が強調されたプラクティスに沿ってタスクを実行できる正しい情報を与えられます。

### カスタム指示

カスタム指示は Copilot にコンテキストと設定を提供し、コーディングスタイルと要件の理解を支援します。より関連性の高い提案やコードスニペットへの誘導に役立ちます。リポジトリ全体または特定のタスク向けファイルタイプに instruction を作成できます。

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`：リポジトリへの**すべての**リクエストに送信する単一ファイル。プロジェクトレベルの情報と、ほとんどのチャットや CLIリクエストに関連するコンテキストを記述します。
- `.github/instructions/*.instructions.md`：特定の言語、ファイルタイプ、タスク向けに作成でき、TypeScript、Astro、UIコンポーネント、ユニットテストなどのガイドラインを提供します。

> [!NOTE]
> IDEで作業する場合、instruction ファイルは Copilot Chatのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agentはコード生成時にリポジトリレベルと `applyTo` フロントマターを持つ `*.instructions.md` の両方を使用します。
>
> Copilotは AGENTS.md や CLAUDE.md など、ほかの標準を使った[ instruction ファイルもサポート][custom-instructions-support]します。

### instruction ファイル管理のベストプラクティス

instruction ファイル作成について詳しく説明することはワークショップの範囲外です。サンプルプロジェクトの例は代表的な方法を示しています。

- `copilot-instructions.md` には、構築内容の説明、プロジェクト構造、グローバルコーディング基準などのプロジェクトレベルガイダンスを記述します。
- `*.instructions.md` でファイルタイプ（ユニットテスト、Astroコンポーネント、データ層）や特定タスクの具体的な instruction を提供します。
- 自然言語を使用し、コードの期待例と避ける例を明確にします。

instruction ファイルの唯一の正解はありません。プロジェクトに最適な方法は試行錯誤で見つけます。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには充実した instruction ファイルのコレクションが必要です。[UI更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用ファイルがあります。
>
> Copilot に instruction ファイルの生成を依頼することもできます。各インターフェイスで方法は異なります（VS Codeでは **Configure Chat → Generate Agent Instructions**、Copilot CLIでは `/init`）。
>
> 開始テンプレートを探す場合は、instruction ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる instruction ファイルを読みます。コアの `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` があります。エディターまたは GitHub Web UIで開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内の **GitHub Actions Workflows** ガイダンスも確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの instructionを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。リポジトリルートからの glob で対象ファイルを決定します。
5. このプロジェクトのユニットテスト作成に固有の instructionを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instructionファイルやプロジェクトファイルへのリンクを確認します。大きな instruction セットを再利用可能な小さなファイルへ分割し、生成時に参照する例を指定できます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はコーディング基準を記述していますが、まだコード内ドキュメントを要求していません。次の手順で TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で行う編集は、ドキュメントをコード内の TSDoc コメントとファイルレベルコメントヘッダーで提供するプロジェクト全体のルールを追加することです。後の演習で割り当てる Issue を cloud agent が処理する際に、このルールが読み込まれます。

作業前にブランチを作成します。

1. Codespace ターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` はプロジェクトレベル情報を Copilot に提供するよう設計されています。リポジトリコーディング標準を文書化します。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。約 27 行目付近です。
3. 既存の基準の直下に次の Markdownを追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## 更新をコミット、プッシュ、マージする

cloud agent は Issue が対象とするブランチから instruction を読みます。次の演習で Copilot に Issue を割り当てる際、Copilot は `main` からブランチを作成するため、instruction 変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで `custom-instructions-cloud` から `main` へプルリクエストを作成してマージします。

## 要約と次のステップ

Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、リポジトリ全体の新しい標準を `.github/copilot-instructions.md` に追加しました。

次は、[最初の Issue を Copilot cloud agentに割り当て][next-lesson]ます。

## リソース

- [GitHub Copilotカスタマイズ用 instruction ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [カスタム指示を記述する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction ファイルとリソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
