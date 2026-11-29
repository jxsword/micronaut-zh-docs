# 模块批次切分报告：sql（https://github.com/micronaut-projects/micronaut-sql @7b00646aae58）

- 基线：https://github.com/micronaut-projects/micronaut-sql@7b00646aae58，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：30 条目，missing 30 / skipped 0
- 词数总计：非代码词 2544 / 总词 2620 / 总段 241（口径：保护后 wc -w 等价）
- 批次：1 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 SQL-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/sql/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 29 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| SQL-01 | 29 | 2544 | 2620 |

## 逐批次文件清单

### SQL-01（非代码词 2544 / 总词 2620）

`modules/sql/guide/introduction.adoc`、`modules/sql/guide/releaseHistory.adoc`、`modules/sql/guide/jdbc.adoc`、`modules/sql/guide/jdbc/jdbc-connection-pools.adoc`、`modules/sql/guide/jdbc/jdbc-multiple-datasources.adoc`、`modules/sql/guide/jdbc/jdbc-healthchecks.adoc`、`modules/sql/guide/hibernate.adoc`、`modules/sql/guide/hibernate/hibernate-disable.adoc`、`modules/sql/guide/hibernate/hibernate-inject-session.adoc`、`modules/sql/guide/hibernate/hibernate-customizing.adoc`、`modules/sql/guide/hibernate/hibernate-entity-scan.adoc`、`modules/sql/guide/hibernate/hibernate-reactive.adoc`、`modules/sql/guide/hibernate/hibernate-proxies.adoc`、`modules/sql/guide/hibernate/hibernate-lazy-initialization.adoc`、`modules/sql/guide/jasync.adoc`、`modules/sql/guide/jasync/jasync-client.adoc`、`modules/sql/guide/jasync/jasync-healthchecks.adoc`、`modules/sql/guide/jooq.adoc`、`modules/sql/guide/jooq/jooq-dialect.adoc`、`modules/sql/guide/jooq/jooq-provider-beans.adoc`、`modules/sql/guide/jooq/jooq-jsonb.adoc`、`modules/sql/guide/jooq/jooq-graalvm.adoc`、`modules/sql/guide/jdbi.adoc`、`modules/sql/guide/jdbi/jdbi-provider-beans.adoc`、`modules/sql/guide/vertxmysqlclient.adoc`、`modules/sql/guide/vertxmysqlclient/vertxmysqlclient-healthchecks.adoc`、`modules/sql/guide/vertxpgclient.adoc`、`modules/sql/guide/vertxpgclient/vertxpgclient-healthchecks.adoc`、`modules/sql/guide/repository.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*