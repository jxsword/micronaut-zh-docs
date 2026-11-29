# 模块批次切分报告：jms（https://github.com/micronaut-projects/micronaut-jms @fe2c6998a6e8）

- 基线：https://github.com/micronaut-projects/micronaut-jms@fe2c6998a6e8，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：25 条目，missing 24 / skipped 1
- 词数总计：非代码词 4039 / 总词 4055 / 总段 195（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 JMS-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/jms/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 23 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| JMS-01 | 19 | 3452 | 3469 |
| JMS-02 | 4 | 587 | 586 |

## 逐批次文件清单

### JMS-01（非代码词 3452 / 总词 3469）

`modules/jms/guide/introduction.adoc`、`modules/jms/guide/whatsNew.adoc`、`modules/jms/guide/breaks.adoc`、`modules/jms/guide/quickStart.adoc`、`modules/jms/guide/configuration/activemqClassic.adoc`、`modules/jms/guide/configuration/activemqArtemis.adoc`、`modules/jms/guide/configuration/sqs.adoc`、`modules/jms/guide/configuration/otherBrokers.adoc`、`modules/jms/guide/configuration/customizing.adoc`、`modules/jms/guide/binding.adoc`、`modules/jms/guide/serdes.adoc`、`modules/jms/guide/errorHandlers.adoc`、`modules/jms/guide/successHandlers.adoc`、`modules/jms/guide/messageSelector.adoc`、`modules/jms/guide/deliveryOptions.adoc`、`modules/jms/guide/producers.adoc`、`modules/jms/guide/listenerConcurrency.adoc`、`modules/jms/guide/healthAndMetrics.adoc`、`modules/jms/guide/topicSubscriptions.adoc`

### JMS-02（非代码词 587 / 总词 586）

`modules/jms/guide/listenerRecovery.adoc`、`modules/jms/guide/graalvm.adoc`、`modules/jms/guide/repository.adoc`、`modules/jms/guide/configuration/general.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*