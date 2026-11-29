# 批次报告：AZURE-01（azure 模块单批全模块收官批）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-azure @ f83e26e325de（5.2.x 分支 = 实际文档线，2026-11-30 锁定）｜ 会话：M4.4 会话 9

- 批次范围：AZURE-01 = 19 文件 + toc.yml（azureSdk 组/azureBlobStorage/azureCosmosClient/azureKeyVault/azureFunction 组/breaks/whatsNew 等），**非代码词 1606 / 总词 1636**，双指标单批全模块
- 段数：快照 131 段；**azure 模块进度 20/20 = 100%（20 current，0 skipped）——P3 第三模块收官**

## 批次过程

- 四件套全过：邻接 0（初稿自查）、占位符计数 19/19、restore 19/19 首轮全过、垃圾残留 0
- validate 首轮 20/20 全绿（零修正）；mark-current 20/20
- **credentials 8 个 === 凭证类型标题用「英文名（中文括注）」处理**（B25 Chrome Inspector 先例）：DefaultAzureCredential（默认 Azure 凭证）/EnvironmentCredential（环境凭证）/ClientCertificateCredential（客户端证书凭证）等
- 锚注入 2 处批内闭环：[[azureSdk]]（distributedConfiguration `<<azureSdk, 设置 Azure SDK>>`）+ [[routePrefix]]（breaks `<<routePrefix,…>>`）
- toc 键路径校验脚本首用（源 vs 译 YAML 键路径 diff 对齐）——首轮抓出 credentials/client 嵌套结构笔误后修正对齐
- 零新术语（凭证类型/Key Vault/Cosmos 等通用术语集覆盖）

## 上游笔误备案 ×2

1. routePrefix `{{PROTECTED_URL_0e6b1dd8}}[[Micronaut Launch]` URL 括注多一个 `[`（不平衡方括号）——保留结构原样
2. azureHttpFunctions dependency 行 `io.microaut.azure`（micronaut 拼写笔误）——dependency 行逐字节保留

## 收口验证

- **全站 38 页渲染 failureCount 0**；azure.html 悬空 #href 0 条；HTTP 200

## 本批产物

- zh/modules/azure/guide/ 20 文件（19 adoc + toc.yml）
- source/modules/azure/ 快照入库（20 条目，268K 图）
- 账本 manifests/azure.yml（ref 5.2.x，locked_at 2026-11-30；collect-commits 20/20）
- reports/inventory-azure.md、reports/sync-2026-11-30-f83e26e3.md
