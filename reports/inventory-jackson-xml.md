# 模块批次切分报告：jackson-xml（https://github.com/micronaut-projects/micronaut-jackson-xml @4cf2600b1268）

- 基线：https://github.com/micronaut-projects/micronaut-jackson-xml@4cf2600b1268，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：7 条目，missing 7 / skipped 0
- 词数总计：非代码词 209 / 总词 217 / 总段 24（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 JACKSONXML-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/jackson-xml/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 6 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| JACKSONXML-01 | 6 | 209 | 217 |

## 逐批次文件清单

### JACKSONXML-01（非代码词 209 / 总词 217）

`modules/jackson-xml/guide/introduction.adoc`、`modules/jackson-xml/guide/dependency.adoc`、`modules/jackson-xml/guide/example.adoc`、`modules/jackson-xml/guide/releaseHistory.adoc`、`modules/jackson-xml/guide/repository.adoc`、`modules/jackson-xml/guide/breaks.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*