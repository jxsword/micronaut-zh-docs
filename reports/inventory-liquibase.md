# 模块批次切分报告：liquibase（https://github.com/micronaut-projects/micronaut-liquibase @4c9bfe13d4c6）

- 基线：https://github.com/micronaut-projects/micronaut-liquibase@4c9bfe13d4c6，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：8 条目，missing 8 / skipped 0
- 词数总计：非代码词 618 / 总词 645 / 总段 78（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 LIQUIBASE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/liquibase/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 7 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| LIQUIBASE-01 | 7 | 618 | 645 |

## 逐批次文件清单

### LIQUIBASE-01（非代码词 618 / 总词 645）

`modules/liquibase/guide/introduction.adoc`、`modules/liquibase/guide/releaseHistory.adoc`、`modules/liquibase/guide/configuration.adoc`、`modules/liquibase/guide/gorm.adoc`、`modules/liquibase/guide/graalvm.adoc`、`modules/liquibase/guide/endpoint.adoc`、`modules/liquibase/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*