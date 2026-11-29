# 批次报告：DATA-05（data 第 5 批 11 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-05 = 11 文件（transactions/transactionalEvents + oracleTransactions 主页及 3 子页 + kotlinCriteria + multitenancy 3 模式页 + dbc 主页 + dbc/jdbc 导读页），**非代码词 2928 / 总词 2947**（inventory 实测）
- 段数：本批 11 条目核销 143 段；data 进度 **46/129**（missing 83）

## 批次过程

- protect 11 文件共 135 占位符；dbc/jdbc 与 oracleTransactions 主页为 0 占位符纯导读页（实测结论 2 口径先 cat 确认）
- 初稿自查三件套（实测结论 23）：邻接 grep 零违规；**占位符计数比对拦 1 处生成期丢段**（recoverableTransactions 漏译 == Usage Constraints 起五大节——与 DATA-04 exceptions 同型，自查工具连续第二批生效）；修复后占位符全部一致
- restore 11/11 首轮全过；validate 首轮 1 项 ③（kotlinCriteria 宏路径 repository 触发，实测结论 19 散文落「仓库接口」）；复跑 11/11 全绿
- 会话插曲：本批中途按用户新全局约定（DR-008）同步了 4 个约定文件（另见 decision_log DR-008），批次流程未中断

## 锚注入与引用债

- **首行注入 5 处**：`[[dbc]]` / `[[jdbc]]`（消解 DATA-01 introduction/buildConfig 已译页引用，悬空 2 条闭环）+ `[[transactionPriority]]` / `[[recoverableTransactions]]` / `[[sessionlessTransactions]]`（whatsNew DATA-12 将引用，预注入防回溯债）
- **回溯补注入 2 处**（先例第 5/6 次）：`[[projections]]` / `[[dto]]` → DATA-02 已译页（本批 dbc.adoc L3 引用触发），zh 与 -translated.txt 双侧同步（re-assemble 幂等，实测结论 13）
- 批外未译目标维持注入债：optimisticLocking（DATA-07）
- data.html 悬空 href：22 → 19（消解 jdbc/dbc 2 条 + 悬空清单内 shared 已闭环 1 条去重修正口径——精确数以渲染后核对为准）

## 术语

- 零新术语；复用：延迟加载/脏检查/持久化上下文（glossary data 术语，dbc.adoc ORM 概念清单全部命中必译口径）、判别器多租户/无会话事务（sessionless，字面口径）、事务优先级
- Oracle 特性组术语沿用 core 既译：逻辑事务标识符（LTXID）/事务守卫（Transaction Guard 保留英文）/幂等

## 核销

- --mark-current 11/11，data 模块进度 **46/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
