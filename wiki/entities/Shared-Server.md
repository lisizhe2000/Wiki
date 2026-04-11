---
tags: [Shared Server, 连接池, 高性能, PolarDB]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-自研功能总览]
---

# Shared Server

> PolarDB 内置连接池功能，解决 PostgreSQL 在高并发/大量短连接场景下的性能和稳定性问题。

## 概述

PostgreSQL 原生 One-Process-Per-Connection 模式在高并发场景下性能差、易 OOM。外部连接池（PgBouncer/Druid）各有局限。PolarDB 的 Shared Server 从数据库内部实现连接池。

## 架构

- **Session Context**：保存在共享内存中，跨进程共享（Prepared Statement、连接私有参数、临时表元数据等）
- **Dispatcher 进程**：代理转发，用户连接通过 Dispatcher 分发到后端进程池
- **后端进程池**：按 `<user, database, GUCs>` 分组，池内进程数随负载弹性伸缩
- 用户连接与后端进程解绑，一个事务内绑定同一后端进程

## 三种执行模式

| 模式 | 特点 | 触发条件 |
|------|------|----------|
| Native | 一进程一连接，无 Dispatcher | SS 关闭，或 WAL Sender/MPP 等特殊场景 |
| Shared | 后端进程可复用共享 | SS 开启的标准状态 |
| Dedicated | 进程被污染后退化为专属 | 加载动态库、修改黑名单 GUC 等 |

## 负载调度

借鉴 AliSQL 对 MySQL 线程池的改进，使用 Stall 机制弹性控制 Worker 数量，避免用户连接饿死。

## 版本

V11 / v1.1.30-

## 相关页面

- [[PolarDB]]
