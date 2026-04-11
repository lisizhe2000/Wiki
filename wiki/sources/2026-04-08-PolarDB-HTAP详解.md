---
tags: [PolarDB, HTAP, MPP, 并行执行, ePQ]
created: 2026-04-08
updated: 2026-04-08
sources: [raw/articles/docs.polardbpg.com/theory-arch-htap.md]
---

# PolarDB HTAP 架构详解

> PolarDB 分布式 MPP 执行引擎的完整技术解读，包括架构原理、弹性扩展、消除倾斜、性能对比。

## 基本信息

| 属性 | 内容 |
|------|------|
| 来源 | docs.polardbpg.com — HTAP 架构详解 |
| 作者 | 严华 |
| 类型 | 技术文档（HTAP 架构） |
| 消化日期 | 2026-04-08 |

## 核心观点

1. **HTAP 方案选择**：PolarDB 选择"存储共享 + 计算分离"，TP 在 RW/RO 上单机执行，AP 在 RO 上 MPP 分布式执行。相比完全分离（成本高、有延迟）和完全共享（互相影响）更优。

2. **PxScan 算子**：核心创新，将 shared-storage 数据映射为 shared-nothing 数据。通过 Worker 间协调将表划分为虚拟分区数据块，每个 Worker 扫描各自部分。

3. **Serverless 弹性扩展**：通过分布式事务一致性（Global Snapshot + LSN 回放等待）+ 无状态化设计（外部依赖放共享存储），任意 RO 可成为 Coordinator，单机并行度 + 节点数量均可弹性调整。

4. **自适应扫描消除倾斜**：Coordinator 内 Data/Control 双线程，动态分配扫描任务实现"能者多劳"，同时维护 Buffer Pool 亲和性。

5. **TPC-H 性能**：分布式 vs 单机并行平均加速 23 倍（3 条 SQL 加速 60 倍）；与传统 MPP 对比，同配置达 90%，DOP=8 时为传统 MPP 的 5-6 倍。

## 关键概念

- [[HTAP]]：混合事务/分析处理
- [[PxScan]]：[待创建] PolarDB 共享存储并行扫描算子
- [[分布式优化器]]：[待创建] 基于 GPORCA 扩展的共享存储感知优化器
- [[自适应扫描]]：[待创建] 动态消除数据倾斜的扫描机制

## 与其他素材的关联

- 是 [[2026-04-08-PolarDB-架构详解]] 中 HTAP 部分的独立深入展开
- HTAP 的使用参数配置在本文档中详细列出

## 相关页面

- [[HTAP]]
- [[PolarDB]]
- [[Shared-Storage]]
