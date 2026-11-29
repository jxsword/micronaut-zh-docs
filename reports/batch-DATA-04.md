# 批次报告：DATA-04（data 第 4 批 10 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 2

- 批次范围：DATA-04 = 10 文件（dataUpdates/exceptions + shared/jakartaData + criteriaSpecifications 主页及 5 子页 + transactions 主页 + programmaticTransactions），**非代码词 3196 / 总词 3300**（inventory 实测）
- 段数：本批 10 条目核销 256 段；data 进度 **35/129**（missing 94）

## 批次过程

- protect 10 文件共 219 占位符
- **restore 首轮拦 1 处译丢段**：exceptions.adoc「异步与响应式仓库」整节（== Asynchronous and reactive repositories）初稿漏译，按占位符计数比对定位后补译——restore 10/10 复跑全过
- 初稿 grep `}}（` 自查拦 6 处邻接违规（exceptions 表格括注 ×3 + 列表项 `*（` ×2 + typeSafeJava `*编译期*（` ×1）——改写为破折号/重排后清零（SEC-03 先例：初稿 grep 自查有效）
- validate 首轮 2 项 ③ 真缺陷修复：criteriaExecuteUpdate/ExecuteDelete 的 `api:data.repository.*[]` 宏路径 repository 触发（实测结论 19 口径：散文「仓库接口」落词兜底）；复跑 10/10 全绿

## 锚注入与引用债

- **首行注入 5 处**（批内目标，实测结论 13 路径）：`[[transactions]]` / `[[criteriaSpecifications]]`（消解 DATA-01 shared.adoc 悬空 2 条）+ `[[jakartaData]]` / `[[typeSafeJava]]`（批内 exceptions L45、criteriaSpecifications L20 引用）+ `[[criteriaExecuteQuery]]`（批内 criteriaExecuteDelete L7 引用）
- **节级锚注入 1 处**：jakartaData 译文 `== 分页` 标题前注入 `[[_pagination]]`——本页 Limiting results 节 `<<_pagination, 分页>>` 自页内引用闭环（官方站 data-_pagination 实测存在，我方裸锚自闭环口径，实测结论 21）
- **回溯补注入 1 处**（B16/SEC-02/SEC-04 先例第 4 次复用）：`[[validation]]` → zh/modules/data/guide/shared/validation.adoc（DATA-01 已译页，本批 exceptions L37 `<<validation, 校验>>` 引用触发）
- 批外未译目标维持注入债：dbcCriteriaSpecifications（DATA-07）/mongoCriteriaSpecifications（DATA-11）/azureCosmosCriteriaSpecifications（DATA-12）/spring（DATA-12）/optimisticLocking（DATA-07）
- data.html 悬空 href：19 → 17（本批消解 2 条：transactions/criteriaSpecifications）

## 术语

- 零新术语；specification 保留英文（Criteria API 语境 API 名词，首现处正文括注「规约」）；复用：仓库/事务/持久化上下文/乐观锁（toc 既译口径）/游标（cursor）
- 静态元模型（static metamodel）首现括注；AoT 首现括注「预先编译（AoT）」

## 核销

- --mark-current 10/10，data 模块进度 **35/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
