# 模块批次切分报告：azure（https://github.com/micronaut-projects/micronaut-azure @f83e26e325de）

- 基线：https://github.com/micronaut-projects/micronaut-azure@f83e26e325de，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：20 条目，missing 20 / skipped 0
- 词数总计：非代码词 1606 / 总词 1636 / 总段 130（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 AZURE-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/azure/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 19 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| AZURE-01 | 19 | 1606 | 1636 |

## 逐批次文件清单

### AZURE-01（非代码词 1606 / 总词 1636）

`modules/azure/guide/introduction.adoc`、`modules/azure/guide/releaseHistory.adoc`、`modules/azure/guide/whatsNew.adoc`、`modules/azure/guide/breaks.adoc`、`modules/azure/guide/azureSdk.adoc`、`modules/azure/guide/azureSdk/credentials.adoc`、`modules/azure/guide/azureSdk/client.adoc`、`modules/azure/guide/azureFunction.adoc`、`modules/azure/guide/azureFunction/simpleAzureFunctions.adoc`、`modules/azure/guide/azureFunction/azureHttpFunctions.adoc`、`modules/azure/guide/azureFunction/azureHttpFunctions/routePrefix.adoc`、`modules/azure/guide/azureFunction/azureHttpFunctions/controllerMethodParameters.adoc`、`modules/azure/guide/azureKeyVault.adoc`、`modules/azure/guide/azureKeyVault/distributedConfiguration.adoc`、`modules/azure/guide/azureBlobStorage.adoc`、`modules/azure/guide/azureCosmosClient.adoc`、`modules/azure/guide/azureCosmosClient/azureCosmosClientConfiguration.adoc`、`modules/azure/guide/azureGuides.adoc`、`modules/azure/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*