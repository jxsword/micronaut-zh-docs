# 批次报告：DATA-12（data 第 12 批 13 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-12 = 13 文件（azureCosmos 组 7 页 + howItWorks / graal / spring / dataGuides / releaseNotes / whatsNew），**非代码词 2923 / 总词 2943**（inventory 实测）
- 段数：本批 13 条目核销 166 段；data 进度 **123/129**（missing 6，仅剩 DATA-13）

## 批次过程

- protect 13 文件共 120 占位符；graal 0 占位符纯列表页
- 初稿自查三件套：占位符计数全一致；邻接 grep 拦 1 处（spring「{{PROTECTED_CODE}}（Hibernate 用）」——破折号改写）；restore 13/13 首轮全过
- validate 首轮拦 2 类：
  1. ③ nullability annotations→可空性注解（真缺陷——首译「可空性（nullability）注解」被括注分隔不满足连续子串，改「可空性注解（nullability annotations）」）
  2. ④ 版本标题未译 ×15（「Micronaut Data 5.2」等纯版本号标题，⑤ 判定 ≥2 英文词且未改动）——统一加「版本」后缀（忠实且过检；VALID-01 版本标题口径的 whatsNew 变体）
- 复跑 13/13 全绿；whatsNew 为版本历史长表（16 个版本节，31 占位符）

## 锚注入与引用债

- **首行注入 11 处**：`[[howItWorks]]` / `[[spring]]`（悬空清单终态消解——spring 消解 DATA-04 transactions.adoc 引用）+ `[[whatsNew]]` / `[[releaseNotes]]`（悬空清单消解）+ `[[azureCosmosQuickStart]]`（buildConfig L92 悬空消解）+ `[[azureCosmosConfiguration]]` / `[[azureCosmosRepositories]]` / `[[azureCosmosSpecifics]]` / `[[azureCosmosAttributeConverter]]` / `[[azureCosmosOptimisticLocking]]`（azureCosmos.adoc DATA-11 引用 5 处闭环）
- 批内闭环：azureCosmosQuickStart→Configuration（本批 ✓）；azureCosmosSpecifics→Configuration（本批 ✓）；azureCosmosRepositories/Specifics→QuickStart（本批 ✓）
- whatsNew 的 13 处 xref 引用全部指向已注入锚页（upserts/sqlOracleBoolean/sqlReservable/recoverableTransactions/sessionlessTransactions/sqlGeospatial/optimisticLocking/breaks*/jakartaData/sqlVectorType/transactionPriority/hibernateProcedures/dbcProcedures/mongo/dbcAttributeConverter——breaks 为 DATA-13 目标，本批后仅剩该页）× 注：breaks 引用（whatsNew L16/L26）在 DATA-13 译出后闭环

## 术语

- 零新术语；版本史条目按字面直译；复用：破坏性变更（VALID-01 口径）/乐观锁/事务优先级/无会话事务/无锁预留列

## 核销

- --mark-current 13/13，data 模块进度 **123/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
