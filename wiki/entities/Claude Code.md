---
tags: [实体, 工具, Agent]
created: 2026-04-11
updated: 2026-04-11
sources:
  - 2026-04-11-claude-md-claude-code-更高效
---

# Claude Code

> 一个以代码协作为中心的 Agent 工具，其表现高度依赖上下文质量、配置层次和自动化约束的搭配。

## 简介

这篇素材从实际使用经验出发，把 Claude Code 看成一个会受到上下文容量、配置顺序和工作流设计影响的工程系统，而不是简单的聊天界面。

## 关键信息

- **类型**：工具
- **领域**：Agent 编程、开发协作
- **相关概念**：[[CLAUDE.md（指令文件）]]、[[Hooks]]、[[上下文管理]]、[[分层加载]]

## 详细内容

- Claude Code 会读取多层 `CLAUDE.md` 配置，不同层级离当前对话越近，通常遵循率越高。
- 它适合把格式化、lint、测试等可验证行为交给 `Hooks`，把思路、计划和上下文策略交给 `CLAUDE.md`。
- 在长任务和多文件任务中，Claude Code 的效果会受到上下文衰减影响，因此需要显式的上下文管理动作，例如重读文件、清理死代码、使用 sub-agent 并行。
- `/memory` 和 Document-and-Clear 这类机制可以帮助排查配置加载情况并延长复杂任务的可持续性。

## 不同素材中的观点

- [[2026-04-11-claude-md-claude-code-更高效|claude.md怎么写才能让Claude Code更高效？]] 将 Claude Code 的效率问题归因于“高信号上下文 + 强制自动化 + 分层配置”的组合，而不是单次提示词技巧。

## 相关页面

- [[2026-04-11-claude-md-claude-code-更高效|claude.md怎么写才能让Claude Code更高效？]]
- [[Claude Code 配置与上下文工程]]
- [[CLAUDE.md（指令文件）]]
- [[Hooks]]
- [[上下文管理]]
- [[分层加载]]
