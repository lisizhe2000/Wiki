---
tags: [实体, 机制, 自动化]
created: 2026-04-11
updated: 2026-04-11
sources:
  - 2026-04-11-claude-md-claude-code-更高效
---

# Hooks

> 在 Claude Code 工作流中负责强制执行机械性规则和质量门禁的自动化机制。

## 简介

素材将 `Hooks` 定义为对抗“指令遵循率不是 100%”这个现实约束的关键组件。凡是不可妥协的规则，都不应只依赖 `CLAUDE.md` 的文字说明。

## 关键信息

- **类型**：机制
- **领域**：工程自动化、质量保障
- **相关概念**：[[Claude Code]]、[[CLAUDE.md（指令文件）]]、[[上下文管理]]

## 详细内容

- `Hooks` 适合处理格式化、lint、类型检查、提交流程测试等可以自动验证和阻断的规则。
- 它们与 `CLAUDE.md` 的分工是“硬约束”和“软约束”的分层：前者强制执行，后者影响思考和计划。
- 这种分工能减少 `CLAUDE.md` 的长度，同时降低关键信息被上下文噪音淹没的概率。

## 不同素材中的观点

- 在 [[2026-04-11-claude-md-claude-code-更高效|claude.md怎么写才能让Claude Code更高效？]] 中，`Hooks` 被定位为承接不可妥协规则的执行层，用来弥补 `CLAUDE.md` 只有大约 80% 遵循率的问题。

## 相关页面

- [[2026-04-11-claude-md-claude-code-更高效|claude.md怎么写才能让Claude Code更高效？]]
- [[Claude Code 配置与上下文工程]]
- [[CLAUDE.md（指令文件）]]
- [[Claude Code]]
- [[上下文管理]]
