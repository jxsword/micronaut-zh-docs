# 模块批次切分报告：cassandra（https://github.com/micronaut-projects/micronaut-cassandra @0296dcce8ee8）

- 基线：https://github.com/micronaut-projects/micronaut-cassandra@0296dcce8ee8，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：8 条目，missing 8 / skipped 0
- 词数总计：非代码词 309 / 总词 322 / 总段 37（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 CASSANDRA-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/cassandra/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 7 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| CASSANDRA-01 | 7 | 309 | 322 |

## 逐批次文件清单

### CASSANDRA-01（非代码词 309 / 总词 322）

`modules/cassandra/guide/introduction.adoc`、`modules/cassandra/guide/releaseHistory.adoc`、`modules/cassandra/guide/setup.adoc`、`modules/cassandra/guide/health.adoc`、`modules/cassandra/guide/additional.adoc`、`modules/cassandra/guide/graalvm.adoc`、`modules/cassandra/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*