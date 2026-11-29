# 批次报告：OPENAPI-01（openapi 模块首批，44 文件 + toc.yml）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-openapi @ e94c9c13（**5.2.x 分支**，默认分支 8.0.x；2026-11-29 锁定）｜ 会话：M4.3 会话 8（P2 API 与集成开工，openapi★ 先行）

- 批次范围：OPENAPI-01 = 44 文件 + toc.yml（全量 57 键译出核销；introduction/gettingStarted/配置 4 页/controllers/swaggerAnnotations 组/endpoints 组/micronautOpenApiAnnotations 组/mergingSchemas/openApiViews 组至 swaggerui/oauth2），**非代码词 3379 / 总词 3492**（inventory 实测）
- 段数：快照全模块 395 段；本批 45 条目核销
- toc.yml 导航 57 键全量译出（API 名 '@OpenAPIGroup' 等 7 项保留英文）

## 批次过程

- 四件套自查（邻接 grep + 占位符计数比对 + 垃圾 `{{` 残留 + restore 兜底）：45 文件 0 缺陷，首轮全过
- validate 首轮 **45/45 全绿零修正**（⑤ 豁免警告 2 条均为批内目标裸锚的预期中间态：swaggerAnnotations / propertiesFileConfiguration）
- restore 45/45 首轮全过；mark-current 前**显式确认 validate PASSED**（JMS-01 时序教训执行到位）
- 锚注入（译文首行路径，实测结论 13）：[[swaggerAnnotations]]（introduction 的 `<<swaggerAnnotations, Swagger 注解>>` 批内目标）+ [[propertiesFileConfiguration]]（micronautendpoints 与 viewsGenerationWithPropertiesFile 两处 `<<propertiesFileConfiguration,…>>` 批内目标）——zh 落位 grep 核验通过
- **批外预注入债 1 条**：openapigroup 的 `xref:../versionsAndGroups.adoc[版本与分组]`（目标页在 OPENAPI-02）——OPENAPI-02 开工时在 versionsAndGroups 译文首行注入 [[versionsAndGroups]] 闭环

## 术语

- 零新术语；③ 必译术语命中处置：classpath→编译类路径 ×3 文件（gettingStarted/swaggerAnnotations/micronautOpenApiAnnotations）、availableOptions 类路径路径前缀、meta annotation→元注解（schemasAndMetaAnnotations）、configuration properties→配置属性（viewsGenerationWithPropertiesFile）；bean 小写口径贯穿

## 上游笔误/结构备案

- availableOptions 分组行（b64ba17e）描述文本与示例不符（正文写 schema 自定义实现、示例实为 group 配置）——按原文直译保留
- availableOptions 最后一组 description 与 schema 行重复（上游复制粘贴残留）——原文直译
- swaggerui 尾行 `+{{PROTECTED_URL_22fd5c3a}}` 硬断行标记保留原样
- gettingStarted "to to compile classpath" 双 to 笔误——译文语义修正
- micronautOpenApiAnnotations 开篇 6 个 api: 宏的括号包裹残缺（`(` 有 `)` 错位）——译文改为完整列举句式，api 宏逐字节保留

## 本批产物

- zh/modules/openapi/guide/ 45 文件（44 adoc + toc.yml）
- source/modules/openapi/ 快照 59 条目入库（58 adoc + toc，镜像 1 图片）
- 账本 manifests/openapi.yml（ref 5.2.x，locked_at 2026-11-29，45 current / 14 missing 余 OPENAPI-02）
- reports/inventory-openapi.md（2 批切分）、reports/sync-2026-11-29-e94c9c13.md
