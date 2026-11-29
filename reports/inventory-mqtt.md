# 模块批次切分报告：mqtt（https://github.com/micronaut-projects/micronaut-mqtt @d9cd37643605）

- 基线：https://github.com/micronaut-projects/micronaut-mqtt@d9cd37643605，ref 4.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：41 条目，missing 41 / skipped 0
- 词数总计：非代码词 3415 / 总词 3436 / 总段 185（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 MQTT-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/mqtt/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 40 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| MQTT-01 | 40 | 3415 | 3436 |

## 逐批次文件清单

### MQTT-01（非代码词 3415 / 总词 3436）

`modules/mqtt/guide/introduction.adoc`、`modules/mqtt/guide/whatsNew.adoc`、`modules/mqtt/guide/releaseNotes.adoc`、`modules/mqtt/guide/quickStart.adoc`、`modules/mqtt/guide/quickStart/mqttPublisher.adoc`、`modules/mqtt/guide/quickStart/mqttSubscriber.adoc`、`modules/mqtt/guide/quickStart/mqttHealthChecks.adoc`、`modules/mqtt/guide/hiveMq.adoc`、`modules/mqtt/guide/hiveMq/dependency.adoc`、`modules/mqtt/guide/hiveMq/config.adoc`、`modules/mqtt/guide/v3.adoc`、`modules/mqtt/guide/v3/v3dependency.adoc`、`modules/mqtt/guide/v3/v3config.adoc`、`modules/mqtt/guide/v5.adoc`、`modules/mqtt/guide/v5/v5dependency.adoc`、`modules/mqtt/guide/v5/v5config.adoc`、`modules/mqtt/guide/v5/properties.adoc`、`modules/mqtt/guide/ssl.adoc`、`modules/mqtt/guide/producer.adoc`、`modules/mqtt/guide/producer/producerMethods.adoc`、`modules/mqtt/guide/producer/producerMethods/producerParameters.adoc`、`modules/mqtt/guide/producer/producerMethods/producerParameters/producerTopic.adoc`、`modules/mqtt/guide/producer/producerMethods/producerParameters/producerQos.adoc`、`modules/mqtt/guide/producer/producerMethods/producerParameters/producerRetained.adoc`、`modules/mqtt/guide/producer/producerMethods/producerParameters/producerPayload.adoc`、`modules/mqtt/guide/producer/producerMethods/producerAcknowledge.adoc`、`modules/mqtt/guide/consumer.adoc`、`modules/mqtt/guide/consumer/consumerMethods.adoc`、`modules/mqtt/guide/consumer/consumerMethods/consumerParameters.adoc`、`modules/mqtt/guide/consumer/consumerMethods/consumerParameters/consumerTopic.adoc`、`modules/mqtt/guide/consumer/consumerMethods/consumerParameters/consumerPayload.adoc`、`modules/mqtt/guide/consumer/consumerMethods/consumerAcknowledge.adoc`、`modules/mqtt/guide/consumer/consumerExceptions.adoc`、`modules/mqtt/guide/consumer/consumerExecutor.adoc`、`modules/mqtt/guide/customBinding.adoc`、`modules/mqtt/guide/serdes.adoc`、`modules/mqtt/guide/serdes/custom.adoc`、`modules/mqtt/guide/graalvm.adoc`、`modules/mqtt/guide/breaks.adoc`、`modules/mqtt/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*