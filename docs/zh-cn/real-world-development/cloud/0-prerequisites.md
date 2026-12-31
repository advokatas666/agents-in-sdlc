---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习前，需要准备好所需环境。你将创建 Tailspin Toys 存储库的副本，并启动一个可用于编辑指令文件并审查云代理工作成果的 [codespace][codespaces]。

## 设置实验室存储库

要创建用于编写代码的存储库副本，请根据[模板][template-repository]创建实例。新实例将包含实验室所需的全部文件；在完成练习时，你将使用该实例。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验室存储库页面中选择 **Use this template** 按钮，以创建自己的存储库副本。然后选择 **Create a new repository**。

    ![Use this template button](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主持的活动，请按照导师提供的说明操作。否则，请在可使用 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下你创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中会用到它。

## 创建 codespace

接下来，你将使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟，但仍比手动安装所有服务快得多！你可以利用这段时间探索 GitHub Copilot 的其他功能，接下来我们会继续介绍。

> [!CAUTION]
> 将在后续练习中再次使用此 codespace。目前，请将它留在浏览器标签页中保持打开。

> [!NOTE]
> 此工作坊可在 codespace 或本地 [开发容器][dev-containers]中运行。两者都能确保环境预装完成的必需前置条件，以获得顺畅体验。如果希望在本地运行，请打开克隆的存储库，在提示时选择 **Reopen in Container**；VS Code 将构建与 codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验室存储库的副本！你也已开始创建 codespace，后续可在与 Copilot 云代理协作时使用它。

## 下一步

接下来添加云代理遵循的自定义指令。继续学习 [练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [GitHub Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
