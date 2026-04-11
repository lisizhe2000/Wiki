---
tags: [PolarDB, LogIndex, WAL, 日志回放, 内存同步]
created: 2026-04-08
updated: 2026-04-08
sources: [raw/articles/2026-04-08-PolarDB-LogIndex技术.md]
---

# PolarDB LogIndex 技术详解

> PolarDB 独创的 LogIndex 数据结构，实现共享存储下 RO 节点的高效内存同步与延迟/并行回放。

## 基本信息

| 属性 | 内容 |
|------|------|
| 来源 | PolarDB GitHub 仓库文档 |
| 类型 | 技术文档（核心机制） |
| 消化日期 | 2026-04-08 |

## 核心观点

1. **解决共享存储下的回放瓶颈**：传统 Share-Nothing 架构下 RO 节点串行回放 WAL 日志导致延迟增大。[[LogIndex]] 将数据页与修改它的所有 LSN 建立映射，实现延迟回放（Lazy Replay）和并行回放（Parallel Replay）。

2. **WAL Meta 轻量传输**：RW 与 RO 之间不再传输完整的 WAL 日志，仅传输 [[WAL-Meta]]（header + main data），减少网络传输量，降低延迟。传输路径为内存到内存，减少了磁盘 I/O。

3. **精巧的内存数据结构**：LogIndex 实质为 HashTable（key=PageTag, value=LSN List），包含三个核心数组 — HashTable、Segment、Index Order。通过 Prefix/Suffix LSN 拆分避免空间浪费。

4. **磁盘持久化与 Bloom Filter**：LogIndex Memory Table 满后落盘到共享存储，每 64 个 Memtable 组成一个 LogIndex Table。通过 4096 字节的 Bloom Filter 快速判断某 Page 是否存在于特定 Table 中。

5. **Mini Transaction 保证一致性**：通过 mtr lock 机制保证跨页面修改的原子性可见，避免 Backend 进程回放时读到不一致的中间状态。

## 关键概念

- [[LogIndex]]：核心数据结构，维护 Page → LSN List 映射
- [[WAL-Meta]]：WAL 日志的元数据部分，轻量传输
- [[延迟回放]]：将回放操作推迟到真正访问页面时执行
- [[并行回放]]：多个 Backend 进程可同时回放不同页面
- [[Mini Transaction]]：保证跨页面修改原子性的锁机制
- [[Bloom Filter]]：加速 LogIndex Table 检索的概率数据结构

## 与其他素材的关联

- 与 [[2026-04-08-PolarDB-Buffer管理]] 紧密关联：一致性位点之前的 LogIndex 可被清除
- 是 [[2026-04-08-PolarDB-产品概览]] 中"毫秒级延迟"能力的底层技术支撑

## 原文精彩摘录

> 读写节点 RW 与只读节点 RO 之间不再传输完整的 WAL 日志，仅传输 WAL meta，减少网络数据传输量，降低了 RO 与 RW 节点的延迟。

> 只读节点 RO 基于 WAL Meta 生成 LogIndex 后即可推进回放位点，日志回放操作被交由背景进程及真正访问该页面的 backend 进程执行，由此 RO 节点也可实现日志的并行回放。

> PolarDB 基于 RW 节点与 RO 节点共享存储特性，设计了 LogIndex 机制来加速 RO 节点的内存同步，降低 RO 节点与 RW 节点之间的延迟。

## 相关页面

- [[LogIndex]]
- [[WAL-Meta]]
- [[Buffer管理]]
- [[PolarDB]]
- [[2026-04-08-PolarDB-产品概览]]
- [[2026-04-08-PolarDB-Buffer管理]]
