---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应让 Copilot 随时获得相应指导。[指令文件][instruction-files]不仅描述你希望编写什么代码，还描述代码应如何结构化。现在筛选功能已构建完成，你将探索 Copilot 使用的指令、添加文档标准并将其应用于代码。

在本课中，你将：

- 探索存储库指令和路径限定的指令文件如何传递给代理。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

和所有优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套准则和要求，其中包括：

- 注释应解释意图和不明显的决策，而不是重述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应记录其 `Props` 合约，相关代码更改时注释应保持同步。
- 保留现有格式和 lint 指导。

通过指令文件，你可以确保 Copilot 获得正确信息，以符合上述实践完成任务。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。此功能可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定首选编码约定、库以及希望包含的注释类型。你可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：一个会随存储库的**每个**请求发送给 Copilot 的指令文件。该文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供准则。

> [!NOTE]
> 其他指令格式及其支持因环境而异。在依赖某种特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

为开始练习，启动项目中已包含一组指令文件。在进行更改并观察影响之前，先探索现有内容。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不要在终端中）打开 `.github/copilot-instructions.md`。
3. 查看该文件，留意项目简介及其编码指导。这些指令适用于此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它设置一个 glob，以确定哪些文件适用这些指令。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意它链接到其他指令文件和现有项目文件。这允许你将大型指令集拆分为较小且可复用的文件，并将 Copilot 指向可参考的示例。

## 更新指令文件以匹配团队准则

现有文件是良好开端，但仍有差距。修改核心的 `copilot-instructions.md` 文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的部分，大约位于第 35 行。
2. 将以下内容添加为最后一个项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时使用新指导。

1. 如果筛选对话仍在打开状态，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支上的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你已探索 Copilot CLI 如何从指令文件获取上下文，并将新标准应用于你的功能。具体而言，你：

- 探索了存储库指令和路径限定的指令文件如何传递给代理。
- 更新了指令文件以确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
