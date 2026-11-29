# 批次报告：LIQUIBASE-01（liquibase 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-liquibase @ 4c9bfe13（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7（sql+liquibase+flyway 组）

- 批次范围：LIQUIBASE-01 = 7 文件 + toc.yml（introduction/releaseHistory/configuration/gorm/graalvm/endpoint/repository），**非代码词 618 / 总词 645**（inventory 实测），双指标单批放行
- 段数：本批 8 条目核销 79 段；**liquibase 模块进度 8/8 = 100%（单批全模块）**

## 批次过程

- protect 7 adoc + toc；configuration.adoc 内含 1 个 DIRECTIVE 占位符（配置选项表指令，整体保留）
- 初稿自查三件套：邻接零违规、URL 占位符前 CJK 紧贴零违规、占位符计数 8 文件全一致；restore 8/8 首轮全过
- validate 首轮 8/8 全绿零错误（45 术语 = 通用集——sql 分节 2 条未被带入 liquibase 扫描集，模块作用域隔离实测生效，B22 教训口径）

## 术语与口径

- **changelog 保留英文不译**（Liquibase 领域名词，业界通用，DATA-03 upsert 先例同口径）；migration→迁移、内置端点（Built-in endpoints 显示文本译出）
- data source→数据源（sql 分节同译名，但 liquibase 扫描集不含 sql 术语，属自然对齐非 ③ 约束）
- 零新术语

## 核销

- --mark-current 8/8（validate 显式确认全绿后核销）
- 冻结窗口遵守：批次期间未运行 sync --apply
