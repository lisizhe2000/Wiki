---
tags: [DataMax, 高可用, RPO, 日志中转, PolarDB]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-自研功能总览]
---

# DataMax

> PolarDB 的日志中转节点，以较低成本实现跨可用区/跨域的零数据丢失（RPO=0）同步。

## 概述

DataMax 是 [[PolarDB]] 新增的一种节点角色，专门用于跨 AZ/跨域的高可用场景。它只接收并保存 Primary 节点的 WAL 日志文件，但不回放日志也不保存数据文件，从而大幅降低存储成本。

## 架构设计

- DataMax 与 Primary 部署在同一可用区，两者之间为**同步复制**（RPO=0）
- DataMax 将接收的 WAL 日志异步转发给远端 Standby 节点
- DataMax 与 Primary 的存储设备彼此隔离，防止单点存储故障
- 分流了 Primary 向多个备库传输 WAL 日志的开销

## 高可用场景

- Primary + Replica 同时异常 → Standby 提升为 Primary（确认从 DataMax 拉取完所有日志，RPO=0）
- DataMax 异常 → 优先重启恢复，失败则重建（不影响 Primary 数据）

## 版本

V11 / v1.1.6-

## 相关页面

- [[PolarDB]]
- [[Online-Promote]]
- [[Shared-Storage]]
