# 模块批次切分报告：spring（https://github.com/micronaut-projects/micronaut-spring @012fcd1d3fdf）

- 基线：https://github.com/micronaut-projects/micronaut-spring@012fcd1d3fdf，ref 6.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：21 条目，missing 21 / skipped 0
- 词数总计：非代码词 2463 / 总词 2443 / 总段 137（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 SPRING-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/spring/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 20 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| SPRING-01 | 20 | 2463 | 2443 |

## 逐批次文件清单

### SPRING-01（非代码词 2463 / 总词 2443）

`modules/spring/guide/introduction.adoc`、`modules/spring/guide/releaseHistory.adoc`、`modules/spring/guide/springToMicronaut.adoc`、`modules/spring/guide/springToMicronaut/springToMicronautStart.adoc`、`modules/spring/guide/springToMicronaut/springAnnotations.adoc`、`modules/spring/guide/springToMicronaut/springDataAnnotations.adoc`、`modules/spring/guide/springToMicronaut/springInterfaces.adoc`、`modules/spring/guide/springToMicronaut/springEvents.adoc`、`modules/spring/guide/springToMicronaut/springMvc.adoc`、`modules/spring/guide/springToMicronaut/springBoot.adoc`、`modules/spring/guide/springToMicronaut/springLimitations.adoc`、`modules/spring/guide/springToMicronaut/micronautClient.adoc`、`modules/spring/guide/sharingLibraries.adoc`、`modules/spring/guide/micronautInsideSpring.adoc`、`modules/spring/guide/micronautInsideSpring/springBootStarter.adoc`、`modules/spring/guide/micronautInsideSpring/springParentContext.adoc`、`modules/spring/guide/micronautInsideSpring/beanPostProcessor.adoc`、`modules/spring/guide/springGuides.adoc`、`modules/spring/guide/breaks.adoc`、`modules/spring/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*