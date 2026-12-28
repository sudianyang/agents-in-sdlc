---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，结合议题要求、quality-checks 技能和 Playwright MCP。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中查看筛选体验。现在，将这些能力整合到具有明确 QA 流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选议题审查其发现。

## 场景

在打开拉取请求（PR）前，Tailspin Toys 希望统一检查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专用角色。配置文件介绍智能体的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

不同自定义项的用途各不相同：存储库说明描述团队标准，`quality-checks` 技能封装可重复检查，Playwright MCP 提供浏览器工具。QA 配置文件则告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另开对话。

## 创建 QA 配置文件

打开功能 PR 前，请 Copilot 创建可复用的 QA 配置文件。配置文件将定义 QA 要执行的检查及其必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   在 .github/agents/qa.agent.md 中创建名为 QA 的自定义智能体。它应根据议题和已商定的需求检查功能，遵循存储库说明，运行 quality-checks 技能，使用 Playwright MCP 验证行为，并在测试覆盖不足时添加测试。

   对每项需求，它都应提供通过、失败或受阻状态及支持证据。更改实现代码前必须先征求同意，也不得提交更改或打开拉取请求。

   现在只创建配置文件，供我审查。
   ```

## 检查配置文件

使用新智能体前，先检查其配置文件，确认 Copilot 正确记录了预期的 QA 流程和边界。这样可以避免只想验证功能时，智能体却进行不完整或范围过大的更改。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。必须包含 `description`；`name` 是可选项，但能让智能体显示名称更清晰。
3. 阅读配置说明，确认 QA 会从需求出发、遵循存储库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据，修改实现代码前会征求同意，也不会提交更改或打开拉取请求。
5. 如果配置文件遗漏任何职责或边界，请默认智能体修改后再继续。

## 根据议题运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置文件后，恢复同一筛选对话并选择 QA，以便它能使用已有的议题和规划决定。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 你刚创建的智能体可能尚未出现在可用列表中，但仍可通过上述命令启用。

2. 使用以下提示请 QA 智能体审查功能：

   ```plaintext
   根据议题和计划中的决定审查筛选功能。它是否已准备好提交 PR？
   ```

3. QA 智能体会开始工作！
4. 完成后阅读它提供的报告。

## 总结和后续步骤

你为工作流添加了可复用的专门角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择了 QA 智能体，并根据筛选议题审查了它的发现。

现在，你已准备好实现、技能更新、QA 配置文件、测试和验证报告。接下来，[将这些内容汇总到功能 PR 中并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
