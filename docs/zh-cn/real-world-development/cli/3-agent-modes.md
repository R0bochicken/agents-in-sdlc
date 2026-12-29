---
title: "练习 3 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确认方案，使用 Autopilot 根据议题构建筛选功能，并在交互模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

较大的更改需要更稳健的流程。GitHub Copilot CLI 可以采用组织现有的开发流程，确保实现正确的内容并遵循合适的方法。本课将从议题出发生成新功能，确保代码有效、功能符合预期，并最终成功合并。

## 场景

Tailspin Toys 的游戏目录不断扩展，访问者需要按类别和发行商筛选游戏。待办议题描述了功能，但如何组合筛选条件等细节需要在编码前达成一致。你将使用 Plan 模式确定方案，再使用 Autopilot 在限定范围内实现。

## 对话模式

对话模式控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可切换模式：

- **Interactive**：你与智能体协作，智能体提出修改并等待你的输入。
- **Plan**：智能体先制定计划，不得编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直到完成任务。

## 从议题开始

1. 返回 Codespace并确认星级评分拉取请求已合并。
2. 更新 `main` 并创建分支：`git checkout -b game-filters-cli`。
3. 运行 `copilot --yolo`。
4. 打开 **Issues**，选择标题为 **Allow users to filter games by category and publisher** 的议题，并将其添加到提示。

## 制定筛选功能计划

切换到 Plan 模式，然后要求 Copilot 制定实现计划。审查计划并提出修订，直到方案符合你的决定。

## 批准 Autopilot

审查计划后，选择 **Accept plan and build on autopilot (recommended)**。确认模式指示器显示 **Autopilot**，并观察智能体生成代码、运行测试并迭代。

## 审查并验证实现

切回 Interactive 模式，输入 `/diff` 审查筛选实现和测试，将结果与议题及计划决定进行比较，并解决检查失败。

## 浏览新功能

启动应用，在 Codespaces 转发的端口中打开站点，尝试类别筛选、发行商筛选及计划中约定的组合，确认重置和空结果行为符合议题要求。
