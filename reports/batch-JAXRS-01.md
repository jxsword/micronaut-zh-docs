# 批次报告：JAXRS-01（jaxrs 模块首批 + 收官批，单批全模块）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-jaxrs @ ecc67c3e（**5.2.x 分支 = 默认分支**；2026-11-30 锁定）｜ 会话：M4.3 会话 8

- 批次范围：JAXRS-01 = 8 文件 + toc.yml（全量 7 键译出核销），**非代码词 960 / 总词 950**（inventory 实测），双指标单批放行
- 段数：快照 77 段；**jaxrs 模块进度 9/9 = 100%（单批全模块）**

## 批次过程

- 四件套自查 0 缺陷；validate 首轮 9/9 全绿；restore 9/9 首轮全过；mark-current 前显式确认全绿
- supportedApi.adoc 未入 toc（inventory 8 文件含之）——按目录序随批译出，渲染按未入 toc 片段口径处理
- container 与 supportedApi 共享同一注解映射大表（15 行 JAX-RS→Micronaut 注解对照），双文件分别译出核销
- breaks 标题「Micronaut JAX-RS 4」按 DATA-12 口径加「版本」后缀；XREF 全为 jakarta javadoc 外链（显示文本保留 API 名）
- 零新术语

## 本批产物

- zh/modules/jaxrs/guide/ 9 文件（8 adoc + toc.yml）
- source/modules/jaxrs/ 快照入库（9 条目，0 图）
- 账本 manifests/jaxrs.yml（ref 5.2.x，locked_at 2026-11-30）
- reports/inventory-jaxrs.md、reports/sync-2026-11-30-ecc67c3e.md
