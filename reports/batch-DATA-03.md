# 批次报告：DATA-03（data 第 3 批 4 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 2

- 批次范围：DATA-03 = 4 文件（shared/dataUpdates 下 upserts / deletes / timestamps / entityEvents），**非代码词 2861 / 总词 2763**（inventory 实测）
- 段数：本批 4 条目核销（账本段数 70+9+19+19=117 合计口径与账本聚合一致）；data 进度 **25/129**（missing 104）

## 批次过程

- protect 4 文件共 100 占位符（upserts 59 / deletes 11 / timestamps 14 / entityEvents 16）
- 初稿 grep `}}（` 自查零违规；restore 4/4 首轮全过；validate 4/4 首轮全绿零缺陷（DATA-02 修复经验前置生效：宏路径 reactive/entity 术语已在散文落出「响应式」「持久化」等对应词）
- upserts.adoc 为 data 全模块前 5 大文件（70 段 220 行，SQL 方言表 7 行占位符密集）

## 锚注入与引用债

- **首行注入 1 处**（批外目标引用预注入，防回溯债）：`[[upserts]]`——whatsNew.adoc（DATA-12）`<<upserts, Upsert>>` 将引用
- ~~原报告误记「预注入 2 处」~~：**`[[entityEvents]]` 实际漏注入**（r2entityEvents.adoc DATA-06 将引用），会话 6 阶段 1 渲染冒烟核对发现（id 缺失实测），已补注入译文首行并 restore→assemble→validate 全绿、渲染 id 闭环（修正记录，见 handoff 实测结论 25）
- 本批 4 文件自身无裸 xref、无显式锚定义；anchor-registry 无指向本批标题的条目
- data.html 悬空 href：19 → 维持 19（本批目标页未被 DATA-01 译文引用；预注入锚将在 DATA-06/12 引用页译出时闭环）

## 术语

- 零新术语；复用既有口径：乐观锁/悲观锁（data toc 既译：optimisticLocking→乐观锁）、自动填充（inserts.adoc 口径 auto-populated→自动填充）、仓库/标识/持久化
- upsert 保留英文不译（数据库业界通用操作名；首次出现处正文说明插入或更新语义），与 whatsNew 引用显示文本 `Upsert` 一致

## 核销

- --mark-current 4/4，data 模块进度 **25/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
