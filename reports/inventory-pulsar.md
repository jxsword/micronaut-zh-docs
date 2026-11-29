# 模块批次切分报告：pulsar（https://github.com/micronaut-projects/micronaut-pulsar @6200ecef3653）

- 基线：https://github.com/micronaut-projects/micronaut-pulsar@6200ecef3653，ref 3.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：13 条目，missing 12 / skipped 1
- 词数总计：非代码词 3244 / 总词 3262 / 总段 122（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 PULSAR-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/pulsar/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 11 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| PULSAR-01 | 11 | 3244 | 3262 |

## 逐批次文件清单

### PULSAR-01（非代码词 3244 / 总词 3262）

`modules/pulsar/guide/introduction.adoc`、`modules/pulsar/guide/releaseHistory.adoc`、`modules/pulsar/guide/quickStart.adoc`、`modules/pulsar/guide/consumer.adoc`、`modules/pulsar/guide/reader.adoc`、`modules/pulsar/guide/producer.adoc`、`modules/pulsar/guide/authentication.adoc`、`modules/pulsar/guide/tls.adoc`、`modules/pulsar/guide/protobuf.adoc`、`modules/pulsar/guide/multitenancy.adoc`、`modules/pulsar/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*