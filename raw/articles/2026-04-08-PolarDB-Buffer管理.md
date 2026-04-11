# PolarDB 缓冲区管理

> 来源：https://github.com/ApsaraDB/PolarDB-for-PostgreSQL/blob/main/doc/PolarDB-CN/Buffer_Management.md
> 抓取日期：2026-04-08

---

## 背景介绍

传统数据库的主备架构，主备有各自的存储，备节点回放 WAL 日志并读写自己的存储。PolarDB 基于共享存储的一写多读架构，主备使用共享存储中的一份数据。

一写多读架构下，只读节点可能从共享存储中读到两类数据页：

- 未来页：数据页中包含只读节点尚未回放到的数据（如 RO 回放到 LSN 200，但页面已包含 LSN 300 的改动）
- 过去页：数据页中未包含所有回放位点之前的改动（如 RO 回放到 LSN 200，但再次从共享存储读取的页面不含 LSN 200 的改动）

## 刷脏控制

为避免只读节点读取到"未来页"，PolarDB 引入刷脏控制功能。主节点将数据页写入共享存储时，判断所有只读节点是否均已回放到该数据页最近一次修改对应的 WAL 日志。

判断规则：
- 如果 Buffer Latest LSN <= Oldest Apply LSN → 可以刷脏
- 否则 → 不能刷脏

## 一致性位点

一致性位点表示该位点之前的所有 WAL 日志修改的数据页均已持久化到存储。只读节点仅需回放一致性位点和当前回放位点之间的 WAL 日志。

### FlushList

将 Buffer Pool 中所有脏页按照 oldest LSN 从小到大排序，获取一致性位点的时间复杂度达到 O(1)。

后台刷脏进程（bgwriter）采用"先被修改的 Buffer 先落盘"策略，从前往后遍历 FlushList 逐个刷脏。

### 并行刷脏

每个后台刷脏进程从 FlushList 中获取一批数据页进行刷脏，进一步提升一致性位点推进效率。

## 热点页与 Copy Buffer

某个 Buffer 修改非常频繁时，可能导致其始终无法满足刷脏条件（Buffer Latest LSN 总是大于 Oldest Apply LSN），称为热点页。

Copy Buffer 机制：
1. 将不满足刷脏条件的 Buffer 拷贝至 Copy Buffer Pool
2. Copy Buffer 不会再被修改，随着 Oldest Apply LSN 推进逐步满足刷脏条件
3. 原 Buffer 被修改后重新生成 Oldest LSN，追加到 FlushList 末尾

引入 Copy Buffer 后，一致性位点 = min(FlushList 最小 Oldest LSN, Copy Buffer Pool 最小 Oldest LSN)。

## Lazy Checkpoint

借助一致性位点，PolarDB 引入 Lazy Checkpoint：
- 不会把 Buffer Pool 中所有脏页落盘
- 直接使用当前一致性位点作为 checkpoint 位点
- 将一次性刷大量脏页的逻辑转为后台持续刷脏并维护一致性位点
- 极大提升 checkpoint 执行效率

注意：Lazy Checkpoint 与 Full Page Write 功能有冲突，开启 FPW 后会自动关闭该功能。
