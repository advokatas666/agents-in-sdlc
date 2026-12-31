---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建一个 QA 自定义代理，将问题需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到具有明确定义 QA 流程的自定义代理中。

在本课中，你将：

- 探索自定义代理如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保障配置。
- 选择 QA 代理，并根据筛选问题审查其发现。

## 场景

在创建拉取请求（PR）之前，Tailspin Toys 希望对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致审查。自定义代理可以协调此 QA 流程并提供可复用的报告。

## 什么是自定义代理？

自定义代理是在 Markdown 配置文件中定义的 Copilot 专用版本。该配置文件描述代理的用途、指令和可用工具。在本工作坊中，你将在 `.github/agents/qa.agent.md`中定义 QA 角色，并在 Copilot CLI 中选择它。

你已使用的自定义工具各司其职：存储库指令描述团队标准，`quality-checks` 技能封装可重复检查，Playwright MCP 提供浏览器工具，QA 配置文件告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些组件，也不需要另一段对话。

## 创建 QA 配置文件

在创建功能 PR 前，你将要求 Copilot 创建可复用的 QA 配置文件。该配置文件既要定义 QA 执行的检查，也要定义其必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于交互模式。
2. 要求默认代理创建新的自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 棡查配置文件

使用新代理前，请审查其配置文件，确认 Copilot 已捕获预期的 QA 工作流和边界。这可防止不完整或范围过大的代理在你只希望验证功能时修改功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description`是必需项，`name`是可选项，但包含名称会让代理具有清晰的显示名称。
3. 阅读配置文件指令，并确认 QA 从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会报告支持性证据，在修改实现代码前询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置文件遗漏了任何职责或边界，请在继续前要求默认代理修改。

## 针对问题运行 QA

Copilot CLI 会在对话开始时加载项目代理。创建配置文件后恢复相同的筛选对话，然后选择 QA，以便它使用已加入上下文的问题和规划决定。

1. 使用以下提示词启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建代理后，它可能不会出现在可用代理列表中。但代理已经存在，上面的命令会激活它。

2. 使用以下提示词要求 QA 代理审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 代理开始工作！
4. 完成后阅读它提供的报告！

## 总结和后续步骤

你已向工作流添加可复用的专业角色，并审查了它的工作。在本课中，你：

- 探索了自定义代理如何使用指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保障配置。
- 选择了 QA 代理，并根据筛选问题审查了其发现。

现在，实现、技能更新、QA 配置、测试和验证报告已准备好供审查。接下来，你将[将它们整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
