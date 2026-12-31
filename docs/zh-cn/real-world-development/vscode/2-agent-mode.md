---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中的最简单更新通常也需要更新多个文件，并执行运行测试等操作。作为开发人员，你的流程通常包括：查找所有必要文件、进行更改、运行测试、调试、找出遗漏的文件、再次更新……工作会不断延续。

这正是 Copilot Agent Mode 发挥作用的地方。

Copilot Agent Mode 旨在 IDE 中更自主地行动。它的行为与开发人员相似：先探索现有项目结构，执行必要更新，运行测试等任务，并自动修复发现的问题。下面探索如何使用 Agent Mode 为站点引入新功能。

> [!NOTE]
> 虽然名称相似，Agent Mode 和云代理面向两种不同体验。Agent Mode 在 IDE 中执行任务，可实现快速反馈和交互；云代理作为异步协作的团队成员，通过问题和拉取请求与你互动。

在本练习中，你将了解：

- Copilot Agent Mode 如何探索项目、识别相关文件并协调更改。
- GitHub Copilot Agent Mode 如何在 UI 和数据层实现新功能。
- 合并到代码库之前如何审查 Copilot Agent Mode生成的更改和测试。

## 场景

随着游戏数量增加，你希望允许用户按类别和发行商筛选。你已在上一练习中添加发布者辅助函数，现在将使用 Copilot Agent Mode 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始更改前，先探索 Tailspin Toys 网站以了解当前功能。

该网站是面向开发者主题桌游的众筹平台，允许用户列出游戏并显示详情。网站是单个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter 中查询本地 SQLite 数据库；没有独立后端 API 或客户端 UI框架。可复用的数据访问辅助函数位于 `src/lib/`，交互使用小范围 Astro `<script>`和标准 DOM API 添加。

### 启动网站

为简化运行，项目提供了 `npm run dev`任务，可启动单个 Astro开发服务器。可在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。完成上一练习后，应回到 `main`分支。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，应看到类似以下横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现浏览器窗口提示，请关闭提示，选择 **x**。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），在终端中选择 Astro服务器地址 `http://localhost:4321`打开网站。

> [!NOTE]
> 使用 codespace 时，从 Codespace 终端选择 localhost URL 会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`，这是指向承载 Web服务器的私有隧道。

### 浏览网站

网站运行后，可浏览其功能。主要功能包括：

- **主页**：显示带标题、图片和描述的桌游列表。
- **游戏详情页**：选择游戏后进入详情页，可查看标题、描述、发行商和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异。

网站初始实现可运行，但希望通过新功能增强它。先审查待办事项。通过模板设置项目时，问题待办事项已自动创建；请 GitHub Copilot 显示这些事项。

1. 在 Chat视图的代理下拉列表中选择 **Agent**。**Agent**代理会自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![Chat视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好某个模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此将它包含在说明中。希望收到的代码建议相对一致，以确保良好体验。但由于 LLM具有概率性，你收到的建议可能与工作坊所示不同，这是正常且预期的情况。

> [!NOTE]
> 由于 LLM 的概率性，Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot发送以下提示词，询问 GitHub 存储库中的待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出所有问题的命令。
5. 审查生成的问题列表。

注意 Copilot 根据对用户最有用的事项已完成优先级排序。

## 审查指令文件

在启动代理生成代码之前，应审查用于向 Copilot提供工作上下文的指令文件。你将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含在网站添加功能时应采用的方法。

1. 在 codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 留意添加功能时应遵循的总体指导，其中包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型指令文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件允许引用其他指令文件及项目文件。路径相对于指令文件位置，可实现复用，并将复杂指令拆分为更易管理的部分，同时提供示例和模板。

## 实现筛选功能

要完成筛选，应用至少需要三项独立更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑；
- 为筛选行为添加或更新测试；
- 更新游戏列表页以引入筛选 UI。

此外，合并到代码库之前必须运行测试且测试通过。Copilot Agent Mode 可以执行这些任务！现在添加功能。

1. 可继续当前 Copilot对话，也可选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**，并选择 **ui**指令文件。

   ![选择 UI 指令文件示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat视图的代理下拉列表仍选择 **Agent**。

   ![Chat视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保模型仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关问题向 Copilot发送以下提示词：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot如何先探索项目并定位所需功能相关文件。它应找到数据层辅助函数、UI和测试，然后开始修改文件并运行测试。

   ![Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等多项任务。耗时取决于任务复杂度和代码库。在此过程中，代码编辑器可能出现 **Keep**和 **Undo**按钮。Copilot 完成后，你会获得所有更改的 **Keep**或 **Undo**选项，无需在工作进行时逐一选择。

7. 当 Copilot提示时，选择 **Continue**运行测试。

   ![Copilot Chat 窗格询问用户是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能出现暂停，甚至看到部分测试失败。这没有关系！Copilot 会在代码生成和测试之间反复迭代，直到完成任务且未检测到错误。

   ![Copilot Agent Mode完整聊天会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或任何 AI 工具生成的代码始终很重要。

10. 返回正在运行网站的浏览器并浏览新功能！
11. 确信一切正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，你探索了如何使用 GitHub Copilot Agent Mode 为 Tailspin Toys网站添加新功能。你了解到：

- GitHub Copilot Agent Mode 可以跨 UI 和数据层实现新功能。
- Copilot Agent Mode 可以探索项目、识别相关文件并协调更改。
- 合并到代码库前应审查 Copilot Agent Mode生成的更改和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为它创建拉取请求。

### 额外探索练习：实现分页

随着游戏数量增加，需要启用分页。使用本练习中掌握的技能，提示 Copilot更新站点以实现分页。代码方面可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 规划分页方式，如允许用户选择页面大小或固定每页数量。
- 编写提示词时，向 Copilot提供实现所需的清晰指导。
- 可能需要与 GitHub Copilot迭代，请求更改并提供上下文。这是使用 Copilot的正常流程！

## 资源

- [Copilot ask、edit 和 agent mode：用途及使用时机][choose-mode]
- [VS Code中的 Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
