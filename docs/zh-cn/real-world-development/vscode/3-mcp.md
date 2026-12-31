---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：Agent Mode][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你刚使用 Agent Mode构建了筛选功能。在创建拉取请求前，应确认它在浏览器中实际可用。无需手动点击应用，只需连接 **Playwright MCP服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 请 Copilot 使用它在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

Agent Mode 可以突破编辑器边界时会更强大。模型上下文协议（MCP）正是 Copilot实现这一点的方式，它为代理与外部工具和服务通信提供标准方法。

![显示 Agent Mode内部工作方式及其如何与上下文、LLM和工具（包括 MCP服务器和 VS Code扩展提供的工具）交互的示意图](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI代理提供与外部工具和服务通信的方式。通过 MCP，AI代理可以实时与外部工具和服务通信，从而访问最新信息（使用资源）并代表你执行操作（使用工具）。

这些工具和资源通过 MCP服务器访问，MCP服务器充当 AI代理与外部工具和服务之间的桥梁。MCP服务器负责管理 AI代理与外部工具（如现有 API或本地工具，例如 NPM 包）之间的通信。每个 MCP服务器代表一组不同的工具和资源供 AI代理访问。

常见的 MCP服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub存储库的 API，可执行创建存储库、更新现有存储库以及管理问题和拉取请求等操作。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化功能，可导航网页、填写表单和选择按钮等。

还有许多其他 MCP服务器可提供不同工具和资源。GitHub 提供 [MCP registry](https://github.com/mcp)，以提升生态系统的可发现性和贡献。

> [!CAUTION]
> 出于安全考虑，应像对待项目中的其他依赖项一样对待 MCP服务器。使用前，应仔细审查源代码、验证发布者并考虑安全影响。只使用可信的 MCP服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审查 MCP配置

`.vscode/mcp.json`文件配置此 VS Code工作区可用的 MCP服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 应看到已为你配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此 `github`条目随项目模板提供，因此 Copilot 能在上一练习中读取待办事项。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需在本地安装；VS Code通过 HTTP连接，并在 Copilot 首次使用工具时提示你使用 GitHub进行身份验证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器，这正是测试功能所需。

1. 在 `.vscode/mcp.json`中，添加与 `github`并列的 `playwright`条目，使文件如下：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志让 Playwright在无可见窗口的情况下运行浏览器；在没有桌面的 codespace 中这是必需的。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此 Playwright所需浏览器通常已安装。如果 Copilot报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code按需启动 MCP服务器：Copilot首次需要服务器工具时，VS Code启动服务器并要求确认是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会显示 **Start**操作。现在选择它以启动服务器并确认配置正确。
2. 如果 VS Code要求确认是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；若跳过此步骤，VS Code会在下一步骤 Copilot首次需要工具时启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供真实浏览器。代理可打开页面、导航、应用筛选并读取结果，而无需你逐步点击应用，然后总结观察到的情况。这是在不离开对话的情况下确认功能符合预期的最快方式。

底层中，Playwright MCP服务器基于页面的[无障碍树][playwright-mcp-server]而非截图工作。这意味着代理会像辅助技术一样，根据按钮、链接、列表项等结构化且带标签的元素进行推理；快速功能检查也可兼作轻量级无障碍检查。

服务器已连接且应用正在运行后，请 Copilot执行你刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 将通过 Playwright MCP服务器启动浏览器，逐步执行并报告发现。将摘要与问题中的验收标准对照；若发现异常，请提出后续问题或要求修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动再发送提示词。Copilot 首次使用 Playwright MCP服务器时可能需要下载浏览器；若报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求（PR），由团队审查。第一步是发布 `filtering-vscode`分支。

1. 导航到 codespace 的 **Source Control**面板并审查 Copilot 所做的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![显示已更改内容的 Source Control面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求有多种方式，包括通过 github.com或 GitHub 命令行界面（CLI）。既然已在使用 GitHub Copilot，就让它创建 PR！它可以查找相关问题并创建关联该问题的 PR。

1. 导航到 Copilot Chat 面板，并选择 **New Chat**开始新会话。
2. 确保代理下拉列表中选择了 **Agent**，让 Copilot使用 GitHub工具。
3. 请 Copilot创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 按需选择 **Continue**，允许 Copilot执行收集信息和操作所需的任务。首次使用 GitHub工具时可能提示进行 GitHub身份验证；按照提示授权即可。
5. 注意 Copilot如何搜索问题、找到正确问题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但暂时**不要合并**。

## 总结和后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 在交付前使用它在浏览器中手动测试筛选功能；
- 发布了分支并为筛选工作创建了拉取请求。

你使用 MCP服务器**测试**了功能，但 MCP只是扩展 Copilot的一种方式。接下来，[创建自定义代理][next-lesson]以简化无障碍审查等聚焦任务。

## 资源

- [MCP 是什么，为什么人人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
