---
tags: [WAL, 日志, PolarDB, 复制]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-LogIndex技术]
---

# WAL Meta

> PolarDB 中 RW 与 RO 节点间轻量传输的 WAL 日志元数据，减少网络传输量，降低复制延迟。

## 概述

在 [[PolarDB]] 的 [[Shared-Storage]] 架构下，RW 与 RO 节点共享同一份存储，因此不需要传输完整的 WAL 日志。WAL Meta 是 WAL 日志（XLOG Record）的元数据部分，包含 general header portion + header part + main data，不含 block data（实际数据载荷）。

## 组成

完整 WAL 日志（XLOG Record）由两部分组成：

| 部分 | 内容 | 是否传输 |
|------|------|----------|
| General Header Portion | XLogRecord 结构体，固定长度，含事务 ID、资源管理器类型等 | 是（WAL Meta） |
| Header Part | XLogRecordBlockHeader + XLogRecordDataHeader | 是（WAL Meta） |
| Main Data | 主数据 | 是（WAL Meta） |
| Block Data | 实际数据页内容 | 否 |

## 传输流程

1. RW 节点事务修改数据 → 生成 WAL 写入 WAL Buffer，同时拷贝 WAL Meta 到内存队列
2. 事务提交 → WAL Buffer flush 到磁盘 → 唤醒 WalSender
3. WalSender 从 WAL Meta queue 读取 Meta → 通过流复制发送到 RO
4. RO 的 WalReceiver 接收 → push 到内存 WAL Meta queue → 通知 Startup
5. Startup 从 WAL Meta queue 解析生成 [[LogIndex]] Memtable

## 优势

- 传输量显著减少（不含 block data）
- 全程内存操作，减少磁盘 I/O
- 降低 RW 与 RO 之间的复制延迟

## 相关页面

- [[PolarDB]]
- [[LogIndex]]
- [[Shared-Storage]]
