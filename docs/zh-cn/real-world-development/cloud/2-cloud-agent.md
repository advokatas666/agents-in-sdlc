---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

很少有组织没有技术债务，未解决的安全问题、需要更新的遗留代码，或因暂无时间实现而长期滞留在待办事项中的功能请求，都属于技术债务。GitHub Copilot 云代理可执行更新代码、添加功能等任务，且工作方式是自主的。代理完成工作后，会生成供人类开发人员审查的草稿 PR，从而卸载繁琐任务并加速开发流程，让开发人员专注于更宏观的事项。

你将通过 Copilot 云代理探索：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 明确限定问题范围的重要性。
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初创建该站点第一版的承包商将文档留在了不理想的状态——更准确地说，是完全缺少文档。第一步，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备改进游戏发现体验。他们希望每款游戏的详情页显示相关游戏，即同一类别中的其他作品，以便用户继续浏览。他们目前不需要完全完善的实现，只希望获得可用于 UX 验收测试的内容。这个需求目前是阻塞项，但还有其他优先级更高的问题。

这些任务通常容易被延迟，正适合分配给 Copilot 云代理。云代理会异步处理任务，让开发人员专注于其他工作，完成后再回来审查 Copilot 的成果并确认一切符合预期。

## 使用 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式与人类开发人员类似。与人类协作一样，云代理支持多种方式，包括[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。你可以在会话进行中或完成后查看 Copilot 的会话；方案准备好供你审查时，代理会在拉取请求中标记你。

## 明确限定指令范围的重要性

GitHub Copilot 并不神奇；你不能跳过思考。即使看似简单的操作，在深入分析后也会带来复杂性，因此[应谨慎限定交给 Copilot 云代理的任务范围][cloud-agent-best-practices]。将它视为 AI结对程序员：分阶段工作、学习、实验并随时调整。增加生成式 AI 不会改变软件开发的基本原理。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果你已完成自定义指令实践，应该已看到 `.github/copilot-instructions.md`的作用；如果还没有，现在是快速查看的好时机。在将任务分配给 Copilot 云代理前，请只读查看此存储库中已有的指令文件，以便稍后发现其影响。

在存储库的 GitHub 网页界面或正在运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：审查 **Code standards**部分，特别是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意将这些指令限定到 `**/*.test.ts`文件的 `applyTo`frontmatter。

在下一节将 `Code lacks documentation`问题分配给云代理时，请留意生成的拉取请求中的 TSDoc 文档注释、TypeScript 约定和注释标题；这些都来自指令文件。后续练习审查 PR 时会再次说明。

## 为 Copilot 云代理设置开发环境

无论由谁参与，编写代码通常都需要特定环境和一些设置脚本，以确保环境处于良好状态。将任务分配给以类似 SWE 方式工作的 Copilot 时也是如此。

云代理在工作时使用 [GitHub Actions][github-actions]构建环境。你可以创建一个[特殊设置工作流][setup-workflow]，在 `.github/workflows/copilot-setup-steps.yml`中配置，并在它开始工作前运行。这会让代理获得所需开发工具和依赖项。本实验已提前完成配置，以确保 Copilot 能访问 Node.js、项目依赖项、用于端到端测试的浏览器二进制文件以及为这个单体 Astro 应用迁移并初始化的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许通过存储库的“Actions”选项卡手动运行工作流
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 使用各步骤实际所需的最低权限
    permissions:
      # 如果设置步骤需要克隆存储库，请授予 contents: read
      contents: read
    steps:
      # 从存储库检出代码
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置：Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

该工作流看起来与其他 GitHub 工作流相似，但有几个关键点：

- 它包含名为 `copilot-setup-steps`的单个作业。
- 作业会在 GitHub Actions 中 Copilot 开始处理拉取请求前执行。
- `workflow_dispatch`触发器允许你在存储库的 **Actions**选项卡中手动运行工作流，便于在等待 Copilot 前验证它能否成功运行。

## 添加文档

每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺少文档。此类技术债务通常得不到解决，会降低生产力，增加维护代码库和让新开发人员融入团队的难度。幸运的是，Copilot 擅长创建文档，因此这是一个适合分配给 Copilot 云代理的问题，它会在后台生成所需文档。

1. 在新浏览器标签页中导航到 github.com 上的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新问题对话框。
4. 选择 **Blank issue**创建问题。
5. 将标题设为 `Code lacks documentation`。
6. 将描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**创建问题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

   ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

10. 选择 **Pull Requests**选项卡。
11. 打开新生成的拉取请求，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，你应看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 生成 PR 徽章可能需要几分钟。代理会创建环境、运行上述工作流、分析项目并确定解决问题的最佳方案。

13. 审查列表及其计划完成的任务。
14. 向下滚动拉取请求时间线，应看到 Copilot 已开始处理问题的更新。
15. 选择 **View session**按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新的状态。

16. 注意你可以滚动查看实时会话，以及 Copilot 如何探索代码、理解状态、暂停思考并决定适当方案，随后创建代码。

此过程可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让你专注于其他工作。我们将利用这一特性：既将另一项任务分配给云代理，也将注意力转向编写代码。

## 将相关游戏部分添加到游戏详情页

如前所述，GitHub Copilot 云代理的一大优势是工作分割：你可以专注于一组任务，而它专注于另一组任务。虽然为设计团队添加相关游戏部分可能不需很久，但节省出的时间可用于其他任务。让我们将其分配给 Copilot 云代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新问题对话框。
4. 选择 **Blank issue**使用空白模板。
5. 标题设为 `Show related games on the game details page`。
6. 描述设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**创建问题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

   ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，你应看到问题第一条评论出现一组 👀，表示 Copilot 正在处理！

![Copilot 使用眼睛 emoji 表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理你的第二个请求！云代理的工作方式与 SWE 类似，不需要你持续监控，而应在完成后审查。现在将注意力转向创建和使用自定义代理。

## 总结和后续步骤

本课探索了 [GitHub Copilot 云代理][copilot-agents]。通过云代理，你可以将问题异步分配给 Copilot，以处理技术债务、创建新功能或协助迁移代码。

你探索了以下概念：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 明确限定问题范围的重要性。
- 将问题分配给 Copilot。

云代理正在后台努力工作，现在可以将注意力转向创建和使用自定义代理。[Copilot 云代理也可以使用 MCP 服务器][cloud-agent-mcp]并使用前面模块中探索的自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
