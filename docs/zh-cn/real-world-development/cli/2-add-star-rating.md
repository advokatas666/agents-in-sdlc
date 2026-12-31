---
title: "第 2 课 - 添加星级评分：快速实现的改进"
description: "使用 Copilot CLI 小幅修改游戏卡片，在转发的浏览器中审查，并作为你的第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试过一次对话，可以开始对项目做出第一个更改。保持改动小而聚焦：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。你将要求代理展示评分，审查更改，并作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 要求代理对项目做一个小改动。
- 使用 `/diff` 审查更改。
- 运行应用，在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，而且评分已显示在游戏详情页上。不过，主页的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，你将让代理在每张卡片上显示现有评分——这是一个小而完整的改动，非常适合第一次会话。

## 对话结构

**对话**是你使用 Copilot CLI 完成任务的环境。与 Copilot 应用不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话允许你稍后返回相同讨论，而文件和分支在磁盘上仍保持普通 Git 状态。

一次对话中会看到三类内容：提示词和代理的回复、代理探索及编辑文件时的工具活动，以及可使用 `/diff`检查的更改。

## 开始对话并请求更改

现在开始新对话以实现功能。

1. 返回 Codespace。
2. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要代码。你现在已使用 Copilot CLI 添加了一个新功能！

## 审查差异

在合并前应审查所有 AI 生成的更改，即使改动很小。现在就在 Copilot CLI 中探索这些更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认卡片在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审查 Copilot 运行的检查结果，并要求它修复所有失败。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与其他生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此你的确切代码可能有所不同。应审查行为，而不是期望一种完全相同的实现。

## 检查更改

当然，不应只阅读代码并假设它能正常运行。请 Copilot 启动网站，以便我们在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 确认游戏卡片显示满分为五的评分。
4. 返回 Copilot，并要求它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在已创建该功能！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认代理提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL。
4. 审查更改的文件和检查。
5. 准备就绪后，选择 **合并拉取请求**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 发布了第一个更改！具体而言，你：

- 在功能分支上启动了聚焦的 Copilot 对话。
- 指导代理对游戏卡片进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选问题出发，使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
