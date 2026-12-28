---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、说明、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选实现、说明更新、技能更新、质量保证（QA）配置文件和测试都保存在同一分支上。现在一并审查这些内容并创建拉取请求。你已自行合并星级评分拉取请求 (PR)；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会把功能、说明更新、技能更新和 QA 智能体拆分成几个 PR。为简化研讨会流程，我们将完整的筛选和质量工作流保留在同一会话和分支中，并通过一个 PR 提交。

在本课中，你将：

- 了解 Agent Merge 及其如何自动管理合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在审查完成后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现和验证了功能。Tailspin Toys 现在希望自动执行剩余的 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 可在 GitHub Copilot app 中自动完成合并拉取请求所需的剩余工作。启用后，应用会话会读取拉取请求并处理阻碍项，包括修复失败的持续集成（CI）检查、回复审查意见和必要时进行变基，然后在 GitHub 允许后立即合并。它会在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

此前你一直亲自选择**合并拉取请求**。Agent Merge 可以接手这项工作，但编辑代码和执行合并仍须得到明确授权。授予合并权限前，请审查其允许执行的操作和工作内容。

## 使用 Agent Merge 管理 PR

所有代码都完成并审查后，让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会更改为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉菜单中的选项不会启动它。

Agent Merge 流程随即启动，它将：

- 创建包含标题和说明的拉取请求。
- 如果会话从议题启动，则在说明正文中引用相关议题。
- 对目标分支执行变基或处理潜在合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控 PR 中其他开发者或 Copilot 代码审查提供的反馈，并进行更新以解决这些意见。
- 可选择在一切成功后自动合并 PR。

接下来让 Agent Merge 在所有检查通过后合并 PR！

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确保 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

   ```plaintext
   在所有必需检查和审批通过后合并 PR。不要绕过存储库保护。
   ```

9. 跟进进度并解决报告的阻碍。确认 PR 状态为**已合并**后再继续；已启用合并权限或智能体仍在运行，都不代表合并已完成。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续前先解决这些阻碍。

## 总结和后续步骤

你已自动执行开发流程中的多个环节，包括生成、测试和验证代码，以及处理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动管理合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查完成后授权 Agent Merge，并确认 PR 已合并。

接下来，[使用现有画布并创建分类画布][next-lesson]，探索与智能体检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
