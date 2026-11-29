# 模块批次切分报告：kubernetes（https://github.com/micronaut-projects/micronaut-kubernetes @d34187845bfd）

- 基线：https://github.com/micronaut-projects/micronaut-kubernetes@d34187845bfd，ref 9.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：22 条目，missing 22 / skipped 0
- 词数总计：非代码词 9764 / 总词 9993 / 总段 857（口径：保护后 wc -w 等价）
- 批次：3 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 KUBERNETES-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/kubernetes/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 21 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| KUBERNETES-01 | 8 | 3334 | 3411 |
| KUBERNETES-02 | 5 | 3413 | 3500 |
| KUBERNETES-03 | 8 | 3017 | 3082 |

## 逐批次文件清单

### KUBERNETES-01（非代码词 3334 / 总词 3411）

`modules/kubernetes/guide/introduction.adoc`、`modules/kubernetes/guide/whatsNew.adoc`、`modules/kubernetes/guide/releaseHistory.adoc`、`modules/kubernetes/guide/kubernetes-client.adoc`、`modules/kubernetes/guide/kubernetes-client/service-discovery.adoc`、`modules/kubernetes/guide/kubernetes-client/config-client.adoc`、`modules/kubernetes/guide/kubernetes-client/health-checks.adoc`、`modules/kubernetes/guide/kubernetes-client/kubernetes-informer.adoc`

### KUBERNETES-02（非代码词 3413 / 总词 3500）

`modules/kubernetes/guide/kubernetes-client/kubernetes-operator.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-service-discovery.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-config-client.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-health-checks.adoc`

### KUBERNETES-03（非代码词 3017 / 总词 3082）

`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-watcher.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-informer.adoc`、`modules/kubernetes/guide/kubernetes-client-openapi/kubernetes-client-openapi-operator.adoc`、`modules/kubernetes/guide/config-import.adoc`、`modules/kubernetes/guide/logging.adoc`、`modules/kubernetes/guide/breaking.adoc`、`modules/kubernetes/guide/kubernetesGuides.adoc`、`modules/kubernetes/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*