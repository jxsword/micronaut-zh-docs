# 批次报告：OPENAPI-02（openapi 模块收官批，14 文件，全模块 100%）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-openapi @ e94c9c13（5.2.x，2026-11-29 锁定）｜ 会话：M4.3 会话 8

- 批次范围：OPENAPI-02 = 14 文件（openApiViews 组 redoc/rapidoc/rapipdf、convertToAdoc、versionsAndGroups 组、serverContext 组、repository、breaks），**非代码词 1435 / 总词 1460**（inventory 实测）
- 段数：本批 14 条目核销；**openapi 模块进度 59/59 = 100%（两批收官）**

## 批次过程

- 四件套自查拦 2 处真缺陷：convertToAdoc 邻接 `{{PROTECTED_CODE_60c653fe}}（`（改写「，位于类路径（classpath）中」）；rapidoc 生成期损坏 1 次（CELLSEP 错 hash ×2 / 杂质 CJK / TABLEDELIM 尾部损坏 / 残留未译英文句——整文件重写后全净，实测结论 28 模式再现）
- validate 首轮 13/14 全绿，breaks ④ 拦「Micronaut OpenAPI 4.0.0」标题未译——按 DATA-12 口径加「版本」后缀修复（core breaks 纯版本号标题不触发，含英文词标题触发，口径闭环）
- restore 14/14 首轮全过；mark-current 前显式确认 validate 全绿
- **[[versionsAndGroups]] 预注入落位**（versionsAndGroups-translated.txt 首行，消解 OPENAPI-01 批外注入债 1 条）
- **模块内页级 xref 规范化 1 处**（COHERENCE-01 messagingWithTopics 先例）：openapigroup 的 `xref:../versionsAndGroups.adoc[版本与分组]` 在单页站渲染为相对页面链接会 404，zh 侧规范化为 `<<versionsAndGroups, 版本与分组>>`，渲染 href="#versionsAndGroups" ↔ id 闭环；validate ⑤ 裸锚豁免警告分支（预期）

## 术语

- 零新术语；复用：类路径/序列化器/破坏性变更/编译期

## 上游笔误备案

- rapidoc 表格 15 行尾随裸 `|`（空描述单元格无 CELLSEP 保护）——逐字节保留
- rapipdf 描述 `rapdipdf-min.js`（上游 rapipdf 拼写笔误）——保留原样

## openapi 收口验证

- 渲染 openapi.html failureCount 0（57 片段全渲染，1 图镜像入站）；悬空 #href 0；versionsAndGroups/swaggerAnnotations/propertiesFileConfiguration 三锚 href↔id 全闭环；页面相对链接仅 module-bar 导航；HTTP 200（127.0.0.1:8321 实测）
- progress：openapi 59 条目 100.0%

## 本批产物

- zh/modules/openapi/guide/ 14 文件更新（openapi 全模块 59 文件齐）
- 账本 manifests/openapi.yml：59/59 = 45（批 1）+ 14（批 2）全 current
- reports/batch-OPENAPI-02.md
