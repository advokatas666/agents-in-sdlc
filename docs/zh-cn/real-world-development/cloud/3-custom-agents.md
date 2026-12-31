---
title: "练习 3 - 自定义代理"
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

你将通过自定义代理探索以下内容：

- 自定义代理的定义方式。
- 将任务分配给自定义代理。

## 场景

Tailspin Toys 致力于确保其众筹平台可供所有用户使用，无论他们的视觉能力或偏好如何。最近的用户反馈表明，由于文本与背景色对比不足，一些用户发现当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现一种可由用户开启和关闭的高对比度模式。

由于无障碍至关重要，你希望尽快实现该功能。接下来将使用自定义代理生成所需功能。

## 审查无障碍自定义代理

系统已为你创建无障碍自定义代理。下面审查其内容，以了解它将如何引导 Copilot。

返回 codespace，然后审查无障碍自定义代理文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须在 frontmatter 中包含 `name`和 `description`。

3. 浏览并审查后续章节，其中包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 的代码示例。
   - 常见陷阱和错误列表。

## 创建并分配问题

任务控制中心是管理环境中所有代理工作的中央位置。你可以将任务分配给 Copilot 云代理、监控任务，甚至重定向任务并提供更多指导。现在先将创建高对比度模式的任务分配给 Copilot。

1. 导航到你的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新问题对话框。
4. 选择 **Blank issue**创建新问题。
5. 将 **Title**设为 `Add high contrast mode to website`。
6. 将 **Description**设为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create**创建问题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。
9. 从自定义代理列表中选择 **Accessibility agent**。

    ![云代理分配界面，突出显示自定义代理和无障碍代理](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结和后续步骤

本课探索了 GitHub Copilot 中针对特定任务和领域定制的[自定义代理][custom-agents]。通过自定义代理，你可以将团队的专业知识和标准编入可复用代理，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义代理的定义方式。
- 将任务分配给自定义代理。

Copilot 正在实现高对比度模式，现在可以将注意力转向[在任务控制中心监控和引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [在组织中准备使用自定义代理][org-custom-agents]
- [在企业中准备使用自定义代理][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云代理][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
