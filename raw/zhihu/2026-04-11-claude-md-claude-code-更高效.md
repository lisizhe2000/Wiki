---
title: claude.md怎么写才能让Claude Code更高效？
source_type: zhihu
source_url: https://www.zhihu.com/question/1979609139266213083/answer/2024582938575079334
fallback_url: https://telegra.ph/claudemd%E6%80%8E%E4%B9%88%E5%86%99%E6%89%8D%E8%83%BD%E8%AE%A9Claude-Code%E6%9B%B4%E9%AB%98%E6%95%88-04-06
author: 安小强
published: 2026-04-06 12:23:07 UTC
captured_at: 2026-04-11
capture_notes:
  - 直接访问知乎 Web 页面返回反爬校验页
  - https://api.zhihu.com/answers/2024582938575079334 返回元数据和截断正文
  - Telegraph 镜像用于补全文本内容
---

# claude.md怎么写才能让Claude Code更高效？

> 原始知乎链接：https://www.zhihu.com/question/1979609139266213083/answer/2024582938575079334
> 补全镜像：https://telegra.ph/claudemd%E6%80%8E%E4%B9%88%E5%86%99%E6%89%8D%E8%83%BD%E8%AE%A9Claude-Code%E6%9B%B4%E9%AB%98%E6%95%88-04-06
> 作者：安小强
> 发布时间：2026-04-06 12:23:07 UTC

说个反直觉的结论：`CLAUDE.md` 写得越短，Claude 表现越好。

Claude Code 的创始人 Boris Cherny 在 X 上分享了自己的用法，核心思路非常朴素：不要先设计复杂模板，而是把 Claude 实际犯过的错持续回写到 `CLAUDE.md` 里，让它随着协作不断迭代。

有开发者反馈，把 `CLAUDE.md` 从 200 行砍到 45 行之后，Claude 的指令遵循率反而提高了。问题不在于规则不够多，而在于多数人把代码规范、git 流程、测试命令等所有内容都堆进同一个文件里，结果真正重要的指令被淹没了。

原因是 `CLAUDE.md` 本质上不是普通配置文件，而是 Claude 每次对话都会读取的上下文。它和你发给 Claude 的消息属于同一种输入，每一行都会消耗 token。内容太多时，高价值信息的权重就会下降。

作者据此总结出三种更有效的写法。

## 第一种：写坑，不写规则

Anthropic 官方的 `claude-code-action` 仓库里有一段 `Things That Will Bite You`，它不告诉 Claude 什么叫最佳实践，而是直接列出最容易出错的具体陷阱。

例如：

- Token lifecycle matters：GitHub App token 在 `action.yml` 的 `always()` 步骤里撤销；如果把撤销逻辑移到 `run.ts`，进程崩溃时就可能不执行。
- `action.yml` 的 outputs 引用 step ID；如果修改 step ID，必须同步更新 outputs。

这类信息能直接阻断具体的错误路径，比抽象的“请遵循最佳实践”更有执行价值。

## 第二种：管上下文，不管代码风格

GitHub 上一个高星项目 `claude-md` 提出一句很关键的话：这个文件负责处理 hooks 无法强制执行的部分，也就是你如何思考、如何规划、如何管理上下文。

其中的分工非常清晰：

- 机械性的验证交给 `Hooks`，例如格式化、lint、类型检查、提交流程中的强制测试。
- `CLAUDE.md` 负责 Claude 的思维方式、工作流程和上下文管理策略。

它给出的上下文管理经验非常实战：

- 处理 300 行以上的大文件前，先清理死代码，避免无意义内容占用上下文。
- 涉及 5 个以上文件的任务，用 sub-agent 并行处理，避免顺序处理时上下文在后半程衰减。
- 对话超过 10 轮后，如果要继续编辑文件，先重新读取一遍文件内容，避免自动压缩后引用过期上下文。

作者认为，这些规则解决的是 Claude 作为 Agent 工作时的上下文容量问题，而这正是很多人忽略的关键约束。

## 第三种：分层加载，按需注入

`CLAUDE.md` 不必只有一个文件。Claude Code 支持四层加载，再配合 `.claude/rules/` 目录和 `@import` 语法，可以把不同层级、不同范围的规则拆开维护。

四层加载的优先级从低到高：

1. 系统级 Managed Policy
2. 项目级 `./CLAUDE.md`
3. 用户级 `~/.claude/CLAUDE.md`
4. 本地级 `./CLAUDE.local.md`

这些配置是叠加关系，不是互相覆盖。越靠后加载的内容越接近当前对话，上下文位置也更靠近，因此通常遵循率更高。

`@import` 可以直接引入项目已有的 README 或其他文档，支持相对路径和绝对路径，最多递归 5 层。这样可以避免把现有文档复制进 `CLAUDE.md`，让主文件保持精简。

## 额外的实战经验

1. `CLAUDE.md` 的遵循率更接近 80%，不是 100%。不可妥协的规则应该交给 `Hooks` 强制执行。
2. 使用 `MUST`、`MUST NOT` 这类强制措辞，比“建议”“推荐”更容易被模型稳定遵循。
3. 纯否定约束容易带来反效果，更好的写法是给出替代方案。
4. 长任务适合使用 Document-and-Clear 模式：把进度写入 markdown 文件，再通过 `/clear` 清理上下文，重启后从文档继续。
5. `/memory` 命令可以帮助检查当前到底加载了哪些 `CLAUDE.md` 和 rules 文件，适合排查配置未生效的问题。

## 提取备注

- 本文件用于在知识库中保留该知乎回答的可检索正文。
- 由于原站访问受限，正文内容基于知乎公开 API 的题目、作者、时间等元数据，以及 Telegraph 镜像中的完整文本整理。
