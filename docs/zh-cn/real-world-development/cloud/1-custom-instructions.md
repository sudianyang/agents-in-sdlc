---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解一些背景信息，就应确保它能够获取这些内容。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做什么，也了解应该如何完成。

在本练习中，你将：

- 了解项目专用上下文、编码准则和文档标准如何通过存储库自定义说明及按路径限定的说明文件提供给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 实验不同，本练习不会比较更新说明前后的提示，因为 Copilot 云智能体会异步处理 GitHub 议题，难以实时并排展示影响。后续审查云智能体生成的拉取请求时，可以观察说明文件的作用。

## 说明文件

### 场景

Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应有一段注释，说明文件用途。

通过说明文件，可以确保 Copilot 获得正确的信息，并遵循这些实践。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定首选编码约定、库以及希望添加的注释类型。可以为整个存储库创建说明，也可以针对特定文件类型或任务创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次存储库请求都会发送给 Copilot 的单个说明文件。应包含适用于大多数请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型提供指导的说明文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准的说明文件，包括 AGENTS.md 和 CLAUDE.md。[自定义说明支持][custom-instructions-support]参考中列出了更多信息。

### 管理说明文件的最佳实践

全面讨论如何创建说明文件超出了本研讨会的范围。不过，示例项目展示了一种常见方法：

- 将 `copilot-instructions.md` 重点放在项目级指导上，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 文件说明特定文件类型（单元测试、Astro 组件、数据层）或任务的要求。
- 使用自然语言，让指导清晰易懂，并提供代码应有和不应有的示例。

说明文件没有唯一正确的编写方式，正如 AI 也没有唯一正确的使用方式。通过尝试，你会逐渐找到适合项目的方案。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的说明文件。查看本项目的说明时，你可能会发现其中包含多种任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式各异（例如 VS Code 中的**配置 Chat → 生成智能体说明**，或 Copilot CLI 中的 `/init`），相关课程会说明具体操作。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义说明文件

花些时间阅读存储库附带的说明文件：一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。可在 GitHub 网页界面或已启动的 Codespace 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。特别注意 **Code standards** 下的 **GitHub Actions Workflows** 指导。这些内容适用于 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。这里包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它指定了相对于存储库根目录的 glob，例如匹配 `**/*.test.ts` 的 TypeScript 测试文件。
5. 查看专用于本项目单元测试的说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。查看其中链接到其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的内容。这种方式可将大型说明拆分成可复用的小文件，并提供示例供 Copilot 遵循。（其中的路径相对于说明文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中包含文档。接下来会添加 TSDoc 文档注释和文件注释头的规则。

## 添加新的存储库标准

本练习中唯一需要编辑的内容，是添加一条项目级规则，要求代码中包含 TSDoc 文档注释和文件级注释头。后续实验中，云智能体处理你分配的议题时会使用此规则。

编辑前，先创建工作分支（云智能体会读取议题目标分支中的说明，但仍应清楚地提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于提供项目级信息。现在将存储库编码标准写入其中，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中尚无代码文档规则，这正是生成的辅助函数缺少注释的原因。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 可以在存储库级文件（`.github/copilot-instructions.md`）中添加全局指导，也可以使用 `*.instructions.md` 文件说明特定语言、文件类型或任务。存储库级文件适合放置项目范围的标准，例如刚添加的文档注释规则。

## 提交、推送并合并说明更新

云智能体会从议题目标分支读取说明。在下一练习中将议题分配给 Copilot 时，它会从 `main` 分支创建分支，因此必须先将说明更改合并到 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云智能体在下一练习处理议题时就会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。创建分支是为了让研讨会流程更接近真实项目的工作方式。

## 总结和后续步骤

你了解了 Copilot 如何获取本项目的上下文说明，并在 `.github/copilot-instructions.md` 中添加新的存储库级标准。在本实验剩余部分审查云智能体生成的拉取请求时，可以观察该标准的实际效果。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
