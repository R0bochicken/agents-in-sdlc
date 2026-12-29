---
title: "练习 4 - 使用自定义指令引导 Copilot"
description: "了解存储库指令、添加文档标准，并将其应用到筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。现在你已完成筛选功能，可以了解 Copilot 使用的指令、添加文档标准并应用到代码。

## 指令文件

自定义指令可为 Copilot 提供上下文和偏好，使其更好地理解你的编码风格和需求。指令分为两类：

- `.github/copilot-instructions.md`：针对存储库每次请求都会提供给 Copilot 的单个指令文件。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供的指令文件。

> [!NOTE]
> 不同环境对指令格式的支持可能有所不同。使用特定格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 浏览项目中的自定义指令

1. 打开 `.github/copilot-instructions.md`，了解项目描述和编码指导。
2. 浏览 `.github/instructions`，查看 Astro、Drizzle、测试等方面的指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段。
4. 打开 `.github/instructions/drizzle.instructions.md`，了解指令如何拆分并引用其他文件和项目示例。

## 更新指令以符合团队要求

在 `.github/copilot-instructions.md` 的 **Code formatting guidance** 部分末尾添加以下项目：

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

保存文件后退出并恢复筛选对话，以便 Copilot 从新指令开始而不丢失功能上下文。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
