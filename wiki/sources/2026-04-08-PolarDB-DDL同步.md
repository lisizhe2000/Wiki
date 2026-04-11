---
tags: [PolarDB, DDL, 同步, 锁, 高可用]
created: 2026-04-08
updated: 2026-04-08
sources: [raw/articles/docs.polardbpg.com/theory-ddl-synchronization.md]
---

# PolarDB DDL 同步机制

> 共享存储一写多读架构下 DDL 操作的同步机制，通过 DDL 锁实现跨节点文件操作的安全协调。

## 基本信息

| 属性 | 内容 |
|------|------|
| 来源 | docs.polardbpg.com — DDL 同步 |
| 类型 | 技术文档（DDL 同步） |
| 消化日期 | 2026-04-08 |

## 核心观点

1. **问题本质**：共享存储下数据文件只有一份，多版本机制仅限于文件内元组而非文件本身。DDL（如 DROP TABLE）会对文件进行创建/删除，这些操作对全集群立即可见，可能导致 RO 读取时文件消失。

2. **DDL 锁同步机制**：利用 AccessExclusiveLock（最高级表锁），RW 获取锁后通过 WAL 日志同步到所有 RO。只有当所有 RO 都回放超过 Lock LSN 位点时，才认为全局获取了锁，此时 RW 才可进行文件操作。

3. **执行顺序保证**：各 RW/RO 查询结束 < RW 获取全局 DDL 锁 < RW 写数据 < RW 释放全局 DDL 锁 < RW/RO 新增查询操作。遵循 2PL 协议。

4. **异步 DDL 锁回放优化**：将锁获取 offload 到异步进程，避免阻塞主回放进程。RW 大量 DDL 时 RO 不会出现回放延迟叠加效应。AWS Aurora 不具备此特性。

## 关键概念

- [[DDL同步]]：[待创建] 共享存储下 DDL 操作的安全协调机制

## 相关页面

- [[PolarDB]]
- [[Shared-Storage]]
- [[LogIndex]]
