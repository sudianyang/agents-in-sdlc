---
title: "第 2 课 - 添加星级评分：快速改进"
description: "在 GitHub Copilot app 中启动第一个智能体会话，对游戏卡片进行一项小改动，并通过第一个拉取请求合并更改。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

浏览过工作区并尝试快速聊天后，现在可以启动**智能体会话**，对项目做出第一个更改。先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。请智能体展示评分、审查更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 启动智能体会话并了解会话结构。
- 请智能体对项目做出小而明确的更改。
- 在工作区差异视图中审查更改。
- 在本地运行应用并在浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详情页已经显示评分，但主页上的游戏卡片仅显示标题、类别、发行商和说明。作为热身练习，请智能体在每张卡片上显示已有评分。这项小而独立的更改非常适合第一次会话。

## 会话的组成

**会话**是与智能体进行的对话，在独立工作区中运行。每个会话都有一个**专用的 git 工作树和分支**，因此可以同时运行多个会话，例如一个添加功能，另一个修复 bug，而不会造成更改冲突。会话按存储库归类显示在侧边栏中，选择任一会话即可切换。

会话中包含三类内容：与智能体的**对话**、智能体探索和编辑文件时的**工具活动**，以及带有差异的**已更改文件**列表。

## 启动会话并请求更改

启动新会话以探索项目并实现功能。[应用设置][prior-lesson]期间，你已从 GitHub 存储库添加项目。现在为该存储库创建新会话并请求更改。

1. 返回（或打开）GitHub Copilot app。
2. 选择侧边栏顶部的 **+** 启动会话。
3. 选择存储库 `tailspin-toys`。
4. 在提示框下方选择**新工作树**和 **Interactive** 模式。使用以下提示请求更改：

   ```plaintext
   在列表页的游戏卡片上显示每款游戏的 starRating（满分 5 分）。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试并运行相关检查。
   ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建新的工作树，即项目的隔离副本，然后探索项目并找到所需文件，再生成代码。你已使用 Copilot app 添加了新功能！

## 审查差异

所有 AI 生成的更改都应在合并前审查，即使更改很小也不例外。现在直接在 Copilot app 中查看更改。

1. 在应用右上角选择**切换审查面板**。在打开的面板中选择 **Changes**，查看已更改文件及其差异。

   ![GitHub Copilot app 顶部工具栏，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 应会看到核心显示文件 `GameCard.astro` 中新增的代码。代码应与以下内容类似：有评分时显示评分，`starRating` 为 `null` 时显示 `No rating yet`：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此实际代码可能与示例不同，但应大致相似。

## 检查更改

打开浏览器前，先审查智能体的自动检查结果。确认测试覆盖数值类型的 `starRating` 和 `null` 回退状态。缺少先决条件或跳过检查都不算通过；批准任何安装请求前先审查。

不能只阅读代码就认定它有效。请 Copilot 打开网站，以便检查更新后的 UI。可以让它启动网站并在浏览器画布中打开。

> [!TIP]
> 画布是 Copilot app 内的交互式小组件。稍后会探索自定义画布并创建自己的画布；现在先使用内置浏览器画布。

1. 使用以下提示，请 Copilot 启动应用并在浏览器画布中打开页面：

   ```plaintext
   启动应用并在浏览器画布中打开。
   ```

2. 稍等片刻，应用会启动，Copilot app 内会打开浏览器窗口。
3. 确认已评分的游戏卡片显示满分为五分的评分值。
4. 完成后，使用以下提示请 Copilot 停止为此会话启动的开发服务器，并关闭浏览器画布：

   ```plaintext
   停止开发服务器并关闭浏览器画布。
   ```

## 创建并合并第一个拉取请求

你已创建该功能。现在创建拉取请求 (PR)，将新代码合并到现有代码库中。

1. 选择右上角的 **Create PR**。
2. 如果出现提示，请选择 **Sign in with your browser**，并按照说明完成身份验证。
3. 如果 Copilot 说明存储库策略要求创建 PR 前必须关联议题，请确认它应遵循此流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开并查看拉取请求。
6. 准备好后，选择 **Ready to merge**。
7. 在新对话框中选择**合并拉取请求**以完成合并。

## 总结和后续步骤

恭喜！你使用 GitHub Copilot app 提交了第一个更改！具体来说，你：

- 启动了智能体会话并了解了会话结构。
- 指示智能体对游戏卡片做出小而明确的更改。
- 在工作区差异视图中审查了更改。
- 在本地运行应用，并在浏览器中确认了星级评分。
- 打开了 PR 1、审查检查结果并明确执行合并。

接下来，[从筛选议题开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大型的功能。

## 资源

- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#安装并配置-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
