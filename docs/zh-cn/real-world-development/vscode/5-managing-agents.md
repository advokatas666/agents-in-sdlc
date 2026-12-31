---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

将 GitHub Copilot设为代理模式后，它会自主探索代码库、提议更改、编辑文件并运行命令。由于工作正在你的机器上实时发生，VS Code中的 Copilot Chat可以实时显示每次工具调用和文件编辑。你可以内联审查每个差异，接受或拒绝单独更改，并通过后续提示引导对话，以改进或扩展工作，而无需离开编辑器。

在本练习中，你将：

- 实时监控无障碍代理的工作。
- 审查并接受提议的文件编辑。
- 在会话进行中引导代理，在高对比度旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。工作进行中，设计团队提出了额外请求：希望添加浅色模式切换，以便不喜欢默认深色主题的用户使用。无需从头开始新对话，可引导现有会话扩展工作。

## 监控 Copilot的进度

Copilot Chat视图会显示代理执行的每一步，包括探索的文件、运行的命令和提议的编辑。每次文件编辑都会在聊天中以内联差异及 **Keep** / **Undo**控件显示。

1. 返回练习 4中的 Copilot Chat视图。
2. 代理工作时，滚动聊天以查看每次工具调用。你会看到文件读取、文件编辑以及代理请求运行的终端命令。
3. 代理提议文件编辑时，差异会内联显示：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**撤销更改，让代理重新尝试。
4. 可在聊天顶部打开 **Files changed**指示器，查看此会话中代理修改的完整工作集。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），代理会暂停并显示 **Allow**提示。只批准你认为安全的命令。

5. 等待代理完成高对比度模式实现；应看到一条总结所做更改的最终消息。

## 引导代理添加浅色模式

高对比度模式已实现，下面继续同一对话，添加浅色模式切换。由于继续相同聊天会话，代理会保留此前所有上下文，包括修改的组件、使用的样式方式和设置的本地存储模式。

1. 在 Copilot Chat输入框中发送以下后续提示词：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 代理会从中断处继续，探索已做更改并提议浅色模式添加项。
3. 与审查高对比度更改一样，审查每个新增编辑。对每个差异使用 **Keep**或 **Undo**。
4. 如果代理朝不希望的方向发展，例如尝试以不喜欢的方式重构切换 UI，可选择聊天输入框旁的 **Stop**按钮停止，然后发送澄清性后续消息。

> [!TIP]
> 引导进行中的会话比从头开始更快。可使用后续提示词调整（“简化 CSS——使用 CSS变量，不要重复选择器”）、纠正方向（“不要添加第三个切换，将浅色模式整合到现有设置面板中”），或扩展范围（“还为两个切换添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查代理涉及的所有内容。

1. 在 VS Code中打开 **Source Control**视图。
2. 审查完整的已更改文件列表，应看到 Astro组件、样式和相关测试的更新。
3. 打开几个已更改文件并逐一审查差异。确认自定义代理的无障碍模式已落实，包括 ARIA属性、键盘导航、语义化 HTML和本地存储持久化。
4. 满意后，在 Source Control面板暂存并提交更改。将在[下一课][next-lesson]发布它们。

## 总结和后续步骤

你使用 Copilot Chat代理模式监控并引导进行了中的会话：在编辑落地时审查每个文件编辑，接受或拒绝更改，并发送后续提示词以扩展工作且不丢失上下文。

在本课中，你探索了：

- 实时监控代理工作。
- 接受或拒绝单独文件编辑。
- 使用后续提示词在会话进行中引导代理。

在[下一课][next-lesson]中，你将把无障碍工作发布为拉取请求，并审查本地自定义代理在实验中生成的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
