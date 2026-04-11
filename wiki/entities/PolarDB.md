---
tags: [数据库, 云原生, 阿里云, PostgreSQL]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-产品概览, 2026-04-08-PolarDB-LogIndex技术, 2026-04-08-PolarDB-Buffer管理, 2026-04-08-PolarDB-架构详解, 2026-04-08-PolarDB-HTAP详解, 2026-04-08-PolarDB-DDL同步, 2026-04-08-PolarDB-自研功能总览]
---

# PolarDB

> 阿里云自主研发的云原生数据库产品家族，基于存储计算分离架构，兼容 PostgreSQL/MySQL/Oracle。

## 概述

PolarDB 是阿里巴巴自研的新一代云原生关系型数据库，采用 [[Shared-Storage]] 的存储计算分离架构，结合软硬件协同技术，提供秒级弹性、高性能、海量存储、安全可靠的数据库服务。

## 产品形态

| 版本 | 兼容性 | 架构 | 存储上限 |
|------|--------|------|----------|
| PolarDB MySQL 版 | 100% 兼容 MySQL | Shared-Storage（一写多读） | 500 TB |
| PolarDB PostgreSQL 版 | 兼容 PostgreSQL + Oracle 语法 | Shared-Storage（一写多读） | 500 TB |
| PolarDB 分布式版 | PostgreSQL 兼容 | Shared-Nothing（CN/DN 架构） | PB 级 |

## 核心架构

### Shared-Storage 模式（集中式）

- N 份计算 + 1 份存储，所有计算节点共享同一份数据
- 通过 [[LogIndex]] 维护各节点间内存状态一致性
- 通过 [[Buffer管理]] 的刷脏控制避免"未来页"和"过去页"问题
- 集群由 1 个读写节点（RW）+ 多个只读节点（RO）组成
  - 企业版最多 15 个 RO 节点
  - 标准版最多 7 个 RO 节点

### Shared-Nothing 模式（分布式）

- 标准版：存储节点基于多数派 Paxos 协议保障强一致性
- 企业版：GMS（全局元数据服务）+ CN（无状态计算节点）+ DN（持久化存储节点）+ 列存节点 + CDC 日志节点

## 三大核心能力

1. **极致弹性**：存储与计算独立横向扩展，扩展计算集群时数据无需复制
2. **毫秒级延迟**：RW 到 RO 仅复制 [[WAL-Meta]] 而非完整 WAL 日志，配合 [[LogIndex]] 的延迟回放与并行回放
3. **[[HTAP]]**：基于 Shared-Storage 的 MPP 并行执行引擎，单机引擎处理 OLTP，分布式引擎处理 OLAP

## 性能指标

- 交易性能：最高达开源数据库的 6 倍
- 分析性能：最高达开源数据库的 400 倍
- TCO：相比自建降低约 50%
- SLA：最高 99.995%
- RPO=0（跨地域容灾）

## 多模能力

支持时空、GIS、图像、向量、搜索、图谱等多模数据处理。

## 部署方式

1. 阿里云全托管服务
2. 本地存储部署（单节点/多节点）
3. NBD 共享存储部署
4. Ceph 共享存储部署
5. PolarDB Stack（PaaS）
6. Docker 容器部署

## 开源信息

- 协议：Apache License 2.0
- 基于 PostgreSQL 内核开发
- GitHub：https://github.com/polardb/PolarDB-for-PostgreSQL

## 关键技术

- [[LogIndex]]：页面回放历史索引
- [[Buffer管理]]：共享存储下的缓冲区管理
- [[WAL-Meta]]：轻量级 WAL 元数据传输
- [[PolarDB-FileSystem]]：专用分布式文件系统

## 自研功能

### 高可用
- [[Online-Promote]]：只读节点在线提升为主节点
- [[DataMax]]：日志中转节点，跨 AZ 零数据丢失
- WAL 日志并行回放、闪回表、Resource Manager

### 高性能
- [[Shared-Server]]：内置连接池，解决高并发/短连接问题
- 预读/预扩展、表大小缓存

### 安全
- [[TDE]]：透明数据加密（AES-128/AES-256/SM4）

### 弹性跨机并行查询（ePQ）
- 自适应扫描、并行 DML、索引构建加速、分区表并行查询

### Recovery 优化
- Lazy Recovery：仅回放 LogIndex 即完成恢复
- Persistent BufferPool：重启时 BufferPool 不销毁

## 不同素材中的信息

| 素材 | 关注点 |
|------|--------|
| [[2026-04-08-PolarDB-产品概览]] | 产品全貌、形态、部署方式、性能指标 |
| [[2026-04-08-PolarDB-架构详解]] | 存储计算分离 + HTAP 架构全景、Recovery 优化 |
| [[2026-04-08-PolarDB-LogIndex技术]] | LogIndex 内存/磁盘结构、WAL Meta 传输、延迟/并行回放 |
| [[2026-04-08-PolarDB-Buffer管理]] | 刷脏控制、FlushList、Copy Buffer、Lazy Checkpoint |
| [[2026-04-08-PolarDB-HTAP详解]] | MPP 执行引擎、PxScan、弹性扩展、TPC-H 性能 |
| [[2026-04-08-PolarDB-DDL同步]] | DDL 锁同步机制、异步锁回放优化 |
| [[2026-04-08-PolarDB-自研功能总览]] | 高可用/高性能/安全/ePQ 功能清单 |

## 相关页面

- [[Shared-Storage]]
- [[LogIndex]]
- [[Buffer管理]]
- [[WAL-Meta]]
- [[HTAP]]
- [[Online-Promote]]
- [[DataMax]]
- [[TDE]]
- [[Shared-Server]]
