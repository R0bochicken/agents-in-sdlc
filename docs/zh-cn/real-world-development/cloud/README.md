---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云端异步工作。你可以在 GitHub 上分配工作，云智能体会在后台进行处理：探索存储库、修改文件并创建拉取请求，同时你可以继续处理其他事项。

在这些练习中，你会添加云智能体需要遵循的自定义指令，然后分配一个 GitHub 议题并让智能体完成工作。你会审查并使用自定义智能体来调整其方法，在智能体仪表板中监控和引导会话，最后审查其拉取请求并迭代改进结果。

## 练习

| 练习 | 主题 | 描述 |
|------|------|------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体将遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查拉取请求，迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保你具备：

- [ ] 一个启用了 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 已为你的帐户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费获得 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此你可以使用该计划完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 所有 **Copilot Student、Pro、Pro+、Business 和 Enterprise** 计划均可使用云智能体；只有 Copilot Free 不包含该功能。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用它。

> [!NOTE]
> 本研讨会不涵盖 MCP。如需了解如何将 MCP 服务器用于 Copilot，请参阅 [CLI 研讨会](../cli/)或 [VS Code 研讨会](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
