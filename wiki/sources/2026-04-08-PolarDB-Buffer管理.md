---
tags: [PolarDB, Buffer管理, 刷脏控制, 一致性位点, FlushList]
created: 2026-04-08
updated: 2026-04-08
sources: [raw/articles/2026-04-08-PolarDB-Buffer管理.md]
---

# PolarDB 缓冲区管理

> PolarDB 共享存储架构下的 Buffer 管理机制，解决"未来页"和"过去页"问题，维护一致性位点。

## 基本信息

| 属性 | 内容 |
|------|------|
| 来源 | PolarDB GitHub 仓库文档 |
| 类型 | 技术文档（核心机制） |
| 消化日期 | 2026-04-08 |

## 核心观点

1. **两类异常数据页**：共享存储架构下 RO 可能读到"未来页"（包含尚未回放到的数据）和"过去页"（缺少应有的已回放数据）。Buffer 管理的核心任务是避免 RO 读到"未来页"。

2. **刷脏控制**：主节点刷脏前判断 `Buffer Latest LSN <= Oldest Apply LSN`，只有所有 RO 都已回放到该页面最近修改对应的 WAL 日志时才允许刷脏。

3. **FlushList 与一致性位点**：引入 FlushList 将脏页按 oldest LSN 排序，O(1) 时间获取一致性位点。后台刷脏进程按序遍历 FlushList 刷脏，支持并行刷脏。

4. **Copy Buffer 解决热点页**：对修改频繁导致始终无法满足刷脏条件的热点页，将其拷贝到 Copy Buffer Pool。Copy Buffer 不会被修改，随 Oldest Apply LSN 推进逐步满足刷脏条件后落盘。

5. **Lazy Checkpoint**：利用一致性位点替代传统 checkpoint，无需一次性刷大量脏页，将刷脏逻辑转为后台持续维护，极大提升 checkpoint 效率。

## 关键概念

- [[Buffer管理]]：共享存储下的缓冲区管理整体机制
- [[刷脏控制]]：控制主节点何时可将脏页写入共享存储
- [[一致性位点]]：该位点前所有 WAL 修改的页面均已持久化
- [[FlushList]]：按 oldest LSN 排序的脏页列表
- [[Copy Buffer]]：解决热点页刷脏问题的缓冲区拷贝机制
- [[Lazy Checkpoint]]：基于一致性位点的轻量级 checkpoint

## 与其他素材的关联

- 与 [[2026-04-08-PolarDB-LogIndex技术]] 紧密关联：一致性位点决定了 LogIndex 中哪些 LSN 可以清除
- 是 [[2026-04-08-PolarDB-产品概览]] 中 [[Shared-Storage]] 架构的底层实现之一

## 原文精彩摘录

> 主节点在刷脏时也需要做协调，避免只读节点读取到超前的"未来页面"，也要避免只读节点读取到过时的没有在内存中被正确回放的"过去页面"。

> PolarDB 引入 FlushList 机制，将 Buffer Pool 中所有脏页按照 oldest LSN 从小到大排序。借助 FlushList，获取一致性位点的时间复杂度可以达到 O(1)。

> Lazy Checkpoint 不会把 Buffer Pool 中所有的脏页落盘，而是直接使用当前的一致性位点作为 checkpoint 位点，极大地提升了 checkpoint 的执行效率。

## 相关页面

- [[Buffer管理]]
- [[LogIndex]]
- [[PolarDB]]
- [[一致性位点]]
- [[2026-04-08-PolarDB-产品概览]]
- [[2026-04-08-PolarDB-LogIndex技术]]
