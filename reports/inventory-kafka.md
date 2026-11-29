# 模块批次切分报告：kafka（https://github.com/micronaut-projects/micronaut-kafka @07f5515f1045）

- 基线：https://github.com/micronaut-projects/micronaut-kafka@07f5515f1045，ref 6.3.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：40 条目，missing 38 / skipped 2
- 词数总计：非代码词 10024 / 总词 10123 / 总段 637（口径：保护后 wc -w 等价）
- 批次：4 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 KAFKA-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/kafka/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 39 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| KAFKA-01 | 11 | 3438 | 3485 |
| KAFKA-02 | 10 | 3052 | 3062 |
| KAFKA-03 | 13 | 3482 | 3524 |
| KAFKA-04 | 3 | 52 | 52 |

## 逐批次文件清单

### KAFKA-01（非代码词 3438 / 总词 3485）

`modules/kafka/guide/introduction.adoc`、`modules/kafka/guide/releaseHistory.adoc`、`modules/kafka/guide/kafkaCli.adoc`、`modules/kafka/guide/kafkaQuickStart.adoc`、`modules/kafka/guide/kafkaSerialization.adoc`、`modules/kafka/guide/kafkaClient/kafkaClientMethods.adoc`、`modules/kafka/guide/kafkaClient/kafkaClientConfiguration.adoc`、`modules/kafka/guide/kafkaClient/kafkaClientBatch.adoc`、`modules/kafka/guide/kafkaClient/kafkaClientScope.adoc`、`modules/kafka/guide/kafkaClient/kafkaClientTx.adoc`、`modules/kafka/guide/kafkaClient/kafkaDockerized.adoc`

### KAFKA-02（非代码词 3052 / 总词 3062）

`modules/kafka/guide/kafkaListener.adoc`、`modules/kafka/guide/kafkaListener/kafkaListenerMethods.adoc`、`modules/kafka/guide/kafkaListener/kafkaListenerScope.adoc`、`modules/kafka/guide/kafkaListener/kafkaListenerInterceptors.adoc`、`modules/kafka/guide/kafkaListener/kafkaListenerConfiguration.adoc`、`modules/kafka/guide/kafkaListener/kafkaOffsets.adoc`、`modules/kafka/guide/kafkaListener/kafkaSeek/manuallyAssigningOffsetsToAConsumerBean.adoc`、`modules/kafka/guide/kafkaListener/kafkaSeek/manualOffsetsWithMultipleTopics.adoc`、`modules/kafka/guide/kafkaListener/kafkaSeek/manuallyAssigningOffsetsFromAConsumerMethod.adoc`、`modules/kafka/guide/kafkaListener/kafkaSeek/creatingKafkaSeekOperations.adoc`

### KAFKA-03（非代码词 3482 / 总词 3524）

`modules/kafka/guide/kafkaListener/kafkaListenerBatch.adoc`、`modules/kafka/guide/kafkaListener/kafkaSendTo.adoc`、`modules/kafka/guide/kafkaListener/kafkaErrors.adoc`、`modules/kafka/guide/kafkaApplications.adoc`、`modules/kafka/guide/kafkaApplications/kafkaHealth.adoc`、`modules/kafka/guide/kafkaApplications/kafkaMetrics.adoc`、`modules/kafka/guide/kafkaApplications/kafkaTracing.adoc`、`modules/kafka/guide/kafkaApplications/kafkaNewTopics.adoc`、`modules/kafka/guide/kafkaApplications/kafkaDisabled.adoc`、`modules/kafka/guide/kafkaStreams.adoc`、`modules/kafka/guide/kafkaStreams/kafkaStreamInteractiveQuery.adoc`、`modules/kafka/guide/kafkaStreams/kafkaStreamHealth.adoc`、`modules/kafka/guide/kafkaStreams/kafkaStreamExceptions.adoc`

### KAFKA-04（非代码词 52 / 总词 52）

`modules/kafka/guide/controlPanel.adoc`、`modules/kafka/guide/kafkaGuides.adoc`、`modules/kafka/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*