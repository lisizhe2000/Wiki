# 操作日志

> 记录知识库的所有变更历史

---

## 2026-04-08 — 初始化

- **操作**：创建知识库
- **主题**：数据库技术笔记
- **状态**：完成

## 2026-04-08 ingest | PolarDB for PostgreSQL 文档（第一批）

- **操作**：消化素材（3 篇，从 GitHub 仓库 README 和旧文档获取）
- **来源**：GitHub ApsaraDB/PolarDB-for-PostgreSQL
- **新增页面**：
  - 素材摘要 3 篇、实体页 6 个、主题页 1 个

## 2026-04-08 ingest | PolarDB 官方文档站完整内容（第二批）

- **操作**：从 docs.polardbpg.com 源码仓库（polardb/polardb-pg-docs）批量下载 32 个中文文档文件
- **来源**：https://github.com/polardb/polardb-pg-docs（即 docs.polardbpg.com 的源文件）
- **说明**：docs.polardbpg.com 直连受 TLS 限制无法访问，改从 GitHub 源码仓库获取同一内容
- **新增页面**：
  - 素材摘要：`wiki/sources/2026-04-08-PolarDB-架构详解.md`
  - 素材摘要：`wiki/sources/2026-04-08-PolarDB-HTAP详解.md`
  - 素材摘要：`wiki/sources/2026-04-08-PolarDB-DDL同步.md`
  - 素材摘要：`wiki/sources/2026-04-08-PolarDB-自研功能总览.md`
  - 实体页：`wiki/entities/DataMax.md`
  - 实体页：`wiki/entities/Online-Promote.md`
  - 实体页：`wiki/entities/TDE.md`
  - 实体页：`wiki/entities/Shared-Server.md`
- **更新页面**：
  - `wiki/entities/PolarDB.md`（追加自研功能、新增素材引用）
  - `wiki/topics/云原生数据库架构.md`（追加 DDL/Recovery 挑战、新增素材汇总）
- **原始素材**：`raw/articles/docs.polardbpg.com/` 下 32 个 markdown 文件
- **状态**：完成

## 2026-04-11 — 初始化 AI 主题

- **操作**：新增 AI 工具主题
- **状态**：完成

## 2026-04-11 ingest | claude.md怎么写才能让Claude Code更高效？

- **原始素材**：`raw/zhihu/2026-04-11-claude-md-claude-code-更高效.md`
- **新增页面**：`wiki/sources/2026-04-11-claude-md-claude-code-更高效.md`
- **新增页面**：`wiki/entities/CLAUDE.md（指令文件）.md`
- **新增页面**：`wiki/entities/Claude Code.md`
- **新增页面**：`wiki/entities/Hooks.md`
- **新增页面**：`wiki/entities/上下文管理.md`
- **新增页面**：`wiki/entities/分层加载.md`
- **新增页面**：`wiki/topics/Claude Code 配置与上下文工程.md`
- **状态**：完成
- **备注**：知乎正文通过公开 API 元数据和 Telegraph 镜像补全
