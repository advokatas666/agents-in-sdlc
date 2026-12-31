---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应了解背景信息，就应确保这些上下文可被获取。向 Copilot 共享特定上下文有多种方式，其中关键是[指令文件][instruction-files]，它用于说明代码生成应遵循的指导。

在本练习中，你将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义指令及路径限定指令文件传递给 Copilot；
- 在现有指令下为筛选生成第一个数据切片（发布者辅助函数）；
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准；
- 重新运行相同提示词，观察生成代码采用新标准；
- 将指令更新和筛选切片提交到 `main`，使下一练习的 Copilot 可以使用更新后的指导。

> [!CAUTION]
> 生成的代码可能偏离部分既定标准。Copilot 具有非确定性。本练习的重点是观察更新指令后行为的趋势变化，而不是逐字符匹配输出。

## 指令文件

### 场景

和优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应以 TSDoc 文档注释的形式向代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，你可以确保 Copilot 获得正确信息，以符合上述实践完成任务。

### 自定义指令

自定义指令允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。你可以指定首选编码约定、库，以及希望包含的注释类型。你可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：随存储库的**每个**请求发送给 Copilot 的单个指令文件。它应包含项目级信息，以及向 Copilot Chat 或 CLI 发送的大多数请求所需的上下文，例如技术栈、正在构建的内容概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，为特定语言（如 TypeScript 或 Astro）或任务（如创建 UI 组件或新增单元测试）提供准则。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用存储库级指令和带 `applyTo`front matter 的 `*.instructions.md`文件。
>
> 最后，Copilot [支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出了本工作坊范围。示例项目中的示例展示了一种典型方法。宏观而言：

- 将 `copilot-instructions.md`的指令聚焦于项目级指导，如正在构建的内容、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供明确指令。
- 使用自然语言。指导应清晰，并提供代码应当和不应当呈现的示例。

正如没有唯一的方式使用 AI，也没有唯一的方式创建指令文件。通过实验，你会找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应拥有可靠的指令文件集合。在探索此项目中的指令时，你可能会注意到存在针对众多任务的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可帮助生成指令文件；各界面方式不同（例如 VS Code 中为 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中为 `/init`），相关课程会在适当位置说明。
>
> 寻找模板或起点？探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件：一个核心的 `copilot-instructions.md`以及针对多种任务的 `*.instructions.md`集合。在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。在 **Code standards**下留意嵌套的 **GitHub Actions Workflows**指导。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions`文件夹并浏览。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；它设置相对于存储库根目录的 glob，以确定哪些文件适用这些指令。任何 TypeScript 测试文件（例如匹配 `**/*.test.ts`的文件）都会匹配。
5. 留意此项目创建单元测试的专用指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中指向其他指令文件（如 `unit-tests.instructions.md`）及项目现有文件的链接。这样可将大型指令集拆分为较小的可复用文件，并在生成代码时将 Copilot 指向可参考的示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目编码标准，但尚未要求代码内文档。下一步，你将添加 TSDoc 文档注释和文件注释标题规则。

## 为更改创建分支

现在遵循一些最佳实践，为更改创建分支。

1. 从上一练习返回 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令**之前**使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异；需要时会在各步骤中说明。

要了解自定义指令的影响，先在当前指令文件下发送提示词。稍后更新指令并重新发送相同提示词，观察差异。

1. 关闭前面练习中打开的编辑器标签页，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放置的位置。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，让 Copilot 应用文件更改。

   ![Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 向 Copilot 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会涉及辅助函数及其测试。
6. 生成的辅助函数是一个类型化函数，以 `db`客户端作为第一个参数，并返回发布者类型化数组；这是来自 `.github/instructions/drizzle.instructions.md`的规则，它适用于 `src/lib/*.ts`。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> 因为 Copilot 具有概率性，即使未明确要求，它也可能添加文档注释。如果发生这种情况也没关系；重点仍是指令更新后的一致性改善。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。让我们确保记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，通常位于第 27 行附近。注意它记录了项目编码标准，但尚未规定代码内文档，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，存储库级指令（`.github/copilot-instructions.md`）适用于全局指导；特定语言、文件类型或任务可使用 `*.instructions.md`文件。你刚添加的文档注释规则适用于整个项目，适合放在存储库级文件中。

## 重新运行提示词并观察变化

1. 返回 Copilot Chat，并选择 **New Chat**清空缓冲区。
2. 再次进入 `src/lib/publishers.ts`，让 Copilot 聚焦正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意生成的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意生成的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用到下一练习所依赖的实际代码中。

## 提交指令并推送分支

指令文件与存储库中的其他资产一样，应使用与其他项目内容相同的源代码控制方式管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot 为辅助函数基础所更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也请添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将它关联到待办事项中的文档标准问题。可手动完成，也可让 Copilot 使用项目已连接的 GitHub 工具代为完成。

> [!NOTE]
> 这是 Copilot 首次为你执行 GitHub 操作的练习。项目模板已将 GitHub 工具连接到工作区，无需额外设置；Copilot 首次使用工具时，VS Code可能提示登录 GitHub。按照提示授权即可。下一练习将学习此连接（模型上下文协议）的工作方式。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并确保代理选择器中选中了 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的问题，并从当前分支创建 PR；描述应同时包括指令更新和新的发布者辅助函数基础：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 开始查找问题并创建 PR。
5. 当系统提示 **Allow**，让 Copilot 代表你执行 GitHub 操作时，请审查命令并酌情选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并使用以下提示词将本地分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当系统提示 **Allow**，让 Copilot 代表你执行 GitHub 操作并运行 shell 命令时，请审查命令并酌情选择 **Allow**。

你现在已在 GitHub Copilot 的帮助下创建并合并了拉取请求！

## 总结和后续步骤

你已探索 Copilot 如何从此项目的指令文件获取上下文，然后在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词，并观察现有指令下 Copilot 的产出；
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准；
- 重新运行相同提示词，观察提议的代码采用新标准；
- 将指令更新和辅助函数基础提交到 `main`，供下一练习构建。

接下来，在 [代理模式][next-lesson]中让这些指令发挥作用，由 Copilot 跨代码库添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
