# PolarDB LogIndex 技术详解

> 来源：https://github.com/ApsaraDB/PolarDB-for-PostgreSQL/blob/main/doc/PolarDB-CN/LogIndex.md
> 抓取日期：2026-04-08

---

## 背景介绍

PolarDB 采用了共享存储一写多读架构，读写节点 RW 和多个只读节点 RO 共享同一份存储，读写节点可以读写共享存储中的数据；只读节点仅能各自通过回放日志，从共享存储中读取数据，而不能写入，只读节点 RO 通过内存同步来维护数据的一致性。

传统 share nothing 的架构下，只读节点 RO 有自己的内存及存储，只需要接收 RW 节点的 WAL 日志进行回放即可。如果需要回放的数据页不在 Buffer Pool 中，需将其从存储文件中读至 Buffer Pool 中进行回放，从而带来 CacheMiss 的成本，且持续性的回放会带来较频繁的 Buffer Pool 淘汰问题。

此外，RW 节点多个事务之间可并行执行，RO 节点则需依照 WAL 日志的顺序依次进行串行回放，导致 RO 回放速度较慢，与 RW 节点的延迟逐步增大。

与传统 share nothing 架构不同，共享存储一写多读架构下 RO 节点可直接从共享存储上获取需要回放的 WAL 日志。若共享存储上的数据页是最新的，那么 RO 可直接读取数据页而不需要再进行回放操作。基于此，PolarDB 设计了 LogIndex 来加速 RO 节点的日志回放。

## RO 内存同步架构

LogIndex 中保存了数据页与修改该数据页的所有 LSN 的映射关系，基于 LogIndex 可快速获取到修改某个数据页的所有 LSN，从而可将该数据页对应日志的回放操作延迟到真正访问该数据页的时刻进行。

RW/RO 的相关流程相较传统 share nothing 架构下有如下区别：

- 读写节点 RW 与只读节点 RO 之间不再传输完整的 WAL 日志，仅传输 WAL meta，减少网络数据传输量，降低了 RO 与 RW 节点的延迟；
- 读写节点 RW 依据 WAL meta 生成 LogIndex 写入 LogIndex Memory Table 中，LogIndex Memory Table 写满之后落盘，保存至共享存储的 LogIndex Table 中；
- 只读节点 RO 接收 RW 所发送的 WAL Meta，并基于 WAL Meta 在内存中生成相应的 LogIndex，同时将 WAL Meta 对应已存在于 Buffer Pool 中的页面标记为 Outdate；
- 只读节点 RO 基于 WAL Meta 生成 LogIndex 后即可推进回放位点，日志回放操作被交由背景进程及真正访问该页面的 backend 进程执行，由此 RO 节点也可实现日志的并行回放。

## WAL Meta

WAL 日志又称为 XLOG Record，每个 XLOG Record 由两部分组成：

- 通用首部部分 general header portion：固定长度，主要用于存放通用信息
- 数据部分 data portion：包含 header part 和 data part

共享存储模式下，RW 与 RO 之间无需传输完整的 WAL 日志，仅传输 WAL Meta 数据（general header portion + header part + main data），RO 节点可基于 WAL Meta 从共享存储上读取完整的 WAL 日志内容。

传输流程：
1. RW 节点事务修改数据时，生成 WAL 日志写入 WAL Buffer，同时拷贝 WAL meta 至 WAL Meta queue
2. 事务提交时先将 WAL Buffer flush 到磁盘，然后唤醒 WalSender
3. WalSender 从 WAL Meta queue 读取 WAL Meta 发送到 RO
4. RO 的 WalReceiver 接收后 push 到内存的 WAL Meta queue，通知 Startup 进程
5. Startup 从 WAL Meta queue 读取 meta 数据，解析生成 LogIndex memtable

## LogIndex 内存数据结构

LogIndex 实质为一个 HashTable 结构，key 为 PageTag（标识具体数据页），value 为修改该 page 的所有 LSN。

LogIndex Memtable 包含三个数组：
- HashTable：记录 Page 与修改该 Page 的 LSN List 的映射关系
- Segment：每个成员为 LogIndex Item（Item Head 或 Item Seg）
- Index Order：记录 LogIndex 添加到 Memtable 的顺序

内存中分为 Active LogIndex Memtable 和 Inactive LogIndex Memtable。Active 写满后转为 Inactive 并落盘。

## LogIndex 磁盘数据结构

磁盘上保存若干 LogIndex Table，每个可包含 64 个 LogIndex Memtable。落盘同时生成 Bloom Filter（4096 字节），用于快速判断某个 Page 是否存在于对应的 LogIndex Table 中。

LogIndex Meta 文件保证 I/O 操作的原子性。

## 日志回放

### 延迟回放

LogIndex 机制下，RO 节点的 Startup 进程基于 WAL Meta 生成 LogIndex，将对应页面标记为 Outdate 后即可推进回放位点，日志的回放交由：
- 背景回放进程：按 WAL 顺序依次回放，仅对 Buffer Pool 中存在的页面回放
- Backend 进程：仅对实际需要访问的 Page 进行回放

同时添加了 XLOG Buffer 用于缓存读取的 WAL 日志，减少 I/O 次数。

### Mini Transaction

设计了 mini transaction 锁机制以保证 Backend 进程回放过程中内存数据结构的一致性。对多个 Page LSN List 的更新被视为一个 mini transaction，通过 mtr lock 保证原子性修改。

## 总结

PolarDB 基于 RW 节点与 RO 节点共享存储特性，设计了 LogIndex 机制：
- 加速 RO 节点的内存同步
- 降低 RO 与 RW 节点之间的延迟
- 确保 RO 节点的一致性与可用性
- 支持 RO 节点的 Online Promote，加速故障恢复
