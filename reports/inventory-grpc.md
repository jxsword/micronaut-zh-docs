# 模块批次切分报告：grpc（https://github.com/micronaut-projects/micronaut-grpc @e600357b693e）

- 基线：https://github.com/micronaut-projects/micronaut-grpc@e600357b693e，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：14 条目，missing 14 / skipped 0
- 词数总计：非代码词 4867 / 总词 4978 / 总段 426（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 GRPC-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/grpc/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 13 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| GRPC-01 | 7 | 3490 | 3586 |
| GRPC-02 | 6 | 1377 | 1392 |

## 逐批次文件清单

### GRPC-01（非代码词 3490 / 总词 3586）

`modules/grpc/guide/introduction.adoc`、`modules/grpc/guide/releaseHistory.adoc`、`modules/grpc/guide/gettingStarted.adoc`、`modules/grpc/guide/server.adoc`、`modules/grpc/guide/serverSecurity.adoc`、`modules/grpc/guide/client.adoc`、`modules/grpc/guide/serviceDiscovery.adoc`

### GRPC-02（非代码词 1377 / 总词 1392）

`modules/grpc/guide/tracing.adoc`、`modules/grpc/guide/protocolBuffers.adoc`、`modules/grpc/guide/protocolBuffersJsonSupport.adoc`、`modules/grpc/guide/restTranscoding.adoc`、`modules/grpc/guide/grpcWeb.adoc`、`modules/grpc/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*