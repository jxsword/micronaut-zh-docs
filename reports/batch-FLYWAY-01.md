# 批次报告：FLYWAY-01（flyway 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-flyway @ 5eec8522（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7（sql+liquibase+flyway 组）

- 批次范围：FLYWAY-01 = 10 文件 + toc.yml（introduction/releaseHistory/configuration 组 jpa+gorm+additionalConfig/graalvm/events/endpoint/repository），**非代码词 665 / 总词 688**（inventory 实测），双指标单批放行
- 段数：本批 10 条目核销 72 段；**flyway 模块进度 11 条目全处置（10 current + 1 skipped）= 100%（单批全模块）**
- 0 字节壳：`configuration.adoc`（纯分组键，toc 组 title「配置」随 toc.yml 译出，与 data 组 dbc 分组键同款）

## 批次过程

- protect 10 adoc + toc；additionalConfig.adoc 内含 1 个 DIRECTIVE 占位符（配置选项表指令，整体保留）
- 初稿自查三件套：邻接零违规、URL 占位符前 CJK 紧贴零违规、占位符计数 10 文件全一致；restore 10/10 首轮全过
- validate 首轮 10/10 全绿零错误（45 术语 = 通用集，模块作用域隔离）

## 术语与口径

- migration→迁移、内置端点（Built-in endpoints 显示文本译出）、Configuring a JDBC DataSource→「配置 JDBC 数据源」（显示文本译出，指向 core 官方站原样保留）
- SchemaCleanedEvent/MigrationFinishedEvent 为 API 名保留英文（XREF 显示文本）
- 零新术语

## 核销

- --mark-current 10/10（validate 显式确认全绿后核销）
- 冻结窗口遵守：批次期间未运行 sync --apply
