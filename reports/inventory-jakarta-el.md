# 模块批次切分报告：jakarta-el（https://github.com/micronaut-projects/micronaut-jakarta-el @c16d8ff69fa9）

- 基线：https://github.com/micronaut-projects/micronaut-jakarta-el@c16d8ff69fa9，ref 1.1.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：11 条目，missing 11 / skipped 0
- 词数总计：非代码词 7110 / 总词 7077 / 总段 211（口径：保护后 wc -w 等价）
- 批次：3 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 JAKARTAEL-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/jakarta-el/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 10 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| JAKARTAEL-01 | 6 | 2929 | 2940 |
| JAKARTAEL-02 | 1 | 1144 | 1158 |
| JAKARTAEL-03 | 3 | 3037 | 2979 |

## 逐批次文件清单

### JAKARTAEL-01（非代码词 2929 / 总词 2940）

`modules/jakarta-el/guide/introduction.adoc`、`modules/jakarta-el/guide/whyCompiled.adoc`、`modules/jakarta-el/guide/releaseHistory.adoc`、`modules/jakarta-el/guide/quickStart.adoc`、`modules/jakarta-el/guide/declaringExpressions.adoc`、`modules/jakarta-el/guide/declaringBeans.adoc`

### JAKARTAEL-02（非代码词 1144 / 总词 1158）

`modules/jakarta-el/guide/examples.adoc`

### JAKARTAEL-03（非代码词 3037 / 总词 2979）

`modules/jakarta-el/guide/runtimeParsing.adoc`、`modules/jakarta-el/guide/reflection.adoc`、`modules/jakarta-el/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*