---
title: "练习 5：迭代完善 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你使用 GitHub Copilot 完成了多项改善用户体验和添加功能的任务：为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。现在查看代码更改，并在必要时向 Copilot 提供反馈以改进结果。

### 场景

正如前面多次强调的，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终要审查生成的代码，并遵循正常的 DevOps 流程。现在审查 Copilot 为代码文档、相关游戏功能和无障碍功能提供的建议，再决定是否向团队其他成员开放审查。

## 安全和 GitHub Copilot 云智能体

Copilot 云智能体会异步且无人监督地执行任务，因此设有一些安全限制：

- Copilot 仅有存储库的读取权限，并且只能写入用于其工作的分支。
- 云智能体在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 运行任何 GitHub Actions 工作流前，都必须由人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的代码文档

先查看 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)，其中包含为代码添加的文档。使用 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**正常情况**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 GitHub.com 上的存储库。
2. 选择**拉取请求**以打开 PR 列表。
3. 打开标题类似**添加缺失的文档**或内容更具体的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会包含 **[WIP]**。请等待 Copilot 完成工作，这可能需要几分钟。可以休息一下或回顾所学内容。

4. PR 准备就绪后，选择**已更改的文件**选项卡并审查更改。

   ![已更改的文件选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看已更新的代码，包括新添加的 TSDoc 文档注释等。具体更改会有所不同。

   浏览更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自你在练习 2 开始时查看的自定义说明文件。

6. 审查更新并确认无误后，返回**对话**选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入 PR 的检查队列。正常情况下，唯一 Astro 应用的项目检查会通过。完成检查可能需要几分钟。

## 请 GitHub Copilot 修改代码

与 Copilot 协作并不是单向的。你可以像提及其他团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会读取评论并启动新会话来处理请求。由于结果具有概率性，我们无法提供固定的提示文本。可以请 Copilot：

- 在每个代码文件顶部添加简短说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加一条要求修改生成文档的评论，并像提及其他用户一样提及 **@copilot**。可以使用上述建议，或提出其他文档改进要求。
2. 选择**查看会话**，观察 Copilot 如何启动新会话进行更新。也可以选择**返回拉取请求**。

   ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

3. Copilot 完成更改后，PR 中会出现新的提交。
4. 选择**已更改的文件**选项卡，审查更改。

可以继续迭代，直到满意为止。满意后，将 PR 从草稿转为准备审查状态，并合并到 main 分支。

![将 PR 转为准备审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为解决“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择**拉取请求**选项卡。
3. 选择标题类似**在游戏详情页显示相关游戏**或内容更具体的 PR。
4. 选择**已更改的文件**选项卡，审查生成的代码。
5. 确认无误后，返回**对话**选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应会进入 PR 的检查队列。正常情况下，唯一 Astro 应用的项目检查会通过。完成检查可能需要几分钟。
9. **可选：**可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已实现相关游戏功能！与之前一样，可以通过新评论请求云智能体进一步修改，例如调整显示的相关游戏数量，或补充注释头和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义说明）。在**对话**选项卡中添加评论即可提出请求，Copilot 会据此启动新会话。

## 审查无障碍功能

最后审查使用无障碍自定义智能体实现的功能。此 PR 应包括练习 3 中分配的高对比度模式，以及练习 4 中通过 Mission Control 请求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择**拉取请求**选项卡。
3. 选择标题类似**为网站添加高对比度模式**或内容更具体的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会包含 **[WIP]**。请等待 Copilot 完成，这可能需要几分钟。

4. 选择**已更改的文件**选项卡，审查生成的代码。
5. 检查实现，重点关注：
   - 用于切换模式的 UI 组件。
   - 用于保留用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 确认无误后，返回**对话**选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入 PR 的检查队列。正常情况下，唯一 Astro 应用的项目检查会通过。完成检查可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开终端并运行以下命令，将 `<branch-name>` 替换为 Copilot 创建的分支名称：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认其有效且设置会在页面重新加载后保留。

请注意，无障碍自定义智能体帮助 Copilot 按照无障碍最佳实践实现了这些功能。如果发现无障碍问题或改进机会，可以像处理前面的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 - 继续委派任务

云智能体最适合处理真实待办事项，让你可以先去做其他工作。可以在存储库中创建更多议题并分配给 Copilot，培养这种工作习惯。例如：

- 在游戏详情页中添加支持者意向表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体实验。通过这些课程，你：

- **检查了存储库附带的自定义说明文件**，以便观察其对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、规划任务并异步执行。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为 Mission Control**，监控并引导正在进行的无障碍会话。
- **审查并迭代完善云智能体的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

你已完成云智能体实验。如果想继续学习，其他实验可以补充本次内容：

- 🖥️ **[VS Code 实验](../../vscode/)** — 在 IDE 中使用 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 实验](../../cli/)** — 从终端交付两个经审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接功能。

还可以在自己的存储库中尝试：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
