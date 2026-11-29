# 批次报告：NEO4J-01（neo4j 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-neo4j @ 94d22b79（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7（mongodb+redis+neo4j+cassandra 组）

- 批次范围：NEO4J-01 = 7 文件 + toc.yml（introduction/releaseHistory/setup/config/testing/version-matrix/repository），**非代码词 410 / 总词 420**（inventory 实测），双指标单批放行
- 段数：本批 8 条目核销 43 段；**neo4j 模块进度 8/8 = 100%（单批全模块）**

## 批次过程

- 初稿自查三件套全绿（含垃圾 `{{` 残留检查）；restore 8/8 首轮全过；validate 首轮 8/8 全绿零错误
- 特殊结构备案：setup.adoc 与 version-matrix.adoc 的 dependency 行内嵌 ATTRREF 占位符（`version="{{PROTECTED_ATTRREF_afccb3e6}}"`），整体保留

## 术语与口径

- 复用：类路径、bean 小写；Neo4j Bolt/test harness/ephemeral/BOM 保留英文（产品名与专有配置名）；SessionExpiredEvent 类 API 名保留
- 零新术语

## 核销

- --mark-current 8/8（validate 显式确认全绿后核销）
- 冻结窗口遵守：批次期间未运行 sync --apply
