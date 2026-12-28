---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解一些背景信息，就应确保它能够获取这些内容。[说明文件][instruction-files]是向 Copilot 提供代码生成指导的主要方式。

在本练习中，你将：

- 了解项目专用上下文、编码准则和文档标准如何通过存储库自定义说明及按路径限定的说明文件提供给 Copilot。
- 在当前说明的指导下，生成用于筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何遵循新标准。
- 将说明更新和筛选功能切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不会完全遵循你指定的标准。Copilot 具有概率性而非确定性。本练习旨在观察更新说明后行为的*变化趋势*，而不是要求生成的代码与某种示例逐字一致。

## 说明文件

### 场景

Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应有一段注释，说明文件用途。

通过说明文件，可以确保 Copilot 获得正确的信息，并遵循这些实践。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定首选编码约定、库，以及希望添加的注释类型。可以为整个存储库创建说明，也可以针对特定类型的文件或任务创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次存储库请求都会发送给 Copilot 的单个说明文件。应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型提供指导的说明文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准的说明文件，包括 AGENTS.md 和 CLAUDE.md。[自定义说明支持][custom-instructions-support]参考中列出了更多信息。

### 管理说明文件的最佳实践

全面讨论如何创建说明文件超出了本研讨会的范围。不过，示例项目展示了一种常见方法：

- 将 `copilot-instructions.md` 重点放在项目级指导上，例如项目介绍、结构和全局编码标准。
- 使用 `*.instructions.md` 文件说明特定文件类型（单元测试、Astro 组件、数据层）或任务的要求。
- 使用自然语言，让指导清晰易懂，并提供代码应有和不应有的示例。

说明文件没有唯一正确的编写方式，正如 AI 也没有唯一正确的使用方式。通过尝试，你会逐渐找到适合项目的方案。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的说明文件。查看本项目的说明时，你可能会发现其中包含多种任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式各异（例如 VS Code 中的**配置 Chat → 生成智能体说明**，或 Copilot CLI 中的 `/init`），本研讨会会在相关课程中说明具体操作。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义说明文件

花些时间阅读存储库附带的说明文件：一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。特别注意 **Code standards** 下的 **GitHub Actions Workflows** 指导。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。这里包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它指定了相对于存储库根目录的 glob；例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会适用这些说明。
5. 查看专用于本项目单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。查看其中链接到其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的内容。这种方式可将大型说明拆分成可复用的小文件，并提供示例供 Copilot 遵循。（其中的路径相对于说明文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中包含文档。接下来会添加 TSDoc 文档注释和文件注释头的规则。

## 为更改创建分支

遵循最佳实践，为更改创建分支。

1. 返回上一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择**新建聊天**，以开始新的对话。模式和模型的选择因练习而异；相关步骤会在需要时说明。

为了观察自定义说明的效果，先在当前说明文件生效时发送提示。稍后更新说明后，再次发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器选项卡，确保 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，以便 Copilot 修改文件。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加数据访问辅助函数，返回所有发行商的名称和 ID。应用文件更改。
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和测试。
6. 注意，建议的辅助函数是带类型的函数：它将 `db` 客户端作为第一个参数，并返回带类型的发行商数组。这是 `.github/instructions/drizzle.instructions.md` 中数据层约定的要求，该文件适用于 `src/lib/*.ts`。
7. 注意，建议代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，即使未明确要求，也可能添加文档注释。如果出现这种情况也没有问题；本练习仍要观察说明更新后行为是否更加一致。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将存储库编码标准写入其中，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码标准，但尚无代码文档规则，这正是生成的辅助函数缺少注释的原因。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件（`.github/copilot-instructions.md`）中添加全局指导，也可以使用 `*.instructions.md` 文件说明特定语言、文件类型或任务。存储库级文件适合放置项目范围的标准，例如刚添加的文档注释规则。

## 再次运行提示并观察变化

1. 返回 Copilot Chat，选择**新建聊天**以清除对话内容。
2. 再次选择 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加数据访问辅助函数，返回所有发行商的名称和 ID。应用文件更改。
   ```

4. 注意，建议文件现在会以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意，建议函数现在包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚才引导 Copilot 遵循新的项目标准，并将标准应用到后续练习将继续使用的实际代码中。

## 提交说明并推送分支

说明文件与存储库中的其他文件一样，都由源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新以及 Copilot 为辅助函数基础代码修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求，并将其关联到待办事项中的文档标准议题。Copilot 已连接 GitHub 工具，因此可以请它查找议题、创建用于关闭议题的 PR，然后合并。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已将 GitHub 工具连接到工作区，因此无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示操作即可。稍后的练习会介绍这种连接的工作方式（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认智能体选择器中选中了 **Agent**。
3. 请 Copilot 查找与更新说明文件相关的议题，并从当前分支创建 PR，说明其中包含说明更新和新的发行商辅助函数基础代码：

   ```plaintext
   查找与更新说明文件相关的议题。从当前分支创建新的 PR，说明该 PR 会关闭此议题，并说明我们还为后续筛选工作添加了发行商辅助函数基础代码。
   ```

4. Copilot 会开始查找议题并创建 PR。
5. Copilot 提示你**允许**它代表你执行 GitHub 操作时，请先审查命令，再酌情选择**允许**。
6. 创建 PR 后，请 Copilot 合并 PR 并将当前分支切换回 main：

   ```plaintext
   将 PR 合并到 main。然后在本地切回 main，并拉取最新代码以保持同步。
   ```

7. Copilot 提示你**允许**它执行 GitHub 操作和 shell 命令时，请先审查命令，再酌情选择**允许**。

你已在 GitHub Copilot 的帮助下创建并合并拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何获取本项目的上下文说明，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示，并观察 Copilot 在现有说明下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何遵循新标准。
- 将说明更新和辅助函数基础代码提交到 `main`，供下一练习使用。

接下来，[使用智能体模式][next-lesson]，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件集合及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
