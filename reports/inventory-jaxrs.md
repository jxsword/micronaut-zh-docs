# 模块批次切分报告：jaxrs（https://github.com/micronaut-projects/micronaut-jaxrs @ecc67c3e31ff）

- 基线：https://github.com/micronaut-projects/micronaut-jaxrs@ecc67c3e31ff，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：9 条目，missing 9 / skipped 0
- 词数总计：非代码词 960 / 总词 950 / 总段 76（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 JAXRS-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/jaxrs/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 7 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| JAXRS-01 | 8 | 960 | 950 |

## 逐批次文件清单

### JAXRS-01（非代码词 960 / 总词 950）

`modules/jaxrs/guide/introduction.adoc`、`modules/jaxrs/guide/breaks.adoc`、`modules/jaxrs/guide/releaseHistory.adoc`、`modules/jaxrs/guide/quickStart.adoc`、`modules/jaxrs/guide/container.adoc`、`modules/jaxrs/guide/client.adoc`、`modules/jaxrs/guide/repository.adoc`、`modules/jaxrs/guide/supportedApi.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*