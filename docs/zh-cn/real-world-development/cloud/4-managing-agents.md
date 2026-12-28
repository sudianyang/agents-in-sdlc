---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几节练习中，你让 Copilot 云智能体执行了三项独立任务，用于改善用户体验并添加功能。云智能体虽然异步、自主地工作，但监控这些任务仍然很重要。

可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 Mission Control 中，可以查看所有具有未关闭拉取请求（PR）的智能体任务、了解执行的操作，还可以引导正在进行的会话。

在本课中，你将：

- 使用智能体页面监控云智能体任务。
- 引导正在进行的会话，请求添加功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也应该添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，因此这项工作适合一起完成。你将引导智能体同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的任务状态：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 当前工作状态和采用的方案而异。

4. 同时查看右侧的拉取请求面板，以监控 PR 和已更改文件。

## 引导云智能体

既然已查看正在进行的任务，现在请 Copilot 在实现高对比度模式时同时添加浅色模式切换。

1. 选择添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时会看到类似下方的消息。
3. 在**Copilot 工作期间引导活动会话**对话框中添加以下提示：

   ```plaintext
   添加高对比度模式的同时，也添加浅色模式。用户应可以使用一个切换开关选择所需的显示模式。
   ```

   ![智能体页面中突出显示“Copilot 工作期间引导活动会话”对话框的云智能体任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！它会先完成收到消息时正在执行的步骤，然后在工作流程中加入新请求。

此过程同样需要几分钟，可以趁此机会回顾目前所学内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过此 Mission Control，可以跟踪所有活动和已完成的任务、审查正在执行的工作，以及重定向正在进行的任务以调整范围或提供更多指导。

你了解了以下概念：

- 使用 Mission Control 和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代完善 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代完善 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
