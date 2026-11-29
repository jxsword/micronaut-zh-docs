# 批次报告：DATA-11（data 第 11 批 17 文件，data 最大批次）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-11 = 17 文件（mongo 组 16 页 + azureCosmos 主页），**非代码词 3447 / 总词 3486**（inventory 实测）
- 段数：本批 17 条目核销 192 段；data 进度 **110/129**（missing 19）

## 批次过程

- protect 17 文件共 205 占位符
- 初稿自查三件套：邻接零违规、占位符计数全一致、restore 17/17 首轮全过（最大批次零返工）
- validate 首轮拦 2 项：
  1. mongoCriteriaSpecifications ③ reactive→响应式——**真缺陷**（译文「async、reactive 与 coroutine」漏译），改「异步、响应式与协程」
  2. mongoNaming ③ factory→工厂——**匹配器子串误报实证**（源词 satisfactory ⊃ factory，散文无 factory 语义）
- **基建修复（随本批实测）**：validate ③ check_terms 的 en 匹配由纯子串 `en in src_prose` 改为词边界 `re.search(rf"\b{en}\b", src_prose)`（DATA-11 实测缺陷，py_compile + pytest validate/term 32 用例全绿冒烟 + 4 个既有批次文件复验无回归——修复后 mongoNaming 零虚构过闸）
- 复跑 17/17 全绿

## 锚注入与引用债

- **首行注入 8 锚**：`[[mongoQuickStart]]`（buildConfig L92 悬空消解）+ `[[mongoRepositories]]` / `[[mongoAssociationMapping]]` / `[[mongoJoinQueries]]` / `[[mongoCriteriaSpecifications]]` / `[[mongoAttributeConverter]]` / `[[mongoOptimisticLocking]]`（DATA-10 mongo.adoc 已译页 6 处引用的消解）+ `[[azureCosmos]]`（buildConfig L53 悬空消解）
- 批内闭环：mongoRepositories/mongoMapping → mongoQuickStart（本批注入 ✓）；mongoCriteriaSpecifications → criteriaSpecifications/otherRepositoryVariations（DATA-04 ✓）/mongoRepositories（本批 ✓）
- 批外未译目标维持注入债：azureCosmosRepositories/azureCosmosAttributeConverter/azureCosmosOptimisticLocking/azureCosmosSpecifics（azureCosmos.adoc 引用，DATA-12 消解）
- 悬空 href：12 → 5（mongoQuickStart/mongo 各 −1 计口径以渲染后核对为准——本批消解 buildConfig 悬空 2 条 mongoQuickStart/azureCosmos + mongo.adoc 新引用 6 处在 DATA-11 内闭环）

## 术语

- 零新术语；MongoDB 组：集合（collection，对齐 SQL 组的表）/属性（attribute）/聚合管道（pipeline 首现括注）/排序规则（collation 首现括注）/查找（lookup，$lookup 保留）/ ObjectId / BSON 保留
- 复用：乐观锁/属性转换器/条件保存/无状态/脏检查（mongoInsertsAndUpdates 与 sqlInserts 同文异模块口径一致）

## 核销

- --mark-current 17/17，data 模块进度 **110/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
