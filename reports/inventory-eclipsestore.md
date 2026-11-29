# 模块批次切分报告：eclipsestore（https://github.com/micronaut-projects/micronaut-eclipsestore @a968c09aa83b）

- 基线：https://github.com/micronaut-projects/micronaut-eclipsestore@a968c09aa83b，ref 2.1.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：27 条目，missing 27 / skipped 0
- 词数总计：非代码词 1736 / 总词 1781 / 总段 162（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 ECLIPSESTORE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/eclipsestore/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 25 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| ECLIPSESTORE-01 | 26 | 1736 | 1781 |

## 逐批次文件清单

### ECLIPSESTORE-01（非代码词 1736 / 总词 1781）

`modules/eclipsestore/guide/introduction.adoc`、`modules/eclipsestore/guide/releaseHistory.adoc`、`modules/eclipsestore/guide/breaks.adoc`、`modules/eclipsestore/guide/dependency.adoc`、`modules/eclipsestore/guide/configuration.adoc`、`modules/eclipsestore/guide/rootInstance.adoc`、`modules/eclipsestore/guide/annotations.adoc`、`modules/eclipsestore/guide/storage.adoc`、`modules/eclipsestore/guide/storage/storageWithStorageManager.adoc`、`modules/eclipsestore/guide/storage/storageWithStore.adoc`、`modules/eclipsestore/guide/storageTargets.adoc`、`modules/eclipsestore/guide/storageTargets/postgres.adoc`、`modules/eclipsestore/guide/storageTargets/s3.adoc`、`modules/eclipsestore/guide/storageTargets/dynamodb.adoc`、`modules/eclipsestore/guide/storageTargets/blob.adoc`、`modules/eclipsestore/guide/cache.adoc`、`modules/eclipsestore/guide/cache/cacheConfiguration.adoc`、`modules/eclipsestore/guide/cache/cacheStorage.adoc`、`modules/eclipsestore/guide/eclipsestoreMetrics.adoc`、`modules/eclipsestore/guide/storageHealth.adoc`、`modules/eclipsestore/guide/rest.adoc`、`modules/eclipsestore/guide/rest/restSetup.adoc`、`modules/eclipsestore/guide/rest/restConfiguration.adoc`、`modules/eclipsestore/guide/rest/restGui.adoc`、`modules/eclipsestore/guide/repository.adoc`、`modules/eclipsestore/guide/storageTargets/firestore.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*