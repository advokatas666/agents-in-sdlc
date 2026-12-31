---
title: "练习 5 - 迭代"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你已使用 GitHub Copilot 完成多项旨在改善用户体验和添加功能的任务。你要求 Copilot 为代码添加文档，为设计团队构建可迭代的相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。下面探索代码更改，并在必要时向 Copilot 提供反馈以改进成果。

### 场景

正如多次强调的那样，软件设计和 DevOps 的基本原理不会因生成式 AI 的加入而改变。我们始终应审查生成的代码，并按正常的 DevOps 流程推进。基于此，先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能生成的建议，再对其余团队开放审查。

## 安全与 GitHub Copilot 云代理

由于 Copilot 云代理异步且无需监督地执行任务，因此已实施若干安全限制以确保一切安全。这些措施包括：

- Copilot 对存储库只有读取权限，对其代码所使用的分支只有写入权限。
- 云代理在 GitHub Actions 中运行，并在其中创建独立的一次性环境进行工作。
- 任何 GitHub Actions 工作流都需要人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先探索 GitHub Copilot 云代理生成的第一个拉取请求（PR），即为代码添加文档的 PR。此任务将在 GitHub.com 的标准 PR 界面中执行。

> [!NOTE]
> 浏览 PR 时可能看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认对外部资源的访问有限，包括对外部 MCP 服务器的调用。如有需要，可[为 Copilot 云代理自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更明确标题的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会包含 **[WIP]**标志。若如此，请等待 Copilot 完成。这可能需要几分钟，可利用这段时间休息或回顾迄今的学习。

4. 拉取请求准备就绪后，选择 **Files changed**选项卡并审查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，包括新创建的 TSDoc 文档注释和其他文档。具体更改会有所不同。

   浏览更改时，请留意 TSDoc 文档注释、TypeScript 约定和注释标题。这些内容来自练习 2 开头审查的自定义指令文件。

6. 审查更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
7. 应看到一些工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应开始排队，并在 PR 的检查部分显示。若一切正常，单体 Astro 应用的项目检查应通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 PR 中的 Copilot 协作不是单向流程。你也可以像提及团队其他成员一样，在 PR 中的评论或代码内联评论中标记 Copilot。Copilot 会看到这些评论并启动另一个会话来处理。由于结果具有非确定性，无法提供固定的请求措辞。可请求 Copilot 更新的例子包括：

- 在每个代码文件顶部添加注释标题，简要说明文件用途。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 添加请求更改生成文档的评论，并像提及其他用户一样标记 **@copilot**。可使用上述建议之一，或提出你希望在代码库中看到的其他文档改进。
2. 选择 **View Session**观察 Copilot 完成工作。注意 Copilot 会启动新会话进行更新。
3. 可选择 **Back to pull request**返回拉取请求。

   ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应出现新提交。
5. 选择 **Files changed**选项卡审查更改。

可继续迭代，直到满意为止。满意后，可将 PR 从草稿状态转为准备审查，并合并到 main 分支。

![将 PR 转为准备审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为解决“在游戏详情页显示相关游戏”问题生成的 PR。

1. 在 GitHub.com 中返回你的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page**或更明确标题的 PR。
4. 选择 **Files changed**选项卡审查它生成的代码。
5. 审查更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
6. 应看到一些工作流正在等待批准。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应开始排队，并在 PR 检查部分显示。若一切正常，单体 Astro 应用的项目检查应通过。此过程可能需要几分钟。
9. **可选：**可切换到 Codespace 中的该分支，手动测试相关游戏功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能！与之前一样，可以与 Copilot 云代理迭代，请求更新。例如，你可能要求调整显示的相关游戏数量，或确保添加注释标题和 TSDoc 文档注释（请记住：分配任务时是在更新自定义指令之前！）。与之前一样，可在 **Conversation**选项卡中添加评论来提出请求，Copilot 会启动新会话。

## 审查无障碍功能

最后，审查使用自定义无障碍代理实现的无障碍功能。此 PR 应包括练习 3 中分配的高对比度模式，以及练习 4 在任务控制中心请求的浅色模式。

1. 在 GitHub.com 中返回你的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website**或更明确标题的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会包含 **[WIP]**标志。若如此，请等待 Copilot 完成。

4. 选择 **Files changed**选项卡审查它生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的切换 UI 组件。
   - 使用本地存储持久保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript代码。

6. 审查更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
7. 应看到一些工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应开始排队，并在 PR 检查部分显示。若一切正常，单体 Astro 应用的项目检查应通过。此过程可能需要几分钟。
10. **可选：**可切换到 Codespace 中的该分支，手动测试无障碍功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确保功能正常且页面重载后设置仍然保留。

请注意，自定义无障碍代理如何引导 Copilot 按无障碍最佳实践实现这些功能。如果发现无障碍问题或改进空间，可像之前的 PR 一样，在评论中标记 **@copilot**请求更新。

## 可选练习：继续委派

当你可以将真实待办事项交给云代理并转向其他工作时，代理效果最佳。养成这个习惯：在存储库中再创建几个问题并分配给 Copilot。可尝试：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云代理场景。在这些课程中，你：

- **审查了此存储库附带的自定义指令文件**，以便稍后看到其在云代理输出中的效果。
- **将问题分配给 Copilot 云代理**，并观察它异步设置环境、规划并执行。
- **创建并使用了**用于无障碍的自定义代理，添加高对比度和浅色模式切换。
- **将 Copilot agents 页面作为任务控制中心**，监控并在会话进行中引导无障碍会话。
- **审查并迭代云代理的拉取请求**，通过标记 `@copilot`请求更改并批准工作流。

## 审查和后续步骤

你已完成云代理场景。如需继续探索，其他场景可补充此处练习：

- 🖥️ **[VS Code 场景](../../vscode/)** — 在 IDE 中直接探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 场景](../../cli/)** — 在终端中交付两个经过审查的更改，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，并可通过 `/delegate`桥接回云代理。

在自己的存储库中，可尝试：

- 将重构或测试覆盖率问题分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
