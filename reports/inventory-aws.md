# 模块批次切分报告：aws（https://github.com/micronaut-projects/micronaut-aws @7aa78e3f9510）

- 基线：https://github.com/micronaut-projects/micronaut-aws@7aa78e3f9510，ref 5.2.x，快照 2026-11-30（locked_at 2026-11-30）
- 账本：77 条目，missing 75 / skipped 2
- 词数总计：非代码词 6898 / 总词 6966 / 总段 498（口径：保护后 wc -w 等价）
- 批次：2 个（双指标 非代码词 ≤3500 且 总词 ≤5500，toc 顺序贪心装箱；编号前缀 AWS-）

## toc.yml 实测结论

- 键路径 → 文件映射：`modules/aws/guide/<键路径>.adoc`（DFS 序即阅读顺序）；toc 覆盖 76 个文件，未入 toc 的 include 片段 0 个（按目录序追加在批次末尾）。

## 批次切分表

| 批次 | 文件数 | 非代码词 | 总词 |
|---|---:|---:|---:|
| AWS-01 | 48 | 3477 | 3507 |
| AWS-02 | 26 | 3421 | 3459 |

## 逐批次文件清单

### AWS-01（非代码词 3477 / 总词 3507）

`modules/aws/guide/introduction.adoc`、`modules/aws/guide/releases.adoc`、`modules/aws/guide/mnawsfour.adoc`、`modules/aws/guide/mnawsfour/mnawsfourBreaks.adoc`、`modules/aws/guide/mnawsthree/mnawsthreeBreaks.adoc`、`modules/aws/guide/mnawstwo/mnawstwoWhatsNew.adoc`、`modules/aws/guide/mnawstwo/mnawstwoBreaks.adoc`、`modules/aws/guide/corretto.adoc`、`modules/aws/guide/sdkv1.adoc`、`modules/aws/guide/sdkv1/awsCredentialsProvider.adoc`、`modules/aws/guide/sdkv2.adoc`、`modules/aws/guide/sdkv2/sdkHttpClient.adoc`、`modules/aws/guide/sdkv2/sdkHttpClient/urlConnection.adoc`、`modules/aws/guide/sdkv2/sdkHttpClient/apacheHttpClient.adoc`、`modules/aws/guide/sdkv2/sdkHttpClient/nettyClient.adoc`、`modules/aws/guide/sdkv2/sdkHttpClient/crtClient.adoc`、`modules/aws/guide/sdkv2/awsCredentials.adoc`、`modules/aws/guide/sdkv2/awsRegionSelection.adoc`、`modules/aws/guide/sdkv2/endpointoverride.adoc`、`modules/aws/guide/sdkv2/apiGatewayManagementApi.adoc`、`modules/aws/guide/sdkv2/s3.adoc`、`modules/aws/guide/sdkv2/dynamodb.adoc`、`modules/aws/guide/sdkv2/ses.adoc`、`modules/aws/guide/sdkv2/lambdaClient.adoc`、`modules/aws/guide/sdkv2/sns.adoc`、`modules/aws/guide/sdkv2/sqs.adoc`、`modules/aws/guide/sdkv2/ssm.adoc`、`modules/aws/guide/sdkv2/secretsmanager.adoc`、`modules/aws/guide/sdkv2/servicediscovery.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging/setCloudWatchLogging.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging/logbackConfiguration.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging/openTelemetryAndLogging.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging/emergencyAppender.adoc`、`modules/aws/guide/sdkv2/cloudWatchLogging/browsingTheLogs.adoc`、`modules/aws/guide/sdkv2/advancedConfiguration.adoc`、`modules/aws/guide/sdkv2/otherServices.adoc`、`modules/aws/guide/amazonApiGateway.adoc`、`modules/aws/guide/lambda.adoc`、`modules/aws/guide/lambda/applicationtypesforawslambda.adoc`、`modules/aws/guide/lambda/awslambdaconsiderations.adoc`、`modules/aws/guide/lambda/awslambdaruntimes.adoc`、`modules/aws/guide/lambda/applicationtyperuntimedependencies.adoc`、`modules/aws/guide/lambda/lambdatriggers.adoc`、`modules/aws/guide/lambda/lambdaTest.adoc`、`modules/aws/guide/lambda/lambdacontext.adoc`、`modules/aws/guide/lambda/requestHandlers.adoc`、`modules/aws/guide/lambda/customPojoSerialization.adoc`

### AWS-02（非代码词 3421 / 总词 3459）

`modules/aws/guide/lambda/eventsLambdaSerde.adoc`、`modules/aws/guide/lambda/afterExecutionEvent.adoc`、`modules/aws/guide/lambda/coldstartups.adoc`、`modules/aws/guide/lambda/customRuntimes.adoc`、`modules/aws/guide/lambda/mdc.adoc`、`modules/aws/guide/lambda/lambdaTutorials.adoc`、`modules/aws/guide/lambda/lambdaTesting.adoc`、`modules/aws/guide/lambda/lambdaStreamHandler.adoc`、`modules/aws/guide/lambda/lambdafunctionclient.adoc`、`modules/aws/guide/lambda/lambdaGuides.adoc`、`modules/aws/guide/alexa.adoc`、`modules/aws/guide/alexa/alexaskillconfiguration.adoc`、`modules/aws/guide/alexa/skillbuilderprovider.adoc`、`modules/aws/guide/alexa/alexahandlers.adoc`、`modules/aws/guide/alexa/alexalambda.adoc`、`modules/aws/guide/alexa/webservice.adoc`、`modules/aws/guide/alexa/ssmlbuilder.adoc`、`modules/aws/guide/alexa/flashbriefings.adoc`、`modules/aws/guide/alexa/localeresoultion.adoc`、`modules/aws/guide/distributedconfiguration.adoc`、`modules/aws/guide/distributedconfiguration/distributedconfigurationsecretsmanager.adoc`、`modules/aws/guide/distributedconfiguration/distributedconfigurationsecretsmanagersearch.adoc`、`modules/aws/guide/distributedconfiguration/parametersStore.adoc`、`modules/aws/guide/breaks.adoc`、`modules/aws/guide/repository.adoc`、`modules/aws/guide/thirdPartyLibraries.adoc`


---

*inventory 自动生成：scripts/inventory.py（PLAN §5.1/DR-006 §4；批次数以本报告实测为准）*