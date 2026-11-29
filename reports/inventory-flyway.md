# 模块批次切分报告：flyway（https://github.com/micronaut-projects/micronaut-flyway @5eec8522d971）

- 基线：https://github.com/micronaut-projects/micronaut-flyway@5eec8522d971，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：11 条目，missing 10 / skipped 1
- 词数总计：非代码词 665 / 总词 688 / 总段 71（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 FLYWAY-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/flyway/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 10 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| FLYWAY-01 | 9 | 665 | 688 |

## 逐批次文件清单

### FLYWAY-01（非代码词 665 / 总词 688）

`modules/flyway/guide/introduction.adoc`、`modules/flyway/guide/releaseHistory.adoc`、`modules/flyway/guide/configuration/jpa.adoc`、`modules/flyway/guide/configuration/gorm.adoc`、`modules/flyway/guide/configuration/additionalConfig.adoc`、`modules/flyway/guide/graalvm.adoc`、`modules/flyway/guide/events.adoc`、`modules/flyway/guide/endpoint.adoc`、`modules/flyway/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*