# 模块批次切分报告：nats（https://github.com/micronaut-projects/micronaut-nats @7910593619ae）

- 基线：https://github.com/micronaut-projects/micronaut-nats@7910593619ae，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：38 条目，missing 38 / skipped 0
- 词数总计：非代码词 4682 / 总词 4739 / 总段 252（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 NATS-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/nats/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 37 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| NATS-01 | 26 | 3450 | 3498 |
| NATS-02 | 11 | 1232 | 1241 |

## 逐批次文件清单

### NATS-01（非代码词 3450 / 总词 3498）

`modules/nats/guide/introduction.adoc`、`modules/nats/guide/releaseHistory.adoc`、`modules/nats/guide/cli.adoc`、`modules/nats/guide/quickStart.adoc`、`modules/nats/guide/config.adoc`、`modules/nats/guide/producer.adoc`、`modules/nats/guide/producer/producerMethods.adoc`、`modules/nats/guide/producer/producerMethods/producerParameters.adoc`、`modules/nats/guide/producer/producerMethods/producerParameters/producerSubject.adoc`、`modules/nats/guide/producer/producerMethods/producerParameters/producerHeaders.adoc`、`modules/nats/guide/producer/producerMethods/producerParameters/producerBody.adoc`、`modules/nats/guide/consumer.adoc`、`modules/nats/guide/consumer/consumerMethods.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters/consumerSubject.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters/consumerHeaders.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters/consumerTypes.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters/consumerBody.adoc`、`modules/nats/guide/consumer/consumerMethods/consumerParameters/consumerCustom.adoc`、`modules/nats/guide/rpc.adoc`、`modules/nats/guide/serdes.adoc`、`modules/nats/guide/serdes/custom.adoc`、`modules/nats/guide/health.adoc`、`modules/nats/guide/jetstream.adoc`、`modules/nats/guide/jetstream/streams.adoc`、`modules/nats/guide/jetstream/streams/configuration.adoc`

### NATS-02（非代码词 1232 / 总词 1241）

`modules/nats/guide/jetstream/streams/js_producer.adoc`、`modules/nats/guide/jetstream/streams/js_consumer.adoc`、`modules/nats/guide/jetstream/streams/js_consumer/pushconsumer.adoc`、`modules/nats/guide/jetstream/streams/js_consumer/pullconsumer.adoc`、`modules/nats/guide/jetstream/keyvalue.adoc`、`modules/nats/guide/jetstream/keyvalue/kv_configuration.adoc`、`modules/nats/guide/jetstream/keyvalue/usage.adoc`、`modules/nats/guide/jetstream/objectstore.adoc`、`modules/nats/guide/jetstream/objectstore/os_configuration.adoc`、`modules/nats/guide/jetstream/objectstore/os_usage.adoc`、`modules/nats/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*