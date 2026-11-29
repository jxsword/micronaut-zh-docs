# 批次报告：DATA-02（data 第 2 批 11 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 2

- 批次范围：DATA-02 = 11 文件（shared/querying 下 paginationHttp / ordering / projections / dto / explicitQueries / whereAnnotation / async / reactive + shared/dataUpdates + dataUpdates/{inserts,updates}），**非代码词 2334 / 总词 2317**（inventory 实测）
- 段数：本批 11 条目核销（data 账本 129 条目，累计 21 current）

## 批次过程

- protect 11 文件共 155 占位符（directive 4 / tabledelim 2 处型 / cellsep 密集 ×2 表 / codeblock 2）
- 初稿 grep `}}（` 自查零违规；restore 11/11 首轮全过（URL 占位符显示文本保留完整，实测结论 14 口径无触发）
- validate 首轮拦 2 项真缺陷并修复：
  1. paginationHttp ③ `classpath → 类路径`（译文首句直用英文词）——通用术语表必译项
  2. inserts ③ `reactive → 响应式`（触发源为 `api:data.repository.reactive.*[]` 宏路径属性文本，实测结论 19 口径：散文落术语兜底——介绍句补述「涵盖同步、异步与响应式接口」）
- 修复后 11/11 全绿（重跑 restore→assemble→validate）

## 锚注入与引用债

- **首行注入 3 处**（批内目标，实测结论 13 路径）：`[[paginationHttp]]` / `[[explicitQueries]]` / `[[dataUpdates]]`——消解 DATA-01 悬空 href 3 条（pagination.adoc→paginationHttp/explicitQueries、shared.adoc+querying.adoc→dataUpdates）
- 批内 4 处引用：repositories / criteria 目标锚 DATA-01 已注入（闭环既有）；dbcExplicitQueriesPagination ×2（paginationHttp L59、explicitQueries L13）目标在 DATA-07，注入债维持
- 本批文件内无显式 `[[id]]` 定义、无标题级（点号）xref；anchor-registry 无指向本批标题的条目
- data.html 悬空 href：22 → 19（本批消解 3 条；剩余 19 条随 DATA-03…13 消解）

## 术语

- 本批零新术语：45 术语（通用 + modules 30）全部覆盖；「DTO 投影 / 软删除 / 批量更新 / 条件保存」等按 core 既译与字面译法处理，无跨批次复用争议词
- 复用既有 data 术语：repository→仓库（含内置仓库接口）、criteria→条件（显示文本口径与 DATA-01 shared/querying 译文一致）

## 核销

- --mark-current 11/11，data 模块进度 **21/129**（missing 108）
- 冻结窗口遵守：批次期间未运行 sync --apply
