---
title: "练习 6 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中配置或检查 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分，还需要处理数据、外部服务和自动化。MCP 服务器让 Copilot 超越 CLI 内置能力，获得更多工具和服务。

## 什么是 Model Context Protocol（MCP）？

[Model Context Protocol（MCP）][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信，并实时访问信息、代表你执行操作。

常见的 MCP 服务器包括：

- **[GitHub MCP Server][github-mcp]**：用于管理 GitHub 存储库、议题和拉取请求。
- **[Playwright MCP Server][playwright-mcp-server]**：提供 Playwright 浏览器自动化能力。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样审慎使用 MCP 服务器。使用前请审查源代码、核验发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果尚未配置 Playwright MCP，请在 Copilot CLI 中运行 `/mcp add`。名称填写 `playwright`，服务器类型选择 **STDIO**，并在 **Command** 中填写：

```plaintext
npx -y @playwright/mcp@latest --headless --no-sandbox
```

使用 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存，然后按 <kbd>Esc</kbd>退出。

## 请 Copilot 使用 Playwright 探索功能

请 Copilot 启动应用并使用 Playwright MCP，根据议题和计划检查筛选功能，不修改实现，并在完成后停止服务器。

Copilot 会启动服务器、操作浏览器、停止服务器并提供报告。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
