# 模块批次切分报告：redis（https://github.com/micronaut-projects/micronaut-redis @e530c467eef4）

- 基线：https://github.com/micronaut-projects/micronaut-redis@e530c467eef4，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：10 条目，missing 10 / skipped 0
- 词数总计：非代码词 876 / 总词 898 / 总段 80（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 REDIS-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/redis/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 9 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| REDIS-01 | 9 | 876 | 898 |

## 逐批次文件清单

### REDIS-01（非代码词 876 / 总词 898）

`modules/redis/guide/introduction.adoc`、`modules/redis/guide/releaseHistory.adoc`、`modules/redis/guide/setup.adoc`、`modules/redis/guide/config.adoc`、`modules/redis/guide/testing.adoc`、`modules/redis/guide/cache.adoc`、`modules/redis/guide/sessions.adoc`、`modules/redis/guide/graalvm.adoc`、`modules/redis/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*