---
tags: [LogIndex, PolarDB, WAL, 日志回放, 数据结构]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-LogIndex技术, 2026-04-08-PolarDB-产品概览]
---

# LogIndex

> PolarDB 独创的核心数据结构，维护数据页与修改该页的所有 LSN 的映射关系，实现 RO 节点的延迟回放与并行回放。

## 概述

LogIndex 是 [[PolarDB]] 在 [[Shared-Storage]] 架构下解决 RO 节点日志回放瓶颈的核心创新。它本质上是一个 HashTable，key 为 PageTag（标识具体数据页），value 为修改该页面的所有 LSN 列表。

## 解决的问题

传统 Share-Nothing 架构下 RO 节点的回放问题：
- RO 必须串行回放 WAL 日志，速度慢，延迟逐步增大
- 不在 Buffer Pool 中的页面需要先从磁盘读入，Cache Miss 成本高
- 持续回放导致频繁的 Buffer Pool 淘汰

LogIndex 的解决方案：
- **延迟回放（Lazy Replay）**：将回放操作推迟到真正访问该页面时执行
- **并行回放（Parallel Replay）**：多个 Backend 进程可同时回放不同页面
- **轻量传输**：RW/RO 间仅传输 [[WAL-Meta]]，不传输完整 WAL 日志

## 内存数据结构

LogIndex Memtable 包含三个核心数组：

| 数组 | 作用 |
|------|------|
| HashTable | 记录 Page → LSN List 映射，每个成员指向 Segment 数组中的 LogIndex Item |
| Segment | 存储 LogIndex Item（Item Head + Item Seg 链表），通过 Prefix/Suffix LSN 节省空间 |
| Index Order | 记录插入顺序，每成员 2 字节（前 4bit 指 LSN 下标，后 12bit 指 Segment 下标） |

内存中分为：
- **Active LogIndex Memtable**：当前正在写入的
- **Inactive LogIndex Memtable**：已写满待落盘的

## 磁盘数据结构

- 每个 LogIndex Table 包含 64 个 LogIndex Memtable
- 每个 Memtable 落盘时生成 Bloom Filter（4096 字节）用于快速检索
- LogIndex Meta 文件保证 I/O 原子性（部分写可通过 Start LSN 恢复）

## 日志回放机制

### 延迟回放流程
1. Startup 进程解析 WAL Meta 生成 LogIndex
2. 将 Buffer Pool 中对应页面标记为 Outdate
3. 推进回放位点（不实际回放）
4. 背景进程按 WAL 顺序逐步回放 Buffer Pool 中的页面
5. Backend 进程在访问时按需回放特定页面

### Mini Transaction
- 保证跨页面修改的原子性可见
- 通过 mtr lock 机制防止 Backend 进程读到不一致中间状态
- 获取 lock 顺序与回放顺序保持一致

## 与一致性位点的关系

[[一致性位点]]之前的所有 WAL 修改页面已持久化到共享存储，对应的 LogIndex 记录可被清除，减少空间占用并加速检索。

## 相关页面

- [[PolarDB]]
- [[WAL-Meta]]
- [[Buffer管理]]
- [[Shared-Storage]]
- [[一致性位点]]
