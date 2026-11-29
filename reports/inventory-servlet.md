# 模块批次切分报告：servlet（https://github.com/micronaut-projects/micronaut-servlet @7f7da7624630）

- 基线：https://github.com/micronaut-projects/micronaut-servlet@7f7da7624630，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：18 条目，missing 18 / skipped 0
- 词数总计：非代码词 1906 / 总词 1952 / 总段 183（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 SERVLET-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/servlet/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 17 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| SERVLET-01 | 17 | 1906 | 1952 |

## 逐批次文件清单

### SERVLET-01（非代码词 1906 / 总词 1952）

`modules/servlet/guide/introduction.adoc`、`modules/servlet/guide/releaseHistory.adoc`、`modules/servlet/guide/servletApi.adoc`、`modules/servlet/guide/servletAnnotation.adoc`、`modules/servlet/guide/warDeployment.adoc`、`modules/servlet/guide/warDeployment/versioning.adoc`、`modules/servlet/guide/warDeployment/externalConfig.adoc`、`modules/servlet/guide/warDeployment/warContext.adoc`、`modules/servlet/guide/jetty.adoc`、`modules/servlet/guide/tomcat.adoc`、`modules/servlet/guide/undertow.adoc`、`modules/servlet/guide/httpServer.adoc`、`modules/servlet/guide/httpPoja.adoc`、`modules/servlet/guide/knownIssues.adoc`、`modules/servlet/guide/faq.adoc`、`modules/servlet/guide/breaks.adoc`、`modules/servlet/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*