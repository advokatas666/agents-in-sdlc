---
title: "第 3 课 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 协商方案，使用 Autopilot 根据问题构建筛选功能，并在交互模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加了一个小功能，但较大的更改需要更稳健的流程。GitHub Copilot CLI 可与组织现有的流程配合工作，确保我们以正确方式构建正确内容。这是多节课中的第一节，你将遵循典型的代理驱动开发流程：先使用问题生成新功能，再确保代码有效、功能符合预期，并最终成功合并到项目中。

> [!NOTE]
> 在整个功能工作流中，你将使用相同的对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里会采取简化方式，以便专注于核心概念。

在本课中，你将：

- 从 GitHub 问题启动新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理并创建功能 PR。

## 场景

Tailspin Toys 的目录正在扩大，访问者需要按类别和发行商筛选游戏。待办事项中的问题描述了该功能，但在编码前需要对合并类别等细节达成一致。你将使用 Plan 模式解决这些决策，然后使用 Autopilot 授权有界的实现。

## 背景

将 AI 编码代理引入开发流程不会改变基本原则，甚至会使这些原则更加重要！大多数开发人员遵循以下流程：

1. 从描述所需工作的已录入问题开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 在代码审查通过且持续集成成功后合并代码。

> [!NOTE]
> 根据你的团队和组织，具体细节可能有所不同，但大多数流程都是上述主题的变体。

坚持这种标准方法，可确保 AI 生成的代码满足既定需求，并经历与手写代码相同的审核过程。

## 对话模式

**对话模式**控制代理的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **交互模式**：你与代理协作。代理建议更改，并在继续前等待你的输入。
- **Plan 模式**：代理先创建计划，并禁止编辑项目文件。
- **Autopilot 模式**：代理自主工作，包括编写代码、运行测试并迭代，直到任务完成。

先从 Plan 模式开始，审查计划，然后使用 Autopilot 实现计划。

## 从问题开始

开始筛选工作前，返回 Codespace 并确保存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重启再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示所有问题。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的问题。
9. 按 <kbd>C</kbd>将问题添加到提示词，并返回 **Session**选项卡。

请注意，提示词现在以 `#7`（或类似编号）开头。`#`允许你将 GitHub 上的问题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划让你有机会在将功能实现或任务交给 Copilot 前确定方法。对于复杂工作，花一点时间规划始终是好主意。现在切换到 Plan 模式，并要求 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在上一步添加的问题引用后输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始制定计划！它首先会探索项目，然后确定最佳方案。

3. 在此过程中，Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答；此处没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划的任何部分不符合你的决定，请要求 Copilot 修改。

## 批准 Autopilot

计划已编写并审查完毕，现在可以实现它了！让 Copilot 使用 Autopilot 完成工作。

Autopilot 会在它认为任务完成前持续迭代处理问题。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你所安装版本中标注相似的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 遵循既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样进行审查，然后再合并。现在我们一边审查代码，一边运行站点，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入交互模式。确认模式指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与问题以及规划期间做出的决定进行比较。
4. 代码审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并要求 Copilot解决任何失败。

## 探索新功能

代码看起来不错，但能否运行？我们会像之前一样启动应用，并通过 Codespaces 转发的端口打开站点。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及计划中约定的组合。
4. 确认重置和空结果行为符合问题及你的决定。
5. 返回 Codespace，并要求 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同对话模式构建并审查了一个功能。在本课中，你：

- 从 GitHub 问题启动了新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，我们深入了解代码生成方式，确保它遵循文档化的实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
