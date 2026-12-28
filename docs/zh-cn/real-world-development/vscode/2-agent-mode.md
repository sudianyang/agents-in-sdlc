---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是对应用进行简单更新，通常也需要修改多个文件并执行测试等操作。开发者的工作流程通常包括查找所有相关文件、进行更改、运行测试、调试、找出遗漏的文件、再次修改……事情往往很多。

这正是 Copilot 智能体模式的用武之地。

Copilot 智能体模式可以在 IDE 中更自主地工作。它的行为类似开发者：先探索项目结构，再执行必要的更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 虽然名称相似，但智能体模式和云智能体适用于两种不同的体验。智能体模式在 IDE 中执行任务，可快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调更改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 合并前如何审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增长，因此你希望允许用户按类别和发行商筛选。上一练习中已添加发行商辅助函数，现在将使用 Copilot 智能体模式完成数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行更改前，先体验 Tailspin Toys 网站，了解当前功能。

该网站是一个面向开发者主题的桌游众筹平台，允许用户列出游戏并查看游戏详情。它是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/` 中，交互功能则通过使用标准 DOM API 的局部 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动唯一的 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习结束后，当前应处于 `main` 分支。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下地址的提示：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否在浏览器窗口中打开 `http://localhost:4321`，请选中 **x** 关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中，从终端选择 localhost URL 会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的私有隧道，现在网站服务器正在 Codespace 中运行！

### 浏览网站

网站运行后，可以体验其功能。主要功能包括：

- **主页**：列出桌游及其标题、图片和说明。
- **游戏详情页**：选择游戏后，会打开详情页，显示标题、说明、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择**新建聊天**，以开始新的对话。模式和模型选择因练习而异；相关步骤会在需要时说明。

网站的初始实现已可正常运行，但我们希望添加新功能。先查看待办事项。使用项目模板时，系统会自动创建一组议题；请 GitHub Copilot 展示这些议题。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。Agent 智能体可自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未推荐特定模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此教程中列出了该模型，希望获得相对一致的体验。不过，由于 LLM 具有概率性，你看到的建议可能与本教程不同，这是正常现象。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问待办事项中的议题：

   ```plaintext
   请展示我的 GitHub 存储库中的待办事项，并根据对用户最有帮助的程度协助我确定优先级。
   ```

4. 选择**继续**，运行列出所有议题的命令。
5. 查看生成的议题列表。

请注意，Copilot 还会按照它认为对用户最有帮助的程度排列议题优先级。

## 查看说明文件

让智能体生成代码前，先查看用于为 Copilot 提供工作上下文的说明文件。本练习将使用 [用户界面 (UI) 说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - Astro、Tailwind CSS 和 Drizzle 等文件类型专用说明的链接。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置，因此可以复用内容、拆分大型说明集并提供示例。

## 实现筛选功能

完成筛选至少需要三项独立更新：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页以添加筛选 UI。

此外，合并前必须运行并通过测试。Copilot 智能体模式可以替你完成这些任务！

1. 可以继续当前 Copilot 对话，也可以选择**新建聊天**。
2. 选择**添加上下文**、**说明**和 **ui** 说明文件。

   ![选择 UI 说明文件示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选中 **Agent**。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   请根据待办事项中相关 GitHub 议题的要求，更新网站以支持按发行商和类别筛选。上一练习已添加 publishers 辅助函数，请在完成剩余数据层、UI 和测试工作的同时保留并酌情完善该实现。完成前确保所有测试通过。服务器已经运行，无需再次启动。
   ```

6. 观察 Copilot 如何先探索项目并查找所需文件，包括数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多项任务，例如探索项目、修改文件和运行测试。根据任务复杂度和代码库规模，这可能需要几分钟。在此过程中，编辑器中可能会出现**保留**和**撤销**按钮。Copilot 完成后，所有更改都会显示“保留”或“撤销”选项，因此无需在工作进行时操作。

7. Copilot 提示时，选择**继续**运行测试。

   ![Copilot Chat 窗格中请求确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，甚至看到一些测试失败，这没有问题！Copilot 会在代码生成和测试之间反复迭代，直到完成任务且不再发现错误。

   ![Copilot 智能体模式完整 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 务必审查 Copilot 或任何 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能！
11. 确认一切正常并完成代码审查后，在 Copilot Chat 窗口中选择**保留**。

## 总结和后续步骤

恭喜！本练习中，你了解了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。你学会了：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- Copilot 智能体模式如何探索项目、识别相关文件并协调更改。
- 合并前如何审查 Copilot 智能体模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 加分探索练习 - 实现分页

随着游戏列表增长，需要实现分页。运用本练习中学到的技能，请 Copilot 更新网站以添加分页。编写代码时可以考虑：

- 遵循现有最佳实践，包括使用现有说明文件。
- 决定分页的实现方式，例如是否允许用户选择每页大小，或将其固定。
- 编写提示时提供必要的指导，确保 Copilot 按照预期实现功能。
- 可能需要多次与 GitHub Copilot 迭代，提出更改并补充上下文。这是使用 Copilot 的正常流程！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
