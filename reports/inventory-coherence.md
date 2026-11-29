# 模块批次切分报告：coherence（https://github.com/micronaut-projects/micronaut-coherence @8ca096e2b4bc）

- 基线：https://github.com/micronaut-projects/micronaut-coherence@8ca096e2b4bc，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：50 条目，missing 50 / skipped 0
- 词数总计：非代码词 12148 / 总词 12367 / 总段 744（口径：保护后 wc -w 等价）
- 批次：4 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 COHERENCE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/coherence/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 48 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| COHERENCE-01 | 18 | 3452 | 3483 |
| COHERENCE-02 | 13 | 3456 | 3531 |
| COHERENCE-03 | 9 | 3401 | 3470 |
| COHERENCE-04 | 9 | 1839 | 1883 |

## 逐批次文件清单

### COHERENCE-01（非代码词 3452 / 总词 3483）

`modules/coherence/guide/introduction.adoc`、`modules/coherence/guide/releaseHistory.adoc`、`modules/coherence/guide/quickStart.adoc`、`modules/coherence/guide/breaks.adoc`、`modules/coherence/guide/bootstrap.adoc`、`modules/coherence/guide/bootstrap/defaultSession.adoc`、`modules/coherence/guide/bootstrap/multiple.adoc`、`modules/coherence/guide/bootstrap/configuration.adoc`、`modules/coherence/guide/repository.adoc`、`modules/coherence/guide/repository/limitations.adoc`、`modules/coherence/guide/repository/started.adoc`、`modules/coherence/guide/repository/using.adoc`、`modules/coherence/guide/injection.adoc`、`modules/coherence/guide/injection/injectNamedMap.adoc`、`modules/coherence/guide/injection/injectNamedMap/injectAsyncNamedMap.adoc`、`modules/coherence/guide/injection/injectNamedMap/injectViews.adoc`、`modules/coherence/guide/injection/injectNamedTopic.adoc`、`modules/coherence/guide/injection/injectNamedTopic/injectTopicPublisher.adoc`

### COHERENCE-02（非代码词 3456 / 总词 3531）

`modules/coherence/guide/injection/injectNamedTopic/injectTopicSubscriber.adoc`、`modules/coherence/guide/injection/injectNamedTopic/injectTopicSubscriber/injectTopicSubscriberFiltered.adoc`、`modules/coherence/guide/injection/injectNamedTopic/injectTopicSubscriber/injectTopicSubscriberTransformed.adoc`、`modules/coherence/guide/injection/injectSession.adoc`、`modules/coherence/guide/events.adoc`、`modules/coherence/guide/events/mapEvents.adoc`、`modules/coherence/guide/events/mapEvents/eventTypes.adoc`、`modules/coherence/guide/events/mapEvents/filteringEvents.adoc`、`modules/coherence/guide/events/mapEvents/transformingEvents.adoc`、`modules/coherence/guide/events/coherenceEvents.adoc`、`modules/coherence/guide/events/coherenceEvents/coherenceLifecycleEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/sessionLifecycleEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/lifecycleEvent.adoc`

### COHERENCE-03（非代码词 3401 / 总词 3470）

`modules/coherence/guide/events/coherenceEvents/cacheLifecycleEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/entryEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/entryProcessorEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/transactionEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/transferEvent.adoc`、`modules/coherence/guide/events/coherenceEvents/unsolicitedCommitEvent.adoc`、`modules/coherence/guide/messagingWithTopics.adoc`、`modules/coherence/guide/messagingWithTopics/publishers.adoc`、`modules/coherence/guide/messagingWithTopics/subscribers.adoc`

### COHERENCE-04（非代码词 1839 / 总词 1883）

`modules/coherence/guide/messagingWithTopics/subscribers/forwarding.adoc`、`modules/coherence/guide/filterBinding.adoc`、`modules/coherence/guide/valueExtractorBinding.adoc`、`modules/coherence/guide/transientInjection.adoc`、`modules/coherence/guide/coherenceXmlInjection.adoc`、`modules/coherence/guide/coherenceHttpSessions.adoc`、`modules/coherence/guide/cache.adoc`、`modules/coherence/guide/distributedConfiguration.adoc`、`modules/coherence/guide/injection/injectNamedTopic/injectTopicSubscriber/injectTopicSubscriberForGroup.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*