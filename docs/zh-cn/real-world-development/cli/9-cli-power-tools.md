---
title: "练习 9 - Copilot CLI 实用工具"
description: "了解 Copilot CLI 的斜杠命令、会话和工作流工具。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI 提供斜杠命令和会话工具，可帮助你管理对话、审查更改和委派工作。

## 常用命令

- `/diff`：审查智能体修改的文件。
- `/new`：开始新会话。
- `/resume`：恢复已保存的会话。
- `/agent`：选择自定义智能体。
- `/mcp add`：配置 MCP 服务器。
- `/pr create`：创建拉取请求。
- `/exit`：退出 Copilot CLI。

## 实用工作流

在不同分支或工作树中开始聚焦会话，使用 `/diff` 进行审查，并通过拉取请求将已验证的修改合并回 `main`。
