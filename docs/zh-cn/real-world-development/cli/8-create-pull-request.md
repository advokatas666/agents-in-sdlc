---
title: "第 8 课 - 创建并合并功能拉取请求"
description: "创建筛选功能的拉取请求，审查 Agent Merge，并合并经过验证的更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你的筛选实现、指令更新、技能更新、质量保障（QA）配置和测试已保存在同一个分支上。现在可以一起审查，并创建拉取请求。星级评分拉取请求（PR）由你亲自合并；这次将允许 **Agent Merge**管理流程。

> [!NOTE]
> 通常情况下，我们会将功能、指令更新、技能更新和 QA 代理拆分到几个独立 PR 中。为简化工作坊，你已在一次对话和一个分支中保留完整的筛选与质量工作流，并将全部工作纳入此 PR。

在本课中，你将：

- 了解 Agent Merge 是什么，以及它如何自动化合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你已使用 Copilot 规划、实现和验证一个功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时将合并授权保留在开发人员手中。

## Agent Merge 简介

**Agent Merge**自动化落地拉取请求所需的剩余工作。启用后，Copilot 会处理阻塞 PR 的事项，包括修复失败的持续集成（CI）检查、回复审查评论，以及在需要时变基，然后在存储库允许时启用 GitHub 自动合并。

目前为止，你一直亲自选择 **Merge pull request**。Agent Merge 可以承担这一职责。启用它之前，应审查工作成果并判断它已准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部创建，下面一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开代理对话框。
3. 从选项列表中选择 **Default**并按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监视 PR 上的持续集成过程。所有检查成功后，它会执行合并。
7. 确认看到类似于 “PR #14 was squash-merged successfully.”的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或缺失权限。如果它被阻止，请阅读报告的原因，并在你的存储库允许时手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge 是什么以及它如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、共享和可选云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
