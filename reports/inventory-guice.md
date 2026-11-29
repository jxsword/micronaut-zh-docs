# 模块批次切分报告：guice（https://github.com/micronaut-projects/micronaut-guice @bcae134872e1）

- 基线：https://github.com/micronaut-projects/micronaut-guice@bcae134872e1，ref 2.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：6 条目，missing 6 / skipped 0
- 词数总计：非代码词 489 / 总词 493 / 总段 32（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 GUICE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/guice/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 5 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| GUICE-01 | 5 | 489 | 493 |

## 逐批次文件清单

### GUICE-01（非代码词 489 / 总词 493）

`modules/guice/guide/introduction.adoc`、`modules/guice/guide/releaseHistory.adoc`、`modules/guice/guide/quickStart.adoc`、`modules/guice/guide/modules.adoc`、`modules/guice/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*