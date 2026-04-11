---
tags: [Buffer管理, PolarDB, 刷脏控制, 一致性位点]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-Buffer管理, 2026-04-08-PolarDB-LogIndex技术]
---

# Buffer管理

> PolarDB 共享存储架构下的缓冲区管理机制，通过刷脏控制、FlushList、Copy Buffer、Lazy Checkpoint 等技术解决一写多读的数据一致性问题。

## 概述

在 [[PolarDB]] 的 [[Shared-Storage]] 架构下，主节点（RW）和只读节点（RO）共享同一份存储数据。Buffer 管理的核心任务是：
- 避免 RO 读到"未来页"（主节点刷脏太快）
- 维护 [[一致性位点]]（加速 RO 回放效率）

## 核心机制

### 1. 刷脏控制
判断规则：`Buffer Latest LSN <= Oldest Apply LSN` 时才允许刷脏。确保所有 RO 都已回放到该页面最近修改对应的 WAL 日志。

### 2. FlushList
- 将所有脏页按 oldest LSN 从小到大排序
- O(1) 时间获取 [[一致性位点]]
- 后台刷脏进程（bgwriter）按"先修改先落盘"策略遍历

### 3. 并行刷脏
多个 bgwriter 进程从 FlushList 获取不同批次数据页并行刷脏。

### 4. Copy Buffer
解决热点页问题：
- 频繁修改的 Buffer 可能始终不满足刷脏条件
- 拷贝到 Copy Buffer Pool，Copy Buffer 不会被修改
- 随 Oldest Apply LSN 推进逐步满足刷脏条件后落盘
- 原 Buffer 重新生成 Oldest LSN，追加到 FlushList 末尾

### 5. Lazy Checkpoint
- 利用一致性位点替代传统 checkpoint
- 无需一次性刷大量脏页
- 将"一次大量刷"转为"后台持续小量刷"
- 注意：与 Full Page Write 功能互斥

## 一致性位点

一致性位点 = min(FlushList 最小 Oldest LSN, Copy Buffer Pool 最小 Oldest LSN)

该位点前所有 WAL 修改的页面已持久化，RO 无需回放该位点前的日志，[[LogIndex]] 中对应记录可被清除。

## 相关页面

- [[PolarDB]]
- [[Shared-Storage]]
- [[LogIndex]]
- [[一致性位点]]
