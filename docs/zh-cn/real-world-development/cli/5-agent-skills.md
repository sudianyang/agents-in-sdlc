---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能、自定义其报告格式，并使用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不只是写代码。我们已经手动验证了代码是否有效，也使用说明文件确保代码遵循标准。但测试、lint 和其他持续集成 (CI) 工作呢？

这类任务适合使用**智能体技能**！技能可以帮助 Copilot 了解如何正确执行这些操作。

在本课中，你将：

- 探索现有的 `quality-checks` 技能。
- 自定义其结果格式。
- 重新加载并运行该技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更容易阅读。

## 指令、脚本和资源

智能体技能会打包可复用的任务指令、可执行脚本和支持资源，智能体可按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含 Markdown 文件 `SKILL.md`。Markdown 文件包含定义技能名称和说明的 frontmatter、技能概述，以及何时调用技能的指导。文件夹还可以包含脚本及其他资源的子文件夹。

> [!NOTE]
> 技能不一定要包含其他文件或文件夹。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它使用项目现有的命令。

技能可以存放在项目的 `.github/skills` 文件夹中，作为团队共享和复用的存储库资源；也可以存放在用户技能文件夹 `~/.copilot/skills` 中。

## 探索技能

查看 Tailspin Toys 团队创建的 `quality-checks` 技能。该技能用于运行单元测试、lint 和类型检查。

1. 返回 Codespace，并在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读开头的 `name` 和 `description`。说明会帮助 Copilot 判断何时调用技能。
3. 阅读指令，留意其如何引导 Copilot 完成测试和 lint 流程。
4. 注意技能中尚无 **Results output formatting** 部分。

## 更改前运行技能

可以通过 Copilot CLI 直接调用技能，也可以使用自然语言。现在请 Copilot 运行技能中的三项检查。

1. 返回筛选对话并切换到 Interactive 模式。
2. 使用以下提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、lint 和类型检查。
   ```

3. 查看末尾的报告。

## 自定义报告

我们希望报告说明运行了什么、是否成功，以及工具实际报告了什么。更新技能以生成此类报告。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

更改完成后，查看实际效果！Copilot CLI 可以在不重新启动对话的情况下重新加载已编辑的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、lint 和类型检查。
   ```

3. 查看报告并与第一次结果进行比较。

## 总结和后续步骤

你已自定义并使用现有的智能体技能。本课中，你：

- 探索了用于单元测试、lint 和类型检查的 `quality-checks` 技能。
- 自定义了结果格式。
- 重新加载并运行了该技能。

此更改会与筛选功能一起纳入功能 PR。接下来，[使用 Playwright MCP 服务器][next-lesson]让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例供参考，不是额外任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表及其打包的导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
