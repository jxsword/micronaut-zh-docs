# 模块批次切分报告：gcp（https://github.com/micronaut-projects/micronaut-gcp @713ef097d4f0）

- 基线：https://github.com/micronaut-projects/micronaut-gcp@713ef097d4f0，ref 6.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：42 条目，missing 41 / skipped 1
- 词数总计：非代码词 8012 / 总词 8068 / 总段 415（口径：保护后 wc -w 等价）
- 批次：3 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 GCP-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/gcp/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 40 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| GCP-01 | 17 | 3089 | 3109 |
| GCP-02 | 12 | 3461 | 3485 |
| GCP-03 | 11 | 1462 | 1474 |

## 逐批次文件清单

### GCP-01（非代码词 3089 / 总词 3109）

`modules/gcp/guide/introduction.adoc`、`modules/gcp/guide/setup.adoc`、`modules/gcp/guide/releaseHistory.adoc`、`modules/gcp/guide/logging.adoc`、`modules/gcp/guide/tracing.adoc`、`modules/gcp/guide/authorizingClients.adoc`、`modules/gcp/guide/cloudFunction.adoc`、`modules/gcp/guide/cloudFunction/simpleFunctions.adoc`、`modules/gcp/guide/cloudFunction/httpFunctions.adoc`、`modules/gcp/guide/cloudFunction/cloudEventsFunctions.adoc`、`modules/gcp/guide/cloudRun.adoc`、`modules/gcp/guide/pubsub/pubsubIntroduction.adoc`、`modules/gcp/guide/pubsub/quickstart.adoc`、`modules/gcp/guide/pubsub/pubsubProperties.adoc`、`modules/gcp/guide/pubsub/producer.adoc`、`modules/gcp/guide/pubsub/producer/publisherContentType.adoc`、`modules/gcp/guide/pubsub/producer/publisherHeaders.adoc`

### GCP-02（非代码词 3461 / 总词 3485）

`modules/gcp/guide/pubsub/producer/publisherProperties.adoc`、`modules/gcp/guide/pubsub/producer/messageId.adoc`、`modules/gcp/guide/pubsub/ordering.adoc`、`modules/gcp/guide/pubsub/pullConsumer.adoc`、`modules/gcp/guide/pubsub/pullConsumer/subscriberContentType.adoc`、`modules/gcp/guide/pubsub/pullConsumer/subscriberReactive.adoc`、`modules/gcp/guide/pubsub/pullConsumer/subscriberHeaders.adoc`、`modules/gcp/guide/pubsub/pullConsumer/subscriberProperties.adoc`、`modules/gcp/guide/pubsub/pullConsumer/messageAcknowledge.adoc`、`modules/gcp/guide/pubsub/pullConsumer/errorHandling.adoc`、`modules/gcp/guide/pubsub/pullConsumer/customParameter.adoc`、`modules/gcp/guide/pubsub/serdes.adoc`

### GCP-03（非代码词 1462 / 总词 1474）

`modules/gcp/guide/pubsub/executors.adoc`、`modules/gcp/guide/pubsub/emulator.adoc`、`modules/gcp/guide/pubsub/pushTesting.adoc`、`modules/gcp/guide/secretManager.adoc`、`modules/gcp/guide/secretManager/distributedConfiguration.adoc`、`modules/gcp/guide/secretManager/secretManagerClient.adoc`、`modules/gcp/guide/cloudStorage.adoc`、`modules/gcp/guide/gcpGuides.adoc`、`modules/gcp/guide/breaks.adoc`、`modules/gcp/guide/repository.adoc`、`modules/gcp/guide/pubsub/pushConfiguration.adoc`

## toc 键无对应文件的条目

- modules/gcp/guide/pubsub/pullConsumer/pushConfiguration.adoc

---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*