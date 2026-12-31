---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI 与其他优秀 CLI 工具一样包含许多斜杠命令，用于交互并公开高级功能、后台信息和更多配置选项。你已使用 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`，下面再探索几个实用命令。

在本课中，你将：

- 使用 `/context`和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树和委派给云代理的可选命令。

## 场景

核心 CLI 工作流已经完成。现在来看管理上下文、切换模型、共享会话，以及可选地委派任务给 [Copilot 云代理][about-cloud-agent]等附加功能。

## 探索 Copilot CLI 上下文

处理较大或更复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，也可以使用斜杠命令自行检查或压缩。

1. 返回 Codespace；如果尚未打开，请从存储库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌使用量，以及上下文如何划分为系统指令、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来就很小，变化可能不明显。

> [!NOTE]
> 随着上下文窗口填满，Copilot CLI 会自动压缩。希望自行选择时机时使用 `/compact`。切换到不相关任务并希望全新对话时使用 `/clear`或 `/new`。

## 选择模型

不同模型具有不同优势，开发人员也可能有不同偏好。Copilot CLI 可列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人改进 AI 工具使用方式。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

1. 输入 `/help`并查看当前版本的 `/share`选项。
2. 如果希望共享此会话，请选择适合需求的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 在发送给他人或发布前审查导出内容。会话导出可能包含提示词、回复和项目详细信息。

发布链接或 gist 属于可选操作；不要发布团队无意共享的存储库或对话内容。

## 可选：横向扩展或委派

核心工作坊现已完成。Copilot CLI 还提供适用于大型任务的命令：

- `/fleet`可将独立子任务分配给多个子代理并并行运行。
- `/worktree`可为独立任务创建隔离的 Git 工作树。
- `/delegate`可将任务发送给 Copilot 云代理；它会异步工作，并可能创建拉取请求。

这些命令属于可选项，因为它们可能创建额外工作树或远程工作。尝试前，请先启动一个范围明确的新任务，并通过正常工作流审查结果。如需深入了解异步代理工作，请继续学习 [云代理工作坊][cloud-workshop]。

## 总结和后续步骤

在 Copilot CLI 中使用斜杠命令，可以配置工具、共享会话并查看后台情况。在本课中，你：

- 使用 `/context`和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了并行工作、工作树和委派给云代理的可选命令。

Copilot CLI 还提供更多斜杠命令，值得继续探索！现在通过[审查已学内容][next-lesson]收束学习旅程，并了解继续学习的后续步骤。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
