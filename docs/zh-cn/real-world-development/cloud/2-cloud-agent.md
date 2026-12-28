---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成后，它会生成一个草稿 PR，供开发者审查。这样既可以委派繁琐的工作、加快开发，也能让开发者专注于更重要的任务。

你将在本课中了解 Copilot 云智能体如何：

- 自定义代码生成环境。
- 确保操作安全。
- 根据范围明确的议题执行任务。
- 接收分配的议题。

## 场景

Tailspin Toys 有一些待解决的技术债务。最初承包网站开发的团队没有留下代码文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

设计团队也准备改善游戏发现体验。他们希望在每款游戏的详情页中显示同类别的其他游戏，方便用户继续浏览。当前不需要精致的实现，只需能用于 UX 验收测试。该功能目前是阻碍事项，但还有优先级更高的议题。

这些任务很容易被不断推迟，因此适合分配给 Copilot 云智能体。它可以异步处理，开发者则继续其他工作，之后再回来审查并确认结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发者一样在后台执行任务。可以通过多种方式分配工作，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。你可以在会话进行中或完成后查看。解决方案准备好供你审查时，Copilot 会在 PR 中提及你。

## 明确限定任务范围的重要性

GitHub Copilot 没有魔法，不能替代思考。即使看似简单的操作，深入分析后也会发现复杂性，因此要谨慎[限定云智能体任务的范围][cloud-agent-best-practices]。将它视作 AI 结对程序员：分阶段开展工作、学习、尝试并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

前面的练习介绍了自定义说明及其如何指导 Copilot。如果已完成自定义说明练习，你已经看到 `.github/copilot-instructions.md` 的作用；否则，现在可以快速查看。在将任务分配给云智能体前，先只读查看存储库中已有的说明文件，以便之后观察其影响。

在 GitHub 网页界面或 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter，它将说明限定到 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` 议题分配给云智能体时，请留意其拉取请求中的 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自说明文件，稍后审查 PR 时还会再次指出。

## 设置 Copilot 云智能体的开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，确保一切就绪。Copilot 执行类似软件工程师的任务时也一样。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。可以创建[专用设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在智能体开始工作前运行，以提供必要的开发工具和依赖项。项目已预先配置此工作流，以便顺利完成实验。它会为唯一的 Astro 应用安装 Node.js、项目依赖、端到端测试所需的浏览器，并迁移和填充 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为步骤实际需要的最低权限。Copilot 将获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不在设置步骤中克隆，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现已由 Astro 和 Drizzle/libSQL 构成）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，确保构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来与其他 GitHub 工作流类似，但有几点值得注意：

- 它包含名为 `copilot-setup-steps` 的单个作业。Copilot 开始处理 PR 前，会先在 GitHub Actions 中运行此作业。
- `workflow_dispatch` 触发器允许你从存储库的 **Actions** 选项卡手动运行工作流。这样可以在等待 Copilot 运行前先测试工作流是否成功。

## 添加代码文档

大家都知道文档的重要性，但许多项目中的文档已经过时或完全缺失。这类技术债务常常得不到处理，会降低工作效率，也增加维护代码库或引入新开发者的难度。Copilot 擅长创建文档，因此很适合处理此类议题。它会在后台生成所需文档，之后你可以审查其工作。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择**议题**选项卡。
3. 选择**新建议题**。
4. 选择**空白议题**。
5. 将**标题**设为 `Code lacks documentation`。
6. 将**说明**设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择**创建**以创建议题。
8. 在右侧选择**分配给 Copilot**，打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择**分配**。
10. 选择**拉取请求**选项卡。
11. 打开新生成的拉取请求 (PR)，标题类似 `[WIP]: Code lacks documentation`。如果列表中暂未出现 PR，稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办列表。它正在创建环境（运行前面提到的工作流）、分析项目并确定最佳方案。

13. 查看待办列表和即将执行的任务。
14. 滚动查看拉取请求时间线，应能看到 Copilot 已开始处理议题。
15. 选择**查看会话**。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码和理解当前状态、暂停思考并确定计划，以及创建代码。

这可能需要几分钟。Copilot 云智能体的主要优势之一是异步执行任务，让开发者可以专注于其他工作。接下来利用这一点，再分配一个任务给云智能体，同时继续编写应用功能。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作：你处理一组任务，它同时处理另一组。即使为设计团队添加相关游戏部分不需要很长时间，也可以把时间用于其他工作。现在将该任务分配给云智能体！

1. 返回 github.com 上的存储库。
2. 选择**议题**选项卡，然后选择**新建议题**。
3. 选择**空白议题**。
4. 将**标题**设为 `Show related games on the game details page`。
5. 将**说明**设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. 选择**创建**以创建议题。
7. 在右侧选择**分配给 Copilot**，然后选择**分配**。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

不久后，议题的第一条评论中会出现 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项任务！云智能体的工作方式类似软件工程师，因此无需持续监控，完成后再审查即可。现在开始创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给云智能体，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

你了解了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 根据范围明确的议题执行任务。
- 将议题分配给 Copilot。

云智能体正在后台工作，现在可以开始创建并使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以使用前面模块中介绍的自定义说明。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
