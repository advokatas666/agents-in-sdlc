---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]允许你创建专门针对开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents`文件夹中使用 Markdown 文件定义代理，你可以向 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可以把专业知识编写为可复用代理，例如强制遵循 [WCAG][wcag]合规性的无障碍代理、遵循安全编码实践的安全代理，或维持一致测试模式的测试代理。

自定义代理由项目 `.github/agents`文件夹中的 Markdown 文件定义，也可在全局 `~/.copilot/agents`中定义。每个文件都包含至少含 `name`和 `description`的 YAML frontmatter，后接定义代理行为、专业领域和指令的 Markdown 提示。

### 自定义代理与代理技能的比较

自定义代理与[代理技能][agent-skills-concept]存在一定逻辑重叠。两者主要都使用 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分方式是：**自定义代理**是执行者，**技能**是工具。

自定义代理拥有自己的上下文窗口，并可在工作过程中编排技能，甚至编排其他代理。在本实验中，无障碍自定义代理会根据无障碍准则审查并更新站点；它可能调用拉取请求工作流技能或运行和管理测试的技能来完成工作。

> [!NOTE]
> 作者自定义代理没有唯一的“正确”方法。与任何 AI 应用一样，应进行测试和迭代，以找到适合环境和场景的方式。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保其众筹平台可供所有用户使用，无论他们的视觉能力或偏好如何。最近的用户反馈表明，由于文本与背景色对比不足，一些用户发现当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现一种可由用户开启和关闭的高对比度模式。

由于无障碍至关重要，你希望尽快实现该功能。接下来将使用自定义代理生成所需功能。

在本练习中，你将：

- 审查现有无障碍自定义代理。
- 在 Copilot Chat中使用无障碍代理实现高对比度模式。

## 审查无障碍自定义代理

系统已为你创建无障碍自定义代理。下面审查其内容，以了解它将如何引导 Copilot。

返回 codespace，打开终端，并从 `main`切出一个全新分支用于无障碍工作（练习 3 中的筛选 PR 应保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须在 frontmatter 中包含 `name`和 `description`。

3. 浏览并审查后续章节，其中包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 的代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义代理

VS Code会在 Copilot Chat视图底部的代理下拉列表中显示 `.github/agents`中定义的每个自定义代理。可选择一个自定义代理，将聊天会话限定于该代理的指令和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异。

1. 如果尚未选择，请在 Chat视图的代理下拉列表中选择 **Agent**。

   ![Chat视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的代理下拉列表（它显示当前代理，默认为 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示词：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat开始工作：它会探索代码库、提议更改并编辑项目文件。每次编辑都会在聊天中以内联形式显示文件路径和差异供审查。
6. 编辑应用时，**Files changed**指示器会更新，显示代理已修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际更改存储库，可能编辑现有 Astro组件、CSS和相关测试。

你将在下一练习中审查并引导正在进行的工作。

## 总结和后续步骤

本课探索了 GitHub Copilot 中针对特定任务和领域定制的[自定义代理][custom-agents]。通过自定义代理，你可以将团队的专业知识和标准编入可复用代理，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义代理的定义方式。
- 在 Copilot Chat代理模式中使用自定义代理。

接下来，你将[监控并引导代理工作][next-lesson]：审查实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE中创建自定义代理][creating-custom-agents-ide]
- [VS Code中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot中的自定义代理][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
