# 模块批次切分报告：data（https://github.com/micronaut-projects/micronaut-data @45963d429928）

- 基线：https://github.com/micronaut-projects/micronaut-data@45963d429928，ref 5.2.x，快照 2026-11-29（locked_at 2026-11-29）
- 账本：129 条目，missing 129 / skipped 0
- 词数总计：非代码词 38100 / 总词 38062 / 总段 2120（口径：保护后 wc -w 等价）
- 批次：13 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 DATA-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/data/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 125 个文件，未入 toc 的 include 片段 3 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| DATA-01 | 9 | 3422 | 3433 |
| DATA-02 | 11 | 2334 | 2317 |
| DATA-03 | 4 | 2861 | 2763 |
| DATA-04 | 10 | 3196 | 3300 |
| DATA-05 | 11 | 2928 | 2947 |
| DATA-06 | 10 | 3178 | 3222 |
| DATA-07 | 14 | 3054 | 3048 |
| DATA-08 | 3 | 3007 | 2908 |
| DATA-09 | 6 | 3376 | 3334 |
| DATA-10 | 14 | 3113 | 3070 |
| DATA-11 | 17 | 3447 | 3486 |
| DATA-12 | 13 | 2923 | 2943 |
| DATA-13 | 6 | 1261 | 1291 |

## 逐批次文件清单

### DATA-01（非代码词 3422 / 总词 3433）

`modules/data/guide/introduction.adoc`、`modules/data/guide/buildConfig.adoc`、`modules/data/guide/shared.adoc`、`modules/data/guide/shared/repositories.adoc`、`modules/data/guide/shared/validation.adoc`、`modules/data/guide/shared/querying.adoc`、`modules/data/guide/shared/querying/criteria.adoc`、`modules/data/guide/shared/querying/pagination.adoc`、`modules/data/guide/shared/querying/cursored-pagination.adoc`

### DATA-02（非代码词 2334 / 总词 2317）

`modules/data/guide/shared/querying/paginationHttp.adoc`、`modules/data/guide/shared/querying/ordering.adoc`、`modules/data/guide/shared/querying/projections.adoc`、`modules/data/guide/shared/querying/dto.adoc`、`modules/data/guide/shared/querying/explicitQueries.adoc`、`modules/data/guide/shared/querying/whereAnnotation.adoc`、`modules/data/guide/shared/querying/async.adoc`、`modules/data/guide/shared/querying/reactive.adoc`、`modules/data/guide/shared/dataUpdates.adoc`、`modules/data/guide/shared/dataUpdates/inserts.adoc`、`modules/data/guide/shared/dataUpdates/updates.adoc`

### DATA-03（非代码词 2861 / 总词 2763）

`modules/data/guide/shared/dataUpdates/upserts.adoc`、`modules/data/guide/shared/dataUpdates/deletes.adoc`、`modules/data/guide/shared/dataUpdates/timestamps.adoc`、`modules/data/guide/shared/dataUpdates/entityEvents.adoc`

### DATA-04（非代码词 3196 / 总词 3300）

`modules/data/guide/shared/dataUpdates/exceptions.adoc`、`modules/data/guide/shared/jakartaData.adoc`、`modules/data/guide/shared/criteriaSpecifications.adoc`、`modules/data/guide/shared/criteriaSpecifications/criteriaExecuteQuery.adoc`、`modules/data/guide/shared/criteriaSpecifications/criteriaExecuteUpdate.adoc`、`modules/data/guide/shared/criteriaSpecifications/criteriaExecuteDelete.adoc`、`modules/data/guide/shared/criteriaSpecifications/otherRepositoryVariations.adoc`、`modules/data/guide/shared/criteriaSpecifications/typeSafeJava.adoc`、`modules/data/guide/shared/transactions.adoc`、`modules/data/guide/shared/transactions/programmaticTransactions.adoc`

### DATA-05（非代码词 2928 / 总词 2947）

`modules/data/guide/shared/transactions/transactionalEvents.adoc`、`modules/data/guide/shared/transactions/oracleTransactions.adoc`、`modules/data/guide/shared/transactions/oracleTransactions/transactionPriority.adoc`、`modules/data/guide/shared/transactions/oracleTransactions/recoverableTransactions.adoc`、`modules/data/guide/shared/transactions/oracleTransactions/sessionlessTransactions.adoc`、`modules/data/guide/shared/kotlinCriteria.adoc`、`modules/data/guide/shared/multitenancy/discriminatormode.adoc`、`modules/data/guide/shared/multitenancy/datasourcemode.adoc`、`modules/data/guide/shared/multitenancy/schemamode.adoc`、`modules/data/guide/dbc.adoc`、`modules/data/guide/dbc/jdbc.adoc`

### DATA-06（非代码词 3178 / 总词 3222）

`modules/data/guide/dbc/jdbc/jdbcQuickStart.adoc`、`modules/data/guide/dbc/jdbc/jdbcConfiguration.adoc`、`modules/data/guide/dbc/r2dbc.adoc`、`modules/data/guide/dbc/r2dbc/r2dbcQuickStart.adoc`、`modules/data/guide/dbc/r2dbc/r2dbcConfiguration.adoc`、`modules/data/guide/dbc/r2dbc/r2querying.adoc`、`modules/data/guide/dbc/r2dbc/r2transactionManagement.adoc`、`modules/data/guide/dbc/r2dbc/r2entityEvents.adoc`、`modules/data/guide/dbc/dbcRepositories.adoc`、`modules/data/guide/dbc/dbcRepositories/sqlInserts.adoc`

### DATA-07（非代码词 3054 / 总词 3048）

`modules/data/guide/dbc/dbcRepositories/optimisticLocking.adoc`、`modules/data/guide/dbc/dbcRepositories/pessimisticLocking.adoc`、`modules/data/guide/dbc/dbcCriteriaSpecifications.adoc`、`modules/data/guide/dbc/sqlMapping.adoc`、`modules/data/guide/dbc/sqlMapping/sqlAnnotations.adoc`、`modules/data/guide/dbc/sqlMapping/sqlExpandableQueries.adoc`、`modules/data/guide/dbc/sqlMapping/sqlIdGenerator.adoc`、`modules/data/guide/dbc/sqlMapping/sqlCompositeId.adoc`、`modules/data/guide/dbc/sqlMapping/sqlConstructorArguments.adoc`、`modules/data/guide/dbc/sqlMapping/sqlNaming.adoc`、`modules/data/guide/dbc/sqlMapping/sqlAssociationMapping.adoc`、`modules/data/guide/dbc/sqlMapping/sqlAssociationFetching.adoc`、`modules/data/guide/dbc/sqlMapping/columnTransformer.adoc`、`modules/data/guide/dbc/sqlMapping/mappedPropertyAlias.adoc`

### DATA-08（非代码词 3007 / 总词 2908）

`modules/data/guide/dbc/sqlMapping/sqlGeospatial.adoc`、`modules/data/guide/dbc/sqlMapping/sqlJsonType.adoc`、`modules/data/guide/dbc/sqlMapping/sqlReservable.adoc`

### DATA-09（非代码词 3376 / 总词 3334）

`modules/data/guide/dbc/sqlMapping/sqlJsonView.adoc`、`modules/data/guide/dbc/sqlMapping/sqlOracleBoolean.adoc`、`modules/data/guide/dbc/sqlMapping/sqlVectorType.adoc`、`modules/data/guide/dbc/dbcDataTypes.adoc`、`modules/data/guide/dbc/dbcAttributeConverter.adoc`、`modules/data/guide/dbc/dbcJoinQueries.adoc`

### DATA-10（非代码词 3113 / 总词 3070）

`modules/data/guide/dbc/dbcNativeQueries.adoc`、`modules/data/guide/dbc/dbcExplicitQueriesPagination.adoc`、`modules/data/guide/dbc/dbcProcedures.adoc`、`modules/data/guide/hibernate.adoc`、`modules/data/guide/hibernate/hibernateJpaAnnotations.adoc`、`modules/data/guide/hibernate/hibernateQuickStart.adoc`、`modules/data/guide/hibernate/hibernateLogging.adoc`、`modules/data/guide/hibernate/hibernateJoinQueries.adoc`、`modules/data/guide/hibernate/hibernateExplicitQueries.adoc`、`modules/data/guide/hibernate/hibernateNativeQueries.adoc`、`modules/data/guide/hibernate/hibernateStreaming.adoc`、`modules/data/guide/hibernate/hibernateProcedures.adoc`、`modules/data/guide/hibernateReactive.adoc`、`modules/data/guide/mongo.adoc`

### DATA-11（非代码词 3447 / 总词 3486）

`modules/data/guide/mongo/mongoQuickStart.adoc`、`modules/data/guide/mongo/mongoRepositories.adoc`、`modules/data/guide/mongo/mongoRepositories/mongoInsertsAndUpdates.adoc`、`modules/data/guide/mongo/mongoRepositories/mongoCustomQueries.adoc`、`modules/data/guide/mongo/mongoMapping.adoc`、`modules/data/guide/mongo/mongoMapping/mongoAnnotations.adoc`、`modules/data/guide/mongo/mongoMapping/mongoIdGenerator.adoc`、`modules/data/guide/mongo/mongoMapping/mongoCompositeId.adoc`、`modules/data/guide/mongo/mongoMapping/mongoConstructorArguments.adoc`、`modules/data/guide/mongo/mongoMapping/mongoNaming.adoc`、`modules/data/guide/mongo/mongoMapping/mongoAssociationMapping.adoc`、`modules/data/guide/mongo/mongoMapping/mongoAssociationFetching.adoc`、`modules/data/guide/mongo/mongoJoinQueries.adoc`、`modules/data/guide/mongo/mongoAttributeConverter.adoc`、`modules/data/guide/mongo/mongoCriteriaSpecifications.adoc`、`modules/data/guide/mongo/mongoOptimisticLocking.adoc`、`modules/data/guide/azureCosmos.adoc`

### DATA-12（非代码词 2923 / 总词 2943）

`modules/data/guide/azureCosmos/azureCosmosQuickStart.adoc`、`modules/data/guide/azureCosmos/azureCosmosConfiguration.adoc`、`modules/data/guide/azureCosmos/azureCosmosRepositories.adoc`、`modules/data/guide/azureCosmos/azureCosmosCriteriaSpecifications.adoc`、`modules/data/guide/azureCosmos/azureCosmosSpecifics.adoc`、`modules/data/guide/azureCosmos/azureCosmosAttributeConverter.adoc`、`modules/data/guide/azureCosmos/azureCosmosOptimisticLocking.adoc`、`modules/data/guide/howItWorks.adoc`、`modules/data/guide/graal.adoc`、`modules/data/guide/spring.adoc`、`modules/data/guide/dataGuides.adoc`、`modules/data/guide/releaseNotes.adoc`、`modules/data/guide/releaseNotes/whatsNew.adoc`

### DATA-13（非代码词 1261 / 总词 1291）

`modules/data/guide/releaseNotes/breaks.adoc`、`modules/data/guide/releaseNotes/releaseHistory.adoc`、`modules/data/guide/repository.adoc`、`modules/data/guide/dbc/javaRecords.adoc`、`modules/data/guide/dbc/kotlinData.adoc`、`modules/data/guide/multitenancy.adoc`

## toc 键无对应文件的条目

- modules/data/guide/shared/multitenancy.adoc
- modules/data/guide/dbc/sqlMapping/javaRecords.adoc
- modules/data/guide/dbc/sqlMapping/kotlinData.adoc

---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*