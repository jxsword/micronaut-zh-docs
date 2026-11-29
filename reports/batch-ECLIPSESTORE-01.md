# 批次报告：ECLIPSESTORE-01（eclipsestore 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-eclipsestore @ a968c09a（**2.1.x 分支**——官方徽标 v2.1.0 反向判定，坑位 30；2026-11-29 锁定）｜ 会话：M4.2 会话 7 续（coherence+eclipsestore 组）

- 批次范围：ECLIPSESTORE-01 = 26 文件 + toc.yml（introduction/releaseHistory/breaks/dependency/configuration/rootInstance/annotations/storage×3/storageTargets×6/cache×3/metrics/health/rest×4/repository），**非代码词 1736 / 总词 1781**（inventory 实测），双指标单批放行
- 段数：本批 27 条目核销 163 段；**eclipsestore 模块进度 27/27 = 100%（单批全模块）**

## 批次过程

- 自查四件套拦 1 处 ⑦：restGui URL 占位符前 CJK 紧贴（「说明{{URL}}」——DATA-06 口径，改「见 {{URL}}[此链接]」）
- restore 27/27 首轮全过；validate 首轮拦 1 项（同上）修复后 27/27 全绿
- 特殊结构备案：annotations.adoc 表格单元格为 ann:eclipsestore.annotations.*[] 宏（逐字保留）；storageTargets.adoc 首行为 .{{URL}} 块标题（URL 即标题文本，无显示文本可译）；storage/rest 组多处 source::include 指令占位符整体保留

## 锚注入与注入债

- **首行注入 1 处**：`[[annotations]]`（storage/storageWithStore 的 `<<annotations,…>>` ×3 批内目标页）
- 无跨批注入债（单批全模块，全部批内闭环）

## 术语

- 零新术语；复用：破坏性变更（VALID-01 口径）、名称 bean 限定符（qualifier 语境）、缓存抽象/存储目标/根实例；EclipseStore/Storage Manager/AFS/POF/Serdeable/DynamoDbClient/BlobServiceClient 等产品与 API 名保留英文
