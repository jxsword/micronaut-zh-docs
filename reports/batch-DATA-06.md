# 批次报告：DATA-06（data 第 6 批 10 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-06 = 10 文件（dbc/jdbc 的 QuickStart+Configuration、dbc/r2dbc 主页及 5 子页、dbc/dbcRepositories 主页 + sqlInserts），**非代码词 3178 / 总词 3222**（inventory 实测）
- 段数：本批 10 条目核销 207 段；data 进度 **56/129**（missing 73）

## 批次过程

- protect 10 文件共 198 占位符；r2dbc 主页为 0 占位符纯导读页
- 初稿自查三件套：邻接零违规（首轮）、占位符计数全一致、restore 10/10 首轮全过
- validate 首轮拦 1 项 ⑦（r2transactionManagement L19「它能够 {{PROTECTED_URL}}[...]」URL 占位符紧跟 CJK 词——还原后「够https」缺空格；补空格后全绿）；复跑 10/10 全绿
- XREF 复合占位符 {{PROTECTED_XREF}}[Spring JdbcTemplate] 按实测结论 14 口径整体保留译显示文本（dbcRepositories L39，SEC-04 同款处置）

## 锚注入与引用债

- **首行注入 5 处**：`[[jdbcQuickStart]]`（dbcRepositories L1 + DATA-01 buildConfig L92/introduction L50 引用，消解悬空 1 条去重锚）+ `[[jdbcConfiguration]]`（批内 r2dbcQuickStart L82 引用）+ `[[r2dbc]]`（DATA-01 buildConfig L24 引用，消解悬空 1 条）+ `[[r2dbcQuickStart]]`（buildConfig L92 引用，消解悬空 1 条）+ `[[dbcRepositories]]`（toc 分组键同名页，预注入防 DATA-07+ 引用回溯债）
- 批内闭环：r2entityEvents L1 → `<<entityEvents>>`（DATA-03 已注入锚，渲染 id 闭环）
- 悬空 href：22 → 19（jdbc/dbc/r2dbc/r2dbcQuickStart 各 −1，其中 jdbc/dbc 为 DATA-01 旧债终态消解）

## 术语

- 零新术语；复用：方言（dialect，核心既译口径）/连接池/数据源/schema（保留）/脏检查/持久化上下文（glossary data 术语，jdbcQuickStart/sqlInserts 命中）
- 「状态（stateless）」译「无状态」；条件保存口径与 inserts.adoc 一致

## 核销

- --mark-current 10/10，data 模块进度 **56/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
