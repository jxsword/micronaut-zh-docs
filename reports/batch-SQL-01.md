# 批次报告：SQL-01（sql 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-sql @ 7b00646a（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7（sql+liquibase+flyway 组开工）

- 批次范围：SQL-01 = 29 文件 + toc.yml（jdbc/hibernate/jasync/jooq/jdbi/vertxmysqlclient/vertxpgclient 七组 + repository），**非代码词 2544 / 总词 2620**（inventory 实测），双指标 ≤3500/≤5500 单批放行
- 段数：本批 30 条目核销 242 段；**sql 模块进度 30/30 = 100%（单批全模块）**

## 批次过程

- protect 29 adoc + toc 共 30 文件（toc 0 占位符）
- 初稿自查三件套：邻接自查拦 2 处（`{{PROTECTED_CODE}}（` hibernate-inject-session 注入 an EntityManager（或…与（参见下文…，改写为逗号衔接）；占位符计数 30 文件全一致；restore 30/30 首轮全过
- validate 首轮拦 1 项 ③（toc.yml jooq-graalvm 标题「GraalVM 原生镜像」——glossary 通用术语 zh 值即保留英文「GraalVM native image」，core toc-python 同口径先例，改回保留英文）；复跑 30/30 全绿
- glossary 写回后复验仍全绿

## 锚注入与引用债

- **首行注入 1 处**：`[[jdbc]]`（jdbc.adoc——批内 hibernate.adoc 2 处 + jooq.adoc 1 处 + jdbi.adoc 1 处共 4 处 `<<jdbc,…>>` 裸 xref 的目标页，实测结论 13 路径）
- validate ⑤ 4 条「裸锚点未登记豁免」警告均为上述 jdbc 目标（sql 模块无 anchor-registry 条目，渲染层 href↔id 闭环由注入保证，实测结论 12/8 口径）
- 上游笔误保留备案：vertxmysqlclient/vertxpgclient-healthchecks.adoc 的 `<{{PROTECTED_URL…}}[Health 端点]` 不平衡 `<`（上游笔误语义等价保留，实测结论 12 同款）
- 上游 dependency 行笔误保留：hibernate.adoc 与 hibernate-reactive.adoc 的 `dependency:micronaut-data-tx-hibernate="io.micronaut.data"]`（缺 `[groupId=` 前缀，逐字节保留）

## 术语

- **glossary modules.sql 分节新建 +2**：data source→数据源（aliases: data sources/datasource）、SQL dialect→SQL 方言（aliases: dialect）
- 复用通用术语：类路径/响应式/内省/事件循环/限定符/bean 小写/GraalVM native image 保留英文（core 先例）
- CLI feature 译「特性」（data 组 r2dbcQuickStart 先例）；「Running queries」章节名保留英文

## 核销

- --mark-current 30/30（validate 显式确认全绿后核销——DATA-08 时序教训执行）
- 冻结窗口遵守：批次期间未运行 sync --apply
