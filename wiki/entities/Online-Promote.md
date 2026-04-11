---
tags: [Online Promote, 高可用, Failover, PolarDB]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-自研功能总览, 2026-04-08-PolarDB-架构详解]
---

# Online Promote

> PolarDB 一写多读架构下只读节点（Replica）在线提升为读写节点（Primary）的高可用机制。

## 概述

传统数据库支持 Standby 节点 Promote 为主库，但 [[PolarDB]] 的 Replica 节点与 Standby 不同（共享存储 + WAL Meta 同步）。PolarDB 设计了专用的 OnlinePromote 机制。

## Promote 流程

1. **Postmaster 进程**：断开所有 Backend 会话 → 以读写模式重新挂载共享存储 → 通知 Startup/LogIndex BGW 进程
2. **Startup 进程**：回放完所有旧主库 WAL → 确认 checkpoint 完成 → 拷贝本地数据到共享存储 → 重置 WAL Meta Queue → 设置为主库角色
3. **LogIndex BGW 进程**：状态机驱动（WAITING_RESET → ONLINE_PROMOTE → REDO_NOT_START），利用并行回放完成所有 [[LogIndex]] 数据的回放

## 关键设计考量

- Promote 时需以读写模式重新挂载共享存储
- 内存中控制信息需持久化到共享存储
- 需判断哪些内存中回放的数据可写入共享存储
- Replica 的缓冲区淘汰和不刷脏特性需特殊处理

## 版本

V11 / v1.1.1-

## 相关页面

- [[PolarDB]]
- [[LogIndex]]
- [[DataMax]]
- [[Shared-Storage]]
