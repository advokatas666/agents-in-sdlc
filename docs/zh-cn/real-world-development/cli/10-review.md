---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在持续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI，完成了：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预置筛选问题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选问题出发，在 Plan 模式中定义方案，在 Autopilot 模式中构建，并在交互模式中审查。
- 使用自定义指令引导代理，然后自定义现有的 `quality-checks` 技能并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择质量保障（QA）自定义代理，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整筛选更改，并为筛选 PR 授权 Agent Merge。
- 探索用于上下文、模型、共享和可选云委派的斜杠命令。

## 交付成果

工作坊包含两个 PR 里程碑，每个里程碑都位于基于更新后 `main` 创建的独立分支上：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：**实现筛选、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置并包含相关测试。

从规划筛选到创建 PR，你使用了相同的对话和分支。为了简化工作坊，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过自动测试、浏览器检查以及 Copilot 经由 MCP 的浏览器探索多种方式审查了代码。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 会在创建 PR 前将这些结果与需求审查和测试覆盖率结合起来。

新增测试应弥补真实缺口；无需新增测试且 QA 运行正常也是正确的。授权合并前，应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会塑造其工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可在各次对话中复用这些自定义项，并随团队需求变化进行调整。指令用于设定标准，技能描述可重复任务，自定义代理定义专用角色，MCP 服务器连接外部工具。审查实际更改和工具结果，而不只审查代理摘要。

使**模式和模型**与任务匹配。使用 **Plan**在构建前思考方案，使用 **交互模式**在聚焦更改时保持参与，使用 **Autopilot**处理范围明确的任务。日常编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文的重要性与基础设施相同。清楚描述要构建什么、原因以及如何构建，会显著改变输出。

## 更多探索

你已掌握核心工作流。还有一些值得了解的 CLI 功能：

- `/review`：让代码审查代理分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云代理。

## 后续步骤

提高任何工具使用水平的最佳方法就是持续使用！可将它用于生产代码、兴趣项目，以及你构思多年却迟迟未动手的小应用。与团队分享经验，也向他们学习。并且请像往常一样，探索文档。

如果你希望从终端扩展 Tailspin Toys，请继续可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot 云代理工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
