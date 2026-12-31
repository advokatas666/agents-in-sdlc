---
title: "练习 4 - 管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在之前几项练习中，你要求 Copilot 云代理承担三项专注于改善用户体验和添加功能的独立任务。虽然云代理专为异步自治运行而构建，但监控这些任务仍然很重要。

GitHub.com 上有多种工具可用于管理分配给云代理的任务，包括 [agents 页面][agents-page]。从这个任务控制中心，你可以查看所有包含拉取请求（PR）的代理任务，探索已执行的操作，甚至引导进行中的会话以提供指导。

在本课中，你将：

- 浏览 agents 页面以监控云代理任务。
- 引导进行中的会话以请求其他功能。

## 场景

在分配代理创建高对比度模式后，团队意识到此时也适合添加浅色模式。由于工作已涉及更新站点样式并添加切换功能，因此顺便包含该功能很合理。你希望引导代理的工作，使其同时添加浅色模式和高对比度模式。

## 审查 Copilot 云代理任务

下面查看分配给 Copilot 云代理的所有任务当前状态。

1. 导航到 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 注意主窗格和左侧窗格中的任务列表。你应看到已分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot 已执行的任务，这些任务可能包括：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各个步骤。

> [!NOTE]
> 根据 Copilot 工作状态和采用的方法，实际列出的步骤会有所不同。

4. 同时注意右侧出现的拉取请求（PR）窗格。借助该窗格，可以查看 PR 和已更改文件，以便进一步监控。

## 引导云代理

既然已看到活动任务，现在要求 Copilot 在处理高对比度模式时同时添加浅色模式切换。

1. 选择指向添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。当你看到类似下方的消息时，就说明已经开始。
3. 在 **Steer active session while Copilot is working**对话框中，添加以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents 页面中的云代理任务截图，突出显示 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 注意 Copilot 如何确认提示词，并将它纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务！发送消息后，它会在完成当前步骤后把新请求纳入工作流程。

与之前一样，这可能需要几分钟，因此可以暂停片刻，回顾迄今学到和探索的内容。

## 总结和后续步骤

本课探索了 Copilot agents 页面，即监控和引导 GitHub Copilot 云代理任务的中央枢纽。借助这个任务控制中心，你可以跟踪所有活动和已完成任务、审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 浏览任务控制中心和 agents 页面以监控云代理任务。
- 重定向进行中的会话以请求其他功能。

随着 Copilot 完成无障碍功能，接下来可以转向[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
