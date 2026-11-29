# 模块批次切分报告：rabbitmq（https://github.com/micronaut-projects/micronaut-rabbitmq @327f89b93db3）

- 基线：https://github.com/micronaut-projects/micronaut-rabbitmq@327f89b93db3，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：40 条目，missing 40 / skipped 0
- 词数总计：非代码词 5094 / 总词 5117 / 总段 249（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 RABBITMQ-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/rabbitmq/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 39 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| RABBITMQ-01 | 23 | 3356 | 3386 |
| RABBITMQ-02 | 16 | 1738 | 1731 |

## 逐批次文件清单

### RABBITMQ-01（非代码词 3356 / 总词 3386）

`modules/rabbitmq/guide/introduction.adoc`、`modules/rabbitmq/guide/whatsNew.adoc`、`modules/rabbitmq/guide/cli.adoc`、`modules/rabbitmq/guide/quickStart.adoc`、`modules/rabbitmq/guide/config.adoc`、`modules/rabbitmq/guide/producer.adoc`、`modules/rabbitmq/guide/producer/producerMethods.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters/producerBinding.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters/producerMandatory.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters/producerProperties.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters/producerHeaders.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerParameters/producerBody.adoc`、`modules/rabbitmq/guide/producer/producerMethods/producerAcknowledge.adoc`、`modules/rabbitmq/guide/consumer.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerQueue.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerProperties.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerHeaders.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerTypes.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerBody.adoc`、`modules/rabbitmq/guide/consumer/consumerMethods/consumerParameters/consumerCustom.adoc`

### RABBITMQ-02（非代码词 1738 / 总词 1731）

`modules/rabbitmq/guide/consumer/consumerMethods/consumerAcknowledge.adoc`、`modules/rabbitmq/guide/consumer/consumerExceptions.adoc`、`modules/rabbitmq/guide/consumer/consumerExecutor.adoc`、`modules/rabbitmq/guide/consumer/consumerEvents.adoc`、`modules/rabbitmq/guide/rpc.adoc`、`modules/rabbitmq/guide/rpc/rpcClientSide.adoc`、`modules/rabbitmq/guide/rpc/rpcServerSide.adoc`、`modules/rabbitmq/guide/rpc/rpcConfiguration.adoc`、`modules/rabbitmq/guide/initialization.adoc`、`modules/rabbitmq/guide/serdes.adoc`、`modules/rabbitmq/guide/serdes/custom.adoc`、`modules/rabbitmq/guide/health.adoc`、`modules/rabbitmq/guide/metrics.adoc`、`modules/rabbitmq/guide/rabbitmqGuides.adoc`、`modules/rabbitmq/guide/breaks.adoc`、`modules/rabbitmq/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*