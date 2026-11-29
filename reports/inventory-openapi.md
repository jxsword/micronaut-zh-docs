# 模块批次切分报告：openapi（https://github.com/micronaut-projects/micronaut-openapi @e94c9c13a112）

- 基线：https://github.com/micronaut-projects/micronaut-openapi@e94c9c13a112，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：59 条目，missing 59 / skipped 0
- 词数总计：非代码词 4814 / 总词 4952 / 总段 394（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 OPENAPI-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/openapi/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 57 个文件，未入 toc 的 include 片段 1 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| OPENAPI-01 | 44 | 3379 | 3492 |
| OPENAPI-02 | 14 | 1435 | 1460 |

## 逐批次文件清单

### OPENAPI-01（非代码词 3379 / 总词 3492）

`modules/openapi/guide/introduction.adoc`、`modules/openapi/guide/releaseHistory.adoc`、`modules/openapi/guide/cli.adoc`、`modules/openapi/guide/gettingStarted.adoc`、`modules/openapi/guide/openApiDefinition.adoc`、`modules/openapi/guide/configuration.adoc`、`modules/openapi/guide/configuration/propertiesFileConfiguration.adoc`、`modules/openapi/guide/configuration/systemPropertyConfiguration.adoc`、`modules/openapi/guide/configuration/applicationConfiguration.adoc`、`modules/openapi/guide/configuration/availableOptions.adoc`、`modules/openapi/guide/exposingSwaggerOutput.adoc`、`modules/openapi/guide/controllers.adoc`、`modules/openapi/guide/namingstrategy.adoc`、`modules/openapi/guide/customSerializers.adoc`、`modules/openapi/guide/schemaDecorators.adoc`、`modules/openapi/guide/kotlin.adoc`、`modules/openapi/guide/swaggerAnnotations.adoc`、`modules/openapi/guide/swaggerAnnotations/schemasAndPojos.adoc`、`modules/openapi/guide/swaggerAnnotations/schemasAndMetaAnnotations.adoc`、`modules/openapi/guide/swaggerAnnotations/schemasAndGenerics.adoc`、`modules/openapi/guide/swaggerAnnotations/schemasNaming.adoc`、`modules/openapi/guide/swaggerAnnotations/schemasAnnotationResolution.adoc`、`modules/openapi/guide/endpoints.adoc`、`modules/openapi/guide/endpoints/enableendpoints.adoc`、`modules/openapi/guide/endpoints/endpointstags.adoc`、`modules/openapi/guide/endpoints/micronautendpoints.adoc`、`modules/openapi/guide/endpoints/endpointservers.adoc`、`modules/openapi/guide/endpoints/endpointssecurityrequirements.adoc`、`modules/openapi/guide/endpoints/endpointspath.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapidecorator.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapigroup.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapigroupinfo.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapiinclude.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapimanagement.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/openapisecurity.adoc`、`modules/openapi/guide/micronautOpenApiAnnotations/accessorsStyle.adoc`、`modules/openapi/guide/mergingSchemas.adoc`、`modules/openapi/guide/openApiViews.adoc`、`modules/openapi/guide/openApiViews/mappingPath.adoc`、`modules/openapi/guide/openApiViews/viewsGenerationWithPropertiesFile.adoc`、`modules/openapi/guide/openApiViews/viewsGenerationWithSystemProperties.adoc`、`modules/openapi/guide/openApiViews/swaggerui.adoc`、`modules/openapi/guide/openApiViews/swaggerui/oauth2.adoc`

### OPENAPI-02（非代码词 1435 / 总词 1460）

`modules/openapi/guide/openApiViews/redoc.adoc`、`modules/openapi/guide/openApiViews/rapidoc.adoc`、`modules/openapi/guide/openApiViews/rapipdf.adoc`、`modules/openapi/guide/convertToAdoc.adoc`、`modules/openapi/guide/versionsAndGroups.adoc`、`modules/openapi/guide/versionsAndGroups/versions.adoc`、`modules/openapi/guide/versionsAndGroups/groups.adoc`、`modules/openapi/guide/serverContext.adoc`、`modules/openapi/guide/serverContext/compileResolution.adoc`、`modules/openapi/guide/serverContext/serverFilter.adoc`、`modules/openapi/guide/serverContext/urlParameter.adoc`、`modules/openapi/guide/repository.adoc`、`modules/openapi/guide/breaks.adoc`、`modules/openapi/guide/versionsAndGroups/include.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*