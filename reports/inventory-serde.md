# 模块批次切分报告：serde（https://github.com/micronaut-projects/micronaut-serialization @03f22181247e）

- 基线：https://github.com/micronaut-projects/micronaut-serialization@03f22181247e，ref 3.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：29 条目，missing 29 / skipped 0
- 词数总计：非代码词 9136 / 总词 9128 / 总段 445（口径：保护后 wc -w 等价）
- 批次：3 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 SERDE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/serde/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 27 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| SERDE-01 | 11 | 2957 | 2997 |
| SERDE-02 | 8 | 2810 | 2793 |
| SERDE-03 | 9 | 3369 | 3338 |

## 逐批次文件清单

### SERDE-01（非代码词 2957 / 总词 2997）

`modules/serde/guide/introduction.adoc`、`modules/serde/guide/introduction/why.adoc`、`modules/serde/guide/releaseHistory.adoc`、`modules/serde/guide/quickStart.adoc`、`modules/serde/guide/quickStart/jacksonQuick.adoc`、`modules/serde/guide/quickStart/jsonpQuick.adoc`、`modules/serde/guide/quickStart/bsonQuick.adoc`、`modules/serde/guide/quickStart/cborQuick.adoc`、`modules/serde/guide/quickStart/yamlQuick.adoc`、`modules/serde/guide/quickStart/tomlQuick.adoc`、`modules/serde/guide/quickStart/propertiesQuick.adoc`

### SERDE-02（非代码词 2810 / 总词 2793）

`modules/serde/guide/quickStart/xmlQuick.adoc`、`modules/serde/guide/jacksonAnnotations.adoc`、`modules/serde/guide/jacksonConfiguration.adoc`、`modules/serde/guide/jsonbAnnotations.adoc`、`modules/serde/guide/jsonbAnnotations/annotations.adoc`、`modules/serde/guide/jsonbAnnotations/extensionBeans.adoc`、`modules/serde/guide/jsonbAnnotations/programmaticConfiguration.adoc`、`modules/serde/guide/bsonAnnotations.adoc`

### SERDE-03（非代码词 3369 / 总词 3338）

`modules/serde/guide/protobuf.adoc`、`modules/serde/guide/coercion.adoc`、`modules/serde/guide/builders.adoc`、`modules/serde/guide/serdes.adoc`、`modules/serde/guide/serdeImport.adoc`、`modules/serde/guide/keys.adoc`、`modules/serde/guide/breaks.adoc`、`modules/serde/guide/repository.adoc`、`modules/serde/guide/jacksonFilter.adoc`

## toc 键无对应文件的条目

- modules/serde/guide/jacksonAnnotations/jacksonFilter.adoc

---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*