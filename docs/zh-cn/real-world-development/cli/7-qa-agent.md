---
title: "练习 7 - 创建并使用 QA 智能体"
description: "创建一个自定义 QA 智能体，将议题要求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在将这些能力整合到一个具有明确 QA 流程的自定义智能体中。

## 自定义智能体简介

自定义智能体是在 Markdown 配置文件中定义的专用 Copilot。配置文件描述智能体的用途、指令和可用工具。你将为本研讨会在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

## 创建 QA 配置

请默认智能体创建名为 QA 的自定义智能体，要求它根据议题和约定要求检查功能、遵循存储库指令、运行 `quality-checks` 技能、使用 Playwright MCP 验证行为，并在覆盖不足时添加测试。

要求它将每项要求报告为通过、失败或受阻，并提供证据；修改实现代码前必须询问；不得提交更改或创建拉取请求。

## 检查配置

输入 `/diff` 并打开 `.github/agents/qa.agent.md`，确认智能体捕获了预期的 QA 流程和边界。

## 针对议题运行 QA

使用 `/agent QA` 激活智能体，然后请它审查筛选功能是否满足议题和计划中的决定。
