# 模块批次切分报告：json-schema（https://github.com/micronaut-projects/micronaut-json-schema @6d3de6771a29）

- 基线：https://github.com/micronaut-projects/micronaut-json-schema@6d3de6771a29，ref 2.3.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：24 条目，missing 24 / skipped 0
- 词数总计：非代码词 5517 / 总词 5568 / 总段 295（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 JSONSCHEMA-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/json-schema/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 22 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| JSONSCHEMA-01 | 16 | 2878 | 2889 |
| JSONSCHEMA-02 | 7 | 2639 | 2679 |

## 逐批次文件清单

### JSONSCHEMA-01（非代码词 2878 / 总词 2889）

`modules/json-schema/guide/introduction.adoc`、`modules/json-schema/guide/dependencies.adoc`、`modules/json-schema/guide/quickStart.adoc`、`modules/json-schema/guide/processor.adoc`、`modules/json-schema/guide/processor/globalConfiguration.adoc`、`modules/json-schema/guide/processor/configuration.adoc`、`modules/json-schema/guide/processor/serving.adoc`、`modules/json-schema/guide/processor/loading.adoc`、`modules/json-schema/guide/processor/validation.adoc`、`modules/json-schema/guide/processor/sources/javadoc.adoc`、`modules/json-schema/guide/processor/sources/validationAnnotations.adoc`、`modules/json-schema/guide/processor/sources/jacksonAnnotations.adoc`、`modules/json-schema/guide/generator.adoc`、`modules/json-schema/guide/generator/registration.adoc`、`modules/json-schema/guide/generator/usage.adoc`、`modules/json-schema/guide/generator/records.adoc`

### JSONSCHEMA-02（非代码词 2639 / 总词 2679）

`modules/json-schema/guide/generator/oracle.adoc`、`modules/json-schema/guide/generator/support.adoc`、`modules/json-schema/guide/generator/example.adoc`、`modules/json-schema/guide/configurationValidator.adoc`、`modules/json-schema/guide/repository.adoc`、`modules/json-schema/guide/releaseHistory.adoc`、`modules/json-schema/guide/sources.adoc`

## toc 键无对应文件的条目

- modules/json-schema/guide/processor/sources.adoc

---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*