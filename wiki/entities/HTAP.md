---
tags: [HTAP, 混合负载, OLTP, OLAP, MPP]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-产品概览]
---

# HTAP

> Hybrid Transactional/Analytical Processing，混合事务/分析处理，PolarDB 基于共享存储的 MPP 引擎实现 OLTP 与 OLAP 统一。

## 概述

HTAP（Hybrid Transactional/Analytical Processing）是 [[PolarDB]] 的三大核心能力之一。基于 [[Shared-Storage]] 的分布式并行执行框架，在 OLTP 场景下加速 OLAP 查询，一套数据支持两套计算引擎。

## 两套计算引擎

| 引擎 | 用途 | 特点 |
|------|------|------|
| 单机执行引擎 | 处理 OLTP（事务型）负载 | 高并发，低延迟 |
| 分布式执行引擎（MPP） | 处理 OLAP（分析型）负载 | 弹性利用多节点 CPU，加速大查询 |

## 技术实现

在存储计算分离后，单个 RO 节点处理分析查询时无法充分利用：
- 存储侧的大 I/O 带宽
- 其他 RO 节点的 CPU、内存和 I/O 资源

PolarDB 的 MPP 引擎在 SQL 级别上弹性利用任意数目的 CPU 来加速分析查询，支持 OLAP 和 OLTP 混合负载场景。

## 性能指标

- 分析性能最高达开源数据库的 400 倍
- 支持并行查询与列存索引

## 相关页面

- [[PolarDB]]
- [[Shared-Storage]]
