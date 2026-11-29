# 批次看板（translation-board）

> 批次切分与文件清单以 reports/inventory-5.2.25.md 为准（32 批，双指标 非代码词 ≤3500 且 总词 ≤5500）。
> 状态机：pending → in-progress → translated → reviewed → current（核销走 sync --mark-current）。
> **M3 已收尾（2026-11-21，tag v1.0）**：全库 388 条目 = 387 current + 1 skipped（appendix.adoc 0 字节壳）+ 0 missing；⑤ 断链豁免清零；sweep 真漏译 0；抽检 39/39；drill 八步全通。详见 reports/m3-final.md。

## 批次总览

| 批次 | 文件数 | 非代码词 | 总词 | 状态 |
|---|---:|---:|---:|---|
| B01 | 19 | 3347 | 3355 | current |
| B02 | 12 | 3049 | 3082 | current |
| B03 | 10 | 3443 | 3454 | current |
| B04 | 19 | 2591 | 2604 | current |
| B05 | 2 | 2138 | 2128 | current |
| B06 | 11 | 3454 | 3489 | current |
| B07 | 4 | 2507 | 2554 | current |
| B08 | 4 | 3397 | 3442 | current |
| B09 | 8 | 2915 | 2915 | current |
| B10 | 5 | 3086 | 3092 | current |
| B11 | 7 | 3350 | 3352 | current |
| B12 | 25 | 3454 | 3460 | current |
| B13 | 17 | 3167 | 3185 | current |
| B14 | 13 | 3482 | 3476 | current |
| B15 | 13 | 3452 | 3485 | current |
| B16 | 24 | 3223 | 3291 | current |
| B17 | 15 | 3004 | 3008 | current |
| B18 | 8 | 3379 | 3379 | current |
| B19 | 14 | 3455 | 3491 | current |
| B20 | 21 | 3456 | 3512 | current |
| B21 | 35 | 2983 | 3078 | current |
| B22 | 5 | 3062 | 3057 | current |
| B23 | 6 | 3378 | 3353 | current |
| B24 | 5 | 3257 | 3199 | current |
| B25 | 7 | 3096 | 3070 | current |
| B26 | 14 | 3416 | 3439 | current |
| B27 | 17 | 3478 | 3538 | current |
| B28 | 21 | 2955 | 3023 | current |
| B29 | 14 | 3226 | 3257 | current |
| B30 | 4 | 3387 | 3401 | current |
| B31 | 3 | 955 | 960 | current |
| B32 | 2 | 3180 | 3183 | current |

## 模块批次总览（M4，DR-006：批次编号 <模块前缀>-<序号>，账本 manifests/<site>.yml）

| 模块 | 批次 | 文件数 | 非代码词 | 总词 | 段数 | 状态 |
|---|---|---:|---:|---:|---:|---|
| micrometer | MICRO-01 | 27 | 3239 | 3307 | 307 | current |
| micrometer | MICRO-02 | 2 | 327 | 327 | 17 | current |
| validation | VALID-01 | 11 | 1463 | 1479 | 106 | current |
| security | SEC-01 | 42+toc | 3432 | 3454 | — | current |
| security | SEC-02 | 40 | 3452 | 3539 | — | current |
| security | SEC-03 | 29 | 3456 | 3503 | — | current |
| security | SEC-04 | 28 | 2833 | 2842 | — | current |
| hibernate-validator | HV-01 | 4+toc | 76 | 76 | 9 | current |
| tracing | TRACING-01 | 24+toc | 2878 | 2929 | 219 | current |
| session | SESSION-01 | 13+toc | 689 | 705 | 59 | current |
| data | DATA-01 | 9+toc | 3422 | 3433 | — | current |
| data | DATA-02 | 11 | 2334 | 2317 | 106 | current |
| data | DATA-03 | 4 | 2861 | 2763 | 117 | current |
| data | DATA-04 | 10 | 3196 | 3300 | 256 | current |
| data | DATA-05 | 11 | 2928 | 2947 | 143 | current |
| data | DATA-06 | 10 | 3178 | 3222 | 207 | current |
| data | DATA-07 | 14 | 3054 | 3048 | 136 | current |
| data | DATA-08 | 3 | 3007 | 2908 | 168 | current |
| data | DATA-09 | 6 | 3376 | 3334 | 201 | current |
| data | DATA-10 | 14 | 3113 | 3070 | 199 | current |
| data | DATA-11 | 17 | 3447 | 3486 | 192 | current |
| data | DATA-12 | 13 | 2923 | 2943 | 166 | current |
| data | DATA-13 | 6 | 1261 | 1291 | 102 | current |
| sql | SQL-01 | 29+toc | 2544 | 2620 | 242 | current |
| liquibase | LIQUIBASE-01 | 7+toc | 618 | 645 | 79 | current |
| flyway | FLYWAY-01 | 10+toc | 665 | 688 | 72 | current（+1 skipped 壳） |
| mongodb | MONGODB-01 | 7+toc | 626 | 648 | 67 | current |
| redis | REDIS-01 | 9+toc | 876 | 898 | 81 | current |
| neo4j | NEO4J-01 | 7+toc | 410 | 420 | 43 | current |
| cassandra | CASSANDRA-01 | 7+toc | 309 | 322 | 38 | current |
| coherence | COHERENCE-01 | 18+toc | 3452 | 3483 | 216 | current |
| coherence | COHERENCE-02 | 13 | 3456 | 3531 | 229 | current |
| coherence | COHERENCE-03 | 9 | 3401 | 3470 | 216 | current |
| coherence | COHERENCE-04 | 9 | 1839 | 1883 | 84 | current |
| eclipsestore | ECLIPSESTORE-01 | 26+toc | 1736 | 1781 | 163 | current（ref 2.1.x） |
| kafka | KAFKA-01 | 11+toc | 2915 | 2946 | 237 | current（ref 6.3.x） |
| kafka | KAFKA-02 | 10 | 2892 | 2911 | 178 | current |
| kafka | KAFKA-03 | 13 | 2814 | 2848 | 223 | current |
| kafka | KAFKA-04 | 3 | 133 | 136 | 8 | current |
| rabbitmq | RABBITMQ-01 | 23 | 3269 | 3286 | 167 | current |
| rabbitmq | RABBITMQ-02 | 16+toc | 1816 | 1822 | 83 | current |
| nats | NATS-01 | 26 | 3239 | 3273 | 190 | current |
| nats | NATS-02 | 11+toc | 1426 | 1448 | 63 | current |
| jms | JMS-01 | 19 | 3151 | 3162 | 173 | current |
| jms | JMS-02 | 4+toc | 875 | 881 | 33 | current |
| pulsar | PULSAR-01 | 12+toc | 3244 | 3262 | 123 | current（ref 3.2.x，+1 skipped 壳） |
| mqtt | MQTT-01 | 40+toc | 3415 | 3436 | 186 | current（ref 4.2.x） |
| openapi | OPENAPI-01 | 44+toc | 3379 | 3492 | — | current（ref 5.2.x） |
| openapi | OPENAPI-02 | 14 | 1435 | 1460 | — | current（openapi 收口 100%） |
| graphql | GRAPHQL-01 | 13+toc | 1271 | 1298 | — | current（graphql 收口 100%） |
| grpc | GRPC-01 | 7+toc | 3490 | 3586 | — | current |
| grpc | GRPC-02 | 6 | 1377 | 1392 | — | current（grpc 收口 100%） |
| serde | SERDE-01 | 11+toc | 2957 | 2997 | — | current（ref 3.2.x） |
| serde | SERDE-02 | 8 | 2810 | 2793 | — | current |
| serde | SERDE-03 | 9 | 3369 | 3338 | — | current（serde 收口 100%） |
| jackson-xml | JACKSONXML-01 | 6+toc | 209 | 217 | — | current（jackson-xml 收口 100%） |
| json-schema | JSONSCHEMA-01 | 16+toc | 2878 | 2889 | — | current（ref 2.3.x） |
| json-schema | JSONSCHEMA-02 | 7 | 2639 | 2679 | — | current（json-schema 收口 100%） |
| servlet | SERVLET-01 | 17+toc | 1906 | 1952 | — | current（servlet 收口 100%，ref 5.2.x） |
| jaxrs | JAXRS-01 | 8+toc | 960 | 950 | — | current（jaxrs 收口 100%） |
| guice | GUICE-01 | 5+toc | 489 | 493 | — | current（guice 收口 100%，ref 2.2.x） |
| jakarta-el | JAKARTAEL-01 | 6+toc | 2929 | 2940 | — | current（ref 1.1.x） |
| jakarta-el | JAKARTAEL-02 | 1 | 1144 | 1158 | — | current |
| jakarta-el | JAKARTAEL-03 | 3 | 3037 | 2979 | — | current（jakarta-el 收口 100%） |
| spring | SPRING-01 | 20+toc | 2463 | 2443 | — | current（spring 收口 100%，ref 6.2.x，P2 收官批） |
| aws | AWS-01 | 48 | 3477 | 3507 | — | current（ref 5.2.x） |
| aws | AWS-02 | 26+toc | 3421 | 3459 | — | current（aws 收口 100%，P3 首模块收官批） |
| gcp | GCP-01 | 17 | 3089 | 3109 | — | current（ref 6.2.x） |
| gcp | GCP-02 | 12 | 3461 | 3485 | — | current |
| gcp | GCP-03 | 11+toc | 1462 | 1474 | — | current（gcp 收口 100%） |
| azure | AZURE-01 | 19+toc | 1606 | 1636 | — | current（azure 单批收口 100%，ref 5.2.x） |
| kubernetes | KUBERNETES-01 | 8 | 3334 | 3411 | — | current（ref 9.2.x） |
| kubernetes | KUBERNETES-02 | 5 | 3413 | 3500 | — | current |
| kubernetes | KUBERNETES-03 | 8+toc | 2017 | 2082 | — | current（kubernetes 收口 100%） |
| oracle-cloud | ORACLE-CLOUD-01 | 11 | 3214 | 3245 | — | current（ref 5.2.x） |
| oracle-cloud | ORACLE-CLOUD-02 | 5 | 3413 | 3500 | — | current |
| oracle-cloud | ORACLE-CLOUD-03 | 7+toc+micrometer | 2017 | 2082 | — | current（oracle-cloud 收口 100%） |
| object-storage | OBJECT-STORAGE-01 | 13 | 2554 | 2596 | — | current（ref 3.1.x） |
| object-storage | OBJECT-STORAGE-02 | 5+toc | 1291 | 1292 | — | current（object-storage 收口 100%） |
| discovery-client | DISCOVERY-01 | 19 | 3391 | 3429 | — | current（ref 5.2.x） |
| discovery-client | DISCOVERY-02 | 4+toc | 374 | 384 | — | current（discovery-client 收口 100%） |
| aot | AOT-01 | 6+toc | 1624 | 1637 | — | current（aot 单批收口 100%，ref 3.1.x） |
| crac | CRAC-01 | 17+toc | 855 | 864 | — | current（crac 单批收口 100%，ref 3.1.x） |
| acme | ACME-01 | 10+toc | 910 | 926 | — | current（acme 单批收口 100%，ref 5.2.x） |
| kubernetes | KUBERNETES-01 | 8 | 3334 | 3411 | — | current（ref 9.2.x） |
| kubernetes | KUBERNETES-02 | 5 | 3413 | 3500 | — | current |
| kubernetes | KUBERNETES-03 | 8+toc | 2017 | 2082 | — | current（kubernetes 收口 100%） |

- SEC-03（2026-11-23 完成）：29 文件七步全流程，validate 112 文件全绿（豁免 3 条均为既有跟踪：loginController 悬空 + wwwAuthenticate 上游不平衡 xref ×2）；**注入 4 锚**（[[oauth]]/[[openid-authorization-code]]/[[keys]] 消解 SEC-01/02 遗留豁免新消解 3 条 + [[openid-configuration]] 批内闭环）；批内裸 xref 3 处走 SEC-01 口径；validate 拦 ⑦ 邻接 ×1 与 ③ bean 口径 ×13 文件（新译大写 Bean 统一改小写，SEC-01 先例）；术语 +4（refresh token→刷新令牌、access token→访问令牌、Client Credentials Grant→客户端凭证许可、nonce 不译；state/issuer 试用撤回——词形通用致 ③ 误报）。详见 reports/batch-SEC-03.md。
- **SEC-04（2026-11-23 完成，security 收口）**：28 文件七步全流程，validate 140 文件全绿；**security 145 条目全部处置完成（140 current + 5 skipped = 100%）**。注入 [[protectedResourceMetadata]] + **回溯补注入 5 锚**（runAs/jwks/ipPattern/interceptUrlMap/builtInEndpointsAccess——批内引用触发的既有页缺锚，B16/B30/SEC-02 先例第 3 次复用）；③ bean 口径修正 ×4。**全量渲染冒烟**：144/144 片段、10 锚闭环、failureCount 0；实测发现 render.mjs 两处内容缺口（无页分组键无标题页头致 5 导航死链 + 根层 securityRule/ldap 未入 toc 内容静默缺失）并修复（3ee6dde，回归对照四页逐字节一致）；「部分译文」横幅随 missingPage=0 消失。详见 reports/batch-SEC-04.md。
- 模块导航 toc.yml 标题随首批一并译出核销（micrometer 30 / validation 12 / security 145 条目中 SEC-01 的 43 条 current）。
- SEC-02（2026-11-23 完成）：40 文件七步全流程，validate 83 文件全绿（豁免 6 条均为预期中间态/既有跟踪）；restore 拦 2 处译丢段；**回溯补注入 4 处**（[[basicAuth]]/[[session]]/[[micronautSecurityAuthenticationCookie]]/[[micronautSecurityAuthenticationIdToken]]，B16/B30 先例——SEC-01 的 11 页级目标中被引用而未注入的子集全部闭环）；批内 [[csrfConfiguration]] 译文首行注入；上游不平衡 xref（`<<basicAuth, basic auth>` 缺右 `>`）registry 扫描未捕获走豁免分支、渲染闭环由锚注入保证；术语 +2（sanitizer→净化器、token propagation→令牌传播，modules.security 现 13 条）。详见 reports/batch-SEC-02.md。
- 模块进度报表：reports/progress.md（多账本聚合，按模块分组）；模块注册表 config/modules.json（官方导航 18 组，2026-11-23 实抓）。
- 优先级规则（DR-006 §6）：core 增量复译优先于模块新批次；同会话不混排。
- security 裸 `<<target>>` xref 口径（SEC-01 确立，SEC-02/03/04 沿用）：译显示文本、保留目标，目标页片段首内容之前原位注入 [[basename]]；上游悬空引用（loginController 类）保持原样走 ⑤ 豁免跟踪。
- 图片体量实测（M4.0 验收项）：试点两模块 0 图；抽样 security 8.9MB/34 图、oracle-cloud 4.5MB/28 图、aws 0.9MB/4 图、openapi/data ≤0.1MB——外推 71 模块 <300MB，**暂不启用 git-lfs**，P0/P1 里程碑（security 快照落地时）复测。
- **M4.1 收官（2026-11-23，P0 安全与观测层 7 模块全 100%，tag v1.1）**：
  - **HV-01**：hibernate-validator 4+toc 全单批（76 词），5 条目全 current；setup.adoc 全文件即 dependency: 指令行逐字节保留；URL+ATTRREF 复合占位符 SEC-04 同款处置。详见 reports/batch-HV-01.md。
  - **TRACING-01**：tracing 24+toc 全单批（2878 词/219 段），25 条目全 current；**ref=8.4.x（无 5.2.x 分支按 SOP §4 用默认分支；8.3.x/8.4.x docs blob 逐 sha 一致实测，官方 5.2.x 页徽标 v8.3.0 无漂移）**；glossary +6 tracing 域术语（span→跨度/exporter→导出器/propagator→传播器/instrumentation→插桩/sampler→采样器/distributed tracing→分布式追踪）；批内锚 [[jdbc]]（ucp→`<<jdbc,JDBC>>`）译文首行注入、渲染 href↔id 闭环实测；logback ③ ×2（groupId 属性文本触发 instrumentation 检查——「MDC 集成」补述为「MDC 插桩集成」）与 mdc ④（标题补中文括注「映射诊断上下文」）修复。详见 reports/batch-TRACING-01.md。
  - **SESSION-01**：session 13+toc 全单批（689 词），14 条目全 current；语言切换属性行 `[.lang-*]` 整体保留、双语言变体散文分别译出；glossary +1（session resolution→会话解析）。详见 reports/batch-SESSION-01.md。
  - **三模块渲染冒烟**：tracing 24/24、session 13/13、HV 4/4 全渲染，failureCount 0；三新页内部 href→id 悬空 0（[[jdbc]] 闭环实测）；**五页回归对照差异穷举核对全部为预期产物**——四个模块页各仅 module-bar 新增 3 链接 1 行，landing 仅 3 处 todo→链接转换（tracing ×2 含 Cloud 组跨组引用、session、hibernate-validator），无其他字节变化；missingPageTotal 6 = core 1 + security 5 的 missingChapter（分组键页头，3ee6dde 设计行为，非缺页）；HTTP 冒烟 6 页全 200。
  - 预存在噪音备案：core languageSupport/python/overloads.adoc 未入 toc 且无同名分组键可挂载（WARN、内容未渲染）——备份页同样缺失该片段，3ee6dde 以来即存在，非本会话回归；届时随 core 批次或 render 治理单独处理（实测结论 18 备案）。
- 模块导航 toc.yml 标题随首批一并译出核销（micrometer 30 / validation 12 / security 145 条目中 SEC-01 的 43 条 / HV 5 / tracing 25 / session 14）。
- M4.1 已收官（2026-11-23，tag v1.1）：P0 安全与观测 7 模块——core 388、security 145、micrometer 30、validation 12、hibernate-validator 5、tracing 25、session 14 全部 100%。**下一里程碑 M4.2（P1 数据与消息，17 模块）**：按组推进 data★ / sql+liquibase+flyway / mongodb+redis+neo4j+cassandra / coherence+eclipsestore / messaging 6 模块。
- **M4.2 开工（2026-11-29，会话 5）**：
  - **开工前置**：P1 17 模块逐一 gh api 核实 repo/branch/docs 树并补填 modules.json——slug 规律 16/17 命中（mongodb 实仓=micronaut-mongodb）；4 个无 5.2.x 分支模块双重验证（kafka 6.3.x≡6.2.x blob 一致官方徽标 v6.2.0 / pulsar 3.2.x 徽标 v3.2.0 / mqtt 4.2.x≡4.3.x 徽标 v4.2.0 / **eclipsestore 默认 2.2.x 与官方徽标 v2.1.0 的 2.1.x docs 不一致→按官方页口径取 2.1.x**，坑位 28 反向判定首例）。
  - **data 快照 + 切批**：5.2.x @ 45963d42，129 条目（128 adoc+toc，2 图镜像、0 壳、1 个 .eps 白名单外告警）、2122 段、inventory **13 批（38100 非代码词，P1 最大模块）**。
  - **DATA-01（首批 9 文件+toc）**：3422 非代码词，restore 9/9 首轮全过，validate 10 文件全绿（glossary 写回后复验仍全绿），mark-current 10/10；锚注入 5 处（shared/buildConfig/querying/repositories/criteria，实测结论 13 路径）；22 悬空 href 全为未译页目标（DATA-02…13 注入债）；glossary modules.data +4（repository→仓库/dirty checking/persistence context/lazy loading）。详见 reports/batch-DATA-01.md。
  - **基建修复**：assemble_zh.py build_header 回退路径引用未定义变量（collect-commits 延后踩中——实测结论 4「两级兜底」自 M4.0 起从未生效），修复 + 实跑冒烟。
  - **渲染冒烟**：data 35/128 渲染（9 译页+26 分组键页头）failureCount 0；回归对照以 v1.1 tag worktree 重渲染为基线，七页+landing 差异穷举=纯 data 增链（7 页各 1 行 module-bar + landing 1 处 todo→链接）；HTTP 9 页全 200。data 全模块进度 10/129，下一批 DATA-02。
- **M4.2 会话 6（2026-11-29，DATA-02…04）**：
  - **DATA-02（11 文件）**：2334 非代码词，validate 首轮拦 2 真缺陷（classpath 未译 + inserts 宏路径 reactive 触发 ③，实测结论 19 散文落「响应式」）；首行注入 3 锚（paginationHttp/explicitQueries/dataUpdates，消解 DATA-01 悬空 3 条，悬空 22→19）；零新术语。
  - **DATA-03（4 文件）**：2861 非代码词（upserts.adoc 70 段为 data 前 5 大文件）；validate 4/4 首轮全绿零缺陷；锚预注入 2 处（upserts/entityEvents，防 DATA-06/12 引用页回溯债）；**upsert 保留英文不译**（业界通用操作名）。
  - **DATA-04（10 文件）**：3196 非代码词；restore 首轮拦 exceptions 译丢整节（按占位符计数比对定位）；邻接自查拦 6 处；③ 拦 2 处宏路径 repository 按实测结论 19 散文落词；**首行注入 5 锚**（transactions/criteriaSpecifications 消解 DATA-01 悬空 2 条，悬空 19→17）+ **节级 [[_pagination]] 自页内闭环**（实测结论 22）+ 回溯补注入 [[validation]]（先例第 4 次）。
  - 会话 3 批合计 +25 条目，data 进度 **35/129**；悬空 href 22→17；validate 全绿零豁免新增；详见 reports/batch-DATA-02/03/04.md。
- **M4.2 会话 6 续（2026-11-29，DR-008 + DATA-05…13 连续推进，data 收口）**：
  - **DR-008（决策）**：按用户新全局约定取消人工熔断阈值（替代 DR-007），上下文接续依赖 ZCode 自动压缩，会话连续跑完任务——本会话单会话连续完成 9 个批次 + data 收口，验证了该口径。
  - **DATA-05…13 九批接力**（26a7763→fa1ede6）：每批七步全流程 + 自查三件套（邻接 grep + 占位符计数比对 + restore 兜底，六批次连续生效拦下 4 处生成期丢段/16 处邻接违规）；③ 宏路径触发散文落词 ×6；④ 版本标题加「版本」后缀 ×15（whatsNew 版本史 16 节）；**validate ③ en 匹配改词边界**（satisfactory⊃factory 子串误报实证，pytest 32 用例冒烟）。
  - **data 全模块收口**：**129/129 = 100%**（anchor 首行注入 31 + 预注入 8 + 回溯补注入 10 处，先例累计 10 次）；DATA-01 开局 22 条注入债全部消解；**data.html 悬空 href 归零**（收口渲染前 4 条回溯注入补救：pagination/cursored-pagination/otherRepositoryVariations/azureCosmosCriteriaSpecifications——已译页互引缺锚的收口必查项）；failureCount 0、missingPage 0、「部分译文」横幅消失（128 片段全渲染）；HTTP 9 页全 200；progress data 100.0% / core 388 条目全绿。
  - **下一组**：sql+liquibase+flyway（快照 @ 各自 5.2.x：7b00646a / 4c9bfe13 / 5eec8522）→ 后续 mongodb+redis+neo4j+cassandra → coherence+eclipsestore（ref 2.1.x）→ messaging 6 模块。
- **M4.2 会话 7（2026-11-29，sql+liquibase+flyway 组开工并当日收官）**：
  - **快照 ×3 + inventory**：sql @ 7b00646a（30 条目/242 段）、liquibase @ 4c9bfe13（8 条目/79 段）、flyway @ 5eec8522（11 条目/72 段，configuration.adoc 0 字节壳 skipped）——sha 与 DATA-01 前置核实一致；三模块均单批放行（SQL-01 2544 词 / LIQUIBASE-01 618 词 / FLYWAY-01 665 词）。
  - **SQL-01（29 文件+toc）**：七步全流程，validate 首轮拦 1 项 ③（toc jooq-graalvm「GraalVM 原生镜像」→ 保留英文「GraalVM native image」，core toc-python 先例）；首行注入 [[jdbc]] 1 锚（批内 hibernate/jooq/jdbi 共 4 处 `<<jdbc,…>>` 裸 xref 目标页闭环）；glossary modules.sql 分节新建 +2（data source→数据源 / SQL dialect→SQL 方言）；上游笔误保留备案（vertx healthchecks 不平衡 `<` + dependency 行缺 `[groupId=`）。详见 reports/batch-SQL-01.md。
  - **LIQUIBASE-01（7 文件+toc）/ FLYWAY-01（10 文件+toc）**：均 validate 首轮全绿；changelog 保留英文（upsert 先例）；模块作用域隔离实测（sql 分节术语不进 liquibase/flyway 扫描集）。
  - **基建修复（assemble_zh.py yml 头部前缀）**：zh toc.yml 头部两行未加 `# ` 前缀致 render yaml.load 失败（DATA-01 当时手工修正、属未固化锐边，每模块 toc 必踩）——build_header 对 .yml 文件头部两行加 `# ` 前缀；py_compile + .adoc 重装配逐字节回归冒烟 + 三 toc YAML 验证。
  - **组收口**：sql 29/29、liquibase 7/7、flyway 10/10 片段全渲染 failureCount 0（flyway missingChapter 1 = 0 字节壳分组键页头，设计行为）；**三页悬空 href 归零**（sql.html id="jdbc" 闭环实测）；HTTP 6 页全 200；progress 三模块 100%。
  - **下一组**：mongodb+redis+neo4j+cassandra（mongodb 实仓=micronaut-mongodb @ 5.2.x）→ coherence+eclipsestore（eclipsestore ref=2.1.x）→ messaging 6 模块。
- **M4.2 会话 7 续（2026-11-29，mongodb+redis+neo4j+cassandra 组当日收官）**：
  - **快照 ×4 + inventory**：mongodb @ 9f5c6ac4（8 条目/67 段）、redis @ e530c467（10 条目/81 段）、neo4j @ 94d22b79（8 条目/43 段）、cassandra @ 0296dcce（8 条目/38 段）——四模块均 0 壳/0 白名单外告警、单批放行（626/876/410/309 非代码词）。
  - **MONGODB-01**：validate 首轮拦 3 真缺陷全修复（④ breaks 标题层级 `===` L3、③ dependency 行 `micronaut-mongo-reactive` 触发 reactive 散文落「Reactive Streams（响应式流）」、② testing 未终止代码块尾部空行——源文件无闭合 `----`，占位符自带尾部 \n，译文须删尾部换行）；首行注入 `[[testing]]`（breaks 的 `xref:#testing` 批内目标）。详见 reports/batch-MONGODB-01.md。
  - **REDIS-01**：validate 首轮全绿；**setup.adoc 生成期写入损坏 2 次**（错 hash/杂质/漏表格行）被占位符计数比对 + 新增的垃圾 `{{` 残留检查当场拦截，第三遍逐行对照重写全净——自查三件套扩展为四件套（邻接 + 计数 + 垃圾残留 + restore 兜底）。详见 reports/batch-REDIS-01.md。
  - **NEO4J-01**：validate 首轮全绿；dependency 行内嵌 ATTRREF 占位符（`version="{{…}}"`）整体保留。详见 reports/batch-NEO4J-01.md。
  - **CASSANDRA-01**：validate 首轮全绿；releaseHistory 生成期占位符损坏 2 次（空格替代下划线/hash 尾部错写）同样被自查拦下。详见 reports/batch-CASSANDRA-01.md。
  - **组收口**：四页（mongodb 7/redis 9/neo4j 7/cassandra 7 片段）全渲染 failureCount 0；**四页悬空 href 归零**（mongodb.html id="testing" 闭环实测）；HTTP 4 页全 200；progress 四模块 100%。**P1 已完成 11/17 模块**（data+sql+liquibase+flyway+mongodb+redis+neo4j+cassandra），余 coherence+eclipsestore+messaging 6 模块。
- **M4.2 会话 7 三（2026-11-29，coherence+eclipsestore 组当日收官，P1 完成 13/17）**：
  - **快照 ×2 + inventory**：coherence @ 8ca096e2（5.2.x，50 条目/745 段——P1 仅次于 data 的第二大模块，inventory **4 批** 12148 词）、eclipsestore @ a968c09a（**ref=2.1.x** 官方徽标反向判定口径，27 条目/163 段单批 1736 词）；均 0 壳/0 白名单外。
  - **COHERENCE-01（18 文件+toc，toc 全量 66 键译出）**：3452 词/216 段；**基建修复 validate ④ 标题正则跨行缺陷**（裸 `====` 块分隔符与其后属性行 `[source, java]` 伪配成标题——`\s+`→`[ \t]+` 仅水平空白，pytest 123 全绿 + 全 15 账本回归零漂移）；⑤ messagingWithTopics.adoc 裸文件名 xref 按 SEC-01 口径规范化；上游笔误备案 ×3（injectNamedTopic 重复句/limitations 不平衡反引号/dependency 缺前缀）。详见 reports/batch-COHERENCE-01.md。
  - **COHERENCE-02（13 文件）→ 03（9 文件）→ 04（9 文件）**：三批接力，validate 全绿；**回溯补注入 2 锚**（[[bootstrap]] 批 2 / [[injectNamedTopic]] 批 3，先例累计 12 次）+ 批 3 闭环 [[messagingWithTopics]] + 批 4 闭环 [[distributedConfiguration]]/[[filterBinding]]/[[valueExtractorBinding]]；批 4 收尾按实测结论 25 以 head -1 逐锚核验发现 filterBinding/valueExtractorBinding 两锚首译漏落并补注入重装配；entryProcessorEvent/valueExtractorBinding 生成期损坏 2 次被四件套拦截。详见各批次报告。
  - **ECLIPSESTORE-01（26 文件+toc 单批全模块）**：1736 词/163 段；⑦ 拦 URL 前紧贴 1 处（DATA-06 口径）；[[annotations]] 首行注入批内闭环。详见 reports/batch-ECLIPSESTORE-01.md。
  - **组收口**：coherence 48/48、eclipsestore 25/25 片段全渲染 failureCount 0；**两页悬空 href 归零**（coherence 7 锚 + eclipsestore annotations 锚 id 闭环逐项实测）；HTTP 2 页全 200；progress 两模块 100%。**P1 已完成 13/17 模块**，余 messaging 6 模块（kafka/rabbitmq/nats/jms/pulsar/mqtt）。
- **M4.2 会话 7 四（2026-11-29，messaging 6 模块当日收官，P1 17/17 全 100%）**：
  - **快照 ×6 + inventory**：kafka @ 07f5515f（6.3.x，4 批 10024 词）、rabbitmq @ 327f89b9（5.2.x，2 批 5094 词）、nats @ 79105936（5.2.x，2 批 4682 词）、jms @ fe2c6998（5.2.x，2 批 4039 词）、pulsar @ 6200ecef（3.2.x，单批 3244 词）、mqtt @ d9cd3764（4.2.x，单批 3415 词）——共 **12 批 13 次收口**。
  - **KAFKA 4 批**：validate ④ 标题正则跨行缺陷修复（裸 ==== 分隔符，`\s+`→`[ \t]+`，pytest 123 + 15 账本回归）与 ⑤ 模块内页级 xref 相对解析修复（同目录目标 zh_rel.parent 回退）两项基建修复；kafkaStreams 漏「配置 Kafka Streams」整大节 28 占位符被计数比对定位补译；kafkaSerialization/kafkaClientScope/kafkaDockerized 三锚批内闭环。详见各批次报告。
  - **RABBITMQ/NATS/JMS**：serdes/consumerCustom 模式复用三模块（锚批内闭环）；NATS-01 漏尾节 ×2（head 截断教训升级硬性纪律：全文读完才开译）；JMS-01 备案 mark-current 先于 validate 的时序失误一次（JMS-02 纠正执行）；jms 收口渲染拦 3 已译页互引缺锚（binding/customizing/topicSubscriptions），按实测结论 27 回溯注入闭环（先例累计 13 次）。
  - **PULSAR/MQTT**：multitenancy 漏大半 + releaseHistory 漏 5 版本标题段补译；schemas.adoc 与 protobuf.adoc 上游同文重复（壳 skipped）；MQTT 收尾逐锚核验拦 5 目标页漏锚补注入。
  - **组收口**：kafka 39/39、rabbitmq 39/39、nats 37/37、jms 23/23、pulsar 11/11、mqtt 40/40 片段全渲染 failureCount 0；**六页悬空 href 归零**（jms 3 锚回溯闭环 + 其余页逐项实测）；HTTP 6 页全 200；progress 六模块 100%。**P1 17/17 模块全部 100%，M4.2 达成收口条件**（tag v1.2 待收口动作后统一打）。
- **M4.3 开工（2026-11-29/30，会话 8，openapi★ 先行）**：
  - **开工前置**：P2 11 模块逐一 gh api 核实 repo/branch 补填 modules.json（0ab4d57）——6 模块 5.2.x 直接命中（openapi/graphql/grpc/jackson-xml/jaxrs/servlet）；serde 仓库名 404 → 实仓=micronaut-serialization（slug 规律第 2 例不命中）；5 个无 5.2.x 模块官方徽标 + 相邻线 blob 双重验证：serde 徽标 v3.2.6≠默认 3.3.x（blob 差 4 文件）→ 反向取 3.2.x（eclipsestore 先例）、json-schema 徽标 v2.3.1≠默认 2.4.x → 反向取 2.3.x、spring 徽标 v6.1.0≡默认 6.2.x（blob 全一致）→ 取默认（kafka 同向先例）、guice 2.2.x / jakarta-el 1.1.x 徽标与默认一致。
  - **OPENAPI-01（44+toc，3625360）**：3379 非代码词，四件套自查 0 缺陷、validate 首轮 45/45 全绿、restore 45/45；首行注入 [[swaggerAnnotations]]/[[propertiesFileConfiguration]] 2 锚（批内闭环）+ 批外预注入债 versionsAndGroups 1 条；③ classpath/meta annotation/configuration properties 散文落词；零新术语。详见 reports/batch-OPENAPI-01.md。
  - **OPENAPI-02（14 文件，openapi 收口 100%）**：四件套拦 convertToAdoc 邻接 1 处 + rapidoc 生成期损坏 1 次（整文件重写）；validate 拦 breaks ④（版本标题加「版本」后缀，DATA-12 口径）；[[versionsAndGroups]] 预注入落位消解批 1 债务；**openapigroup `xref:../versionsAndGroups.adoc` 规范化为裸 xref**（COHERENCE-01 先例——相对页面链接单页站 404，规范化后 href↔id 闭环）。收口渲染 failureCount 0、悬空 0、三锚闭环、HTTP 200。详见 reports/batch-OPENAPI-02.md。
  - **GRAPHQL-01（13+toc，graphql 收口 100%）**：四件套拦 breaks 占位符计数差 1 处 + configuration 邻接 ×3；validate 拦 breaks ④ 版本标题 ×2（「版本」后缀）；**备案 mark-current 时序失误一次**（JMS-01 同型第二次，修复后复验一致）；[[data-loaders]] 首行注入闭环；③ 内省/类路径/配置属性落词。详见 reports/batch-GRAPHQL-01.md。
  - **GRPC-01（7+toc）+ GRPC-02（6 文件，grpc 收口 100%）**：四件套拦邻接 12 处（`}}（` 模式集中爆发——「即 X」/破折号改写口径）；validate 拦 JWT Metadata ④ 括注 + serviceDiscovery ⑦ URL 空格；GRPC-02 模块内互引 xref 规范化 2 处 + 双向锚注入闭环；[[injectingStubs]] 上游显式锚保留闭环；grpc 组收口双页 failureCount 0/悬空 0/HTTP 200。详见 reports/batch-GRPC-01/02.md。
  - **serde 组（SERDE-01/02/03 + JACKSONXML-01 + JSONSCHEMA-01/02，2026-11-30 三模块全 100%）**：serde 29 条目 3 批（why 基准表 + yamlQuick 读写特性 + protobuf 原型 + breaks 双版本清单；jacksonAnnotations 84 占位符大表；四件套拦生成期损坏 1 起 + 邻接 11 处 + protect 路径失误 1 次重跑）；jackson-xml 7 条目单批（P2 最小模块 209 词）；json-schema 24 条目 2 批（records 发现管线 + configurationValidator 校验器 + support 关键字矩阵；**备案 mark-current 时序失误第三次**，修复后复验一致）；serde 组收口三页 failureCount 0/悬空 0/三锚闭环/HTTP 200。**回溯注入 [[jacksonAnnotations]]（先例累计 14 次）**。详见 reports/batch-SERDE-01/02/03、JACKSONXML-01、JSONSCHEMA-01/02。
  - **servlet 组（SERVLET-01 + JAXRS-01 + GUICE-01 + JAKARTAEL-01/02/03，2026-11-30 四模块全 100%，P2 全 11 模块收官）**：servlet 18 条目单批（WAR 部署/三容器/HTTP POJA launchd·systemd；[[jetty]]/[[tomcat]] 批内互引闭环）；jaxrs 9 条目单批（双注解映射大表）；guice 6 条目单批（绑定 EDSL 支持矩阵）；jakarta-el 11 条目 3 批 7110 词（P2 意外大模块——whyCompiled 基准页/runtimeParsing 沙箱安全页/examples 自定义注解页；[[quickStart]]→[[examples]]→[[runtimeParsing]]/[[reflection]] 三批预注入链全闭环）；四页收口 failureCount 0/悬空 0/HTTP 200；URL 前空格 ⑦ 集中 8 处（DATA-06 口径）、faq ③ 配置属性落散文（URL 括注显示文本不入 ③ 扫描集的实测口径）；**备案 mark-current 时序失误第四次**（修复后复验一致）。详见 reports/batch-SERVLET-01、JAXRS-01、GUICE-01、JAKARTAEL-01/02/03。
  - **SPRING-01（20+toc，2026-11-30 spring 收口 100%——P2 第 11 个也是最后一个模块）**：计划分组疏漏补齐（§3 P2 清单含 spring★ 但 §7 里程碑组未排组——本批补上）；四件套拦邻接 ×3 + springMvc 漏 ADMON 占位符（计数比对拦下）；validate 拦 ⑦ URL 空格 ×2 + **③ factory 新触发源**（`link:{springapi}…/beans/factory/…` 宏路径 URL 路径残留入散文——RE_URL 只剥 http(s)——按结论 19 散文落「工厂」）；springMvc 三大表逐行译出。**M4.3 收口终验：全站 34 页渲染 failureCount 0，全站悬空 href 仅 2 条预存在备案（security loginController + core i18n），P2 全 11 模块 progress 100.0%。**详见 reports/batch-SPRING-01.md。

## 批次状态明细

批次 → 文件清单：见 inventory 报告「逐批次文件清单」节（B01–B32）。

## 备注

- B01（2026-11-20 完成）：validate 七项全绿 + 19/19 --mark-current 核销 + squash commit。实测修复 M1 缺陷 4 处（check_anchors http 前缀裸锚点误跳过 → registry 116→121；validate ⑤ 裸锚点误报 + reg_ids 放行收紧；禁繁体表简繁共用字误报）与 segment_adoc snippet:: 指令行补录；新增 scripts/assemble_zh.py（溯源投影装配）。官方站单页锚点实测为 core-<basename>；上游 httpServer/httpClient/certificates 三章未被官方站渲染（详见 reports/batch-B01.md）。冻结窗口遵守：批次期间未运行 sync --apply。
- B02（2026-11-21 完成）：validate 全量 31 文件 PASSED + 12/12 --mark-current 核销 + squash commit；进度 31/388（8.0%）。锚点注入 4 处（types/qualifiers/scopes/refreshable，统一规则：basename 锚点 = 片段首内容之前）。术语转正 3 条（qualifier/eager initialization/meta annotation）；修复 validate ③ strip_code 指令行误报（snippet:: 宏参数触发必译术语，pytest 95 绿）。词数以批次实测为准（3055/2991，M1 报告值系 snippet:: 修复前口径）。⑤ 豁免警告 29 条（详见 reports/batch-B02.md）。冻结窗口遵守。
- B03（2026-11-21 完成）：validate 全量 41 文件 PASSED + 10/10 --mark-current 核销 + squash commit；进度 41/388（10.6%）。锚点注入 5 处（factories/conditionalBeans/replaces/events/introspection，批内引用 conditionalBeans 闭环）。术语转正 3 条（factory/introspection/graceful shutdown）；dependency:: 宏与上游 TODO 注释按纪律处理。词数实测 3417/3377。⑤ 豁免警告 31 条（详见 reports/batch-B03.md）。冻结窗口遵守。
- B04（2026-11-21 完成）：validate 全量 60 文件 PASSED + 19/19 --mark-current 核销 + squash commit；进度 60/388（15.5%）。锚点注入 4 处（staticAtCreator/introspectedAnnotationOnAConfigurationClass 批内闭环 + propertyMembers/beanValidation）。introspection→内省 全章一致命中（B03 提前转正得到验证）。restore 哈希门禁拦截 1 处占位符笔误（6232a110↔fbd67c3f），修正后 19/19 全过。词数实测 2588/2545。⑤ 豁免警告 34 条（详见 reports/batch-B04.md）。冻结窗口遵守。
- B05（2026-11-21 完成）：validate 全量 62 文件 PASSED + 2/2 --mark-current 核销 + squash commit；进度 62/388（16.0%）。锚点注入 1 处（[[annotationMetadata]]，B01 ioc.adoc 引用闭环）。reviewer 脚本收紧（代码块段不计停用词漏译检测）；validate ⑦ 邻接违规 3 处修正后全绿。词数实测 2074/2076。⑤ 豁免警告 35 条（详见 reports/batch-B05.md）。冻结窗口遵守。B02–B05 完成后 IoC 章核心（注入/限定符/作用域/生命周期/事件/内省/元数据）已全部译出。
- B06（2026-11-21 完成）：validate 全量 73 文件 PASSED + 11/11 --mark-current 核销 + squash commit；进度 73/388（18.8%）。锚点注入 5 处（reflection/classImport/nullabilityAnnotations/jspecify/environments；classImport 批内 mixin 引用闭环、nullabilityAnnotations+jspecify 与 whatsNew 批间闭环）。对译 reviewer 11/11 PASS。词数实测 3482/3445（总词/非代码）。⑤ 豁免警告 36 条（+3 新增 −2 消解，详见 reports/batch-B06.md）。冻结窗口遵守。**IoC 章 55 文件全部 current——IoC 全章译出。**
- B07（2026-11-21 完成）：validate 全量 77 文件 PASSED + 4/4 --mark-current 核销 + squash commit；进度 77/388（19.8%）。锚点注入 2 处（propertySource/valueAnnotation，片段首内容之前；config.adoc/whatsNew/nullableInjection 5 条既有豁免消解，批内 propertySource→valueAnnotation 闭环）。对译 reviewer 4/4 PASS（propertySource 75 段/123 占位符为 config 章最长文件）。词数实测 2540/2484。⑤ 豁免警告 32 条（+1 新增 −5 消解，详见 reports/batch-B07.md）。冻结窗口遵守。config 章 current 7/15（47%）。
- B08（2026-11-21 完成）：validate 全量 81 文件 PASSED + 4/4 --mark-current 核销 + squash commit；进度 81/388（20.9%）。锚点注入 2 处（evaluatedExpressions/configurationProperties）+ 源内显式锚点 configurationPropertiesAccessorsStyle 保留；5 条既有豁免消解（config.adoc/whatsNew/introspectedAccessorsStyle/beanMappers×2）。reviewer 4/4 PASS（首轮 1 条为脚本对指令行 title 的误报，检查范围修正）。validate ⑦ 邻接违规 ×2 修复（占位符后漏空格）。词数实测 3400/3336。⑤ 豁免警告 27 条（−5 消解，详见 reports/batch-B08.md）。冻结窗口遵守。config 章 current 11/15（73%）。
- B09（2026-11-21 完成）：validate 全量 89 文件 PASSED + 8/8 --mark-current 核销 + squash commit；进度 89/388（22.9%）。锚点注入 5 处（aop/aroundAdvice/introductionAdvice/bootstrap/jmx）；aop ×3 豁免消解（whatsNew/annotationMetadata/factories 批间闭环）+1 新增（bootstrap→distributedConfiguration）。reviewer 8/8 PASS（脚本术语检查改为复用 validate ③ 同源 check_terms）。词数实测 2852/2835。⑤ 豁免警告 25 条（详见 reports/batch-B09.md）。冻结窗口遵守。**config 章 15/15 全部 current——config 全章译出**；AOP 章 3/10 起步。
- B10（2026-11-21 完成）：validate 全量 94 文件 PASSED + 5/5 --mark-current 核销 + squash commit；进度 94/388（24.2%）。锚点注入 4 处（lifecycleAdvice↔interceptorLifecycle 批内互引闭环 + retry/validation）；**retry 首轮漏注入被 reviewer 抓出后补齐**（唯一真缺陷）；validate 首轮 caching ③（补 CacheInterceptor（缓存拦截器）括注）与 retry ⑦（占位符后漏空格）修正。词数实测 3022/3002。⑤ 豁免警告 23 条（−2 消解，详见 reports/batch-B10.md）。冻结窗口遵守。AOP 章 8/10（80%）。
- B11（2026-11-21 完成）：validate 全量 101 文件 PASSED + 7/7 --mark-current 核销 + squash commit；进度 101/388（26.0%）。锚点注入 4 处（httpServer/runningSpecificPort 批间消解 +2 + routing/binding）+ **页内标题锚 [[_uri_path_variables]] 原位注入首实践**（PLAN §5.6）；httpServer ③ netty→Netty 误报修正（正文普通词物化）。词数实测 3270/3240。⑤ 豁免警告 24 条（−2 消解 +3 新增，详见 reports/batch-B11.md）。冻结窗口遵守。**AOP 章 10/10 全部 current——AOP 全章译出**；httpServer 章 5/15 起步。
- B12（2026-11-21 完成）：validate 全量 126 文件 PASSED + 25/25 --mark-current 核销 + squash commit；进度 126/388（32.5%，本工程最大批次）。锚点注入 4 处（jsonBinding 批内 5 文件闭环 + localeResolution/bindingUsingPOJOs/serializationUsingJacksonDatabind）；jsonBinding 漏锚点被 validate ⑤ 门禁抓出补齐 + ⑦ 邻接 ×1 修正。词数实测 3363/3336。⑤ 豁免警告 26 条（−1 消解 +3 新增，详见 reports/batch-B12.md）。冻结窗口遵守。httpServer 章 11/15 + jsonBinding 组 11 文件 current。
- B13（2026-11-21 完成）：validate 全量 143 文件 PASSED + 17/17 --mark-current 核销 + squash commit；进度 143/388（36.9%）。锚点注入 3 处（exceptionHandler 批内 errorFormatting 闭环 + form/formCapable 消解 whatsNew ×2）；validate 首轮 errorFormatting ⑦（占位符后漏空格）与 apiVersioning ③（宏路径误触 interceptor，补「（客户端拦截器配置）」括注）修正。词数实测 3122/3076。⑤ 豁免警告 27 条（−2 消解 +3 新增，详见 reports/batch-B13.md）。冻结窗口遵守。httpServer 组 46/101（46%）；errorHandling 组与 form 组全组 current。
- B14（2026-11-21 完成）：validate 全量 156 文件 PASSED + 13/13 --mark-current 核销 + squash commit；进度 156/388（40.2%）。锚点注入 5 处（filtermethods/httpServerFilter 批内闭环 + uploads/order 消解 whatsNew ×2 + filters）；transfers ⑦ 邻接 ×2（含加粗标记 `*响应式流*（`）修正。词数实测 3410/3402。⑤ 豁免警告 26 条（−2 消解 +1 新增，详见 reports/batch-B14.md）。冻结窗口遵守。httpServer 组 59/101（58%）；filters 子目录全组 current。
- B15（2026-11-21 完成）：validate 全量 169 文件 PASSED + 13/13 --mark-current 核销 + squash commit；进度 169/388（43.6%）。锚点注入 2 处（sessions 批内 websocketServer 闭环 + http3Server 消解 whatsNew）；byteBodySplitting/websocketClient ⑦ 邻接 ×3（占位符后漏空格）修正。词数实测 3457/3416。⑤ 豁免警告 31 条（−1 消解 +6 新增，详见 reports/batch-B15.md）。冻结窗口遵守。httpServer 组 72/101（71%）；byteBody 与 websocket 子目录全组 current。
- B16（2026-11-21 完成）：validate 全量 193 文件 PASSED + 24/24 --mark-current 核销 + squash commit；进度 193/388（49.7%）。锚点注入 8 处（threadPools/listener/cors/corsConfiguration/corsCrossOrigin* ×2/https/serverConfiguration，9 条豁免消解）；**回溯补注入 [[events]]**（B03 报告声称注入但实际缺失，本批 netty* 引用触发 validate ⑤ 硬拦后补齐）；⑦ 邻接 ×3 与 https ③ netty→Netty 修正。词数实测 3265/3193。⑤ 豁免警告 24 条（详见 reports/batch-B16.md）。冻结窗口遵守。httpServer 组 96/101（95%）；serverConfiguration 子目录全组 current。
- B17（2026-11-21 完成）：validate 全量 208 文件 PASSED + 15/15 --mark-current 核销 + squash commit；进度 208/388（53.6%）**过半**。锚点注入 5 处（httpClient 批间消解 ×3 + nettyHttpClient/jdkHttpClient 批间+批内闭环 + lowLevelHttpClient 批间消解 + clientStreaming 承接）；restore 译丢段门禁拦截 clientBasics 漏 callout（补齐）；clientPostRequests ⑦ ×1 修正。词数实测 2893/2870。⑤ 豁免警告 21 条（−6 消解 +3 新增，详见 reports/batch-B17.md）。冻结窗口遵守。**httpServer 章 101/101 全章译出**（第六个全章）；httpClient 章 9/26 起步。
- B18（2026-11-21 完成）：validate 全量 216 文件 PASSED + 8/8 --mark-current 核销 + squash commit；进度 216/388（55.7%）。锚点注入 2 处（clientAnnotation/proxyClient，4 条豁免消解）；**reviewer 段落对齐第三次拦截真缺陷**（proxyClient 尾段与 clientAnnotation 首段跨文件错位，互相归位）；clientParameters 上游 `////` 注释块逐字节保留（启发式 3 条误报已文档化）；proxyClient ⑦ ×1 修正。词数实测 3303/3282。⑤ 豁免警告 22 条（−4 消解 +5 新增，详见 reports/batch-B18.md）。冻结窗口遵守。httpClient 组 17/26（65%）。
- B19（2026-11-21 完成）：validate 全量 230 文件 PASSED + 14/14 --mark-current 核销 + squash commit；进度 230/388（59.3%）。锚点注入 3 处（clientFilter 批内闭环 + clientHttp3/contextPropagation 批间消解）+ 源内显式锚 certificates 保留（https ×2 消解）；restore 第 4 次拦截译丢段（clientFilter 漏 snippet 占位符）；nettyPooling ⑦ ×4、contextPropagation ⑦ ×2、certificates ③ classpath 修正。词数实测 3471/3424。⑤ 豁免警告 18 条（−4 消解，详见 reports/batch-B19.md）。冻结窗口遵守。**httpClient 章 26/26 全章译出（第七个全章）**；contextPropagation 组 2/2；cloud 章 1/17 起步。
- B20（2026-11-21 完成）：validate 全量 251 文件 PASSED + 21/21 --mark-current 核销 + squash commit；进度 251/388（64.7%）。锚点注入 7 处（cloudConfiguration/distributedConfiguration/distributedConfigurationVault/serviceDiscovery/serviceDiscoveryManual/serverlessFunctions 批间消解 7 条豁免 + clientSideLoadBalancing 批内闭环）；validate 逐个 --file **首轮 21/21 全绿（B01 以来首次批次内零修正）**；restore 第 5 次拦截真缺陷（Route53 两占位符丢右花括号，修复后全过）。词数实测 3512/3456（与 M1 inventory 一致）；段落 277。⑤ 豁免警告 11 条（−7 消解 +0 新增，详见 reports/batch-B20.md）。冻结窗口遵守。**cloud 章 17/17 全章译出（第八个全章）**；serverlessFunctions 组 3/4。
- B21（2026-11-21 完成）：validate 全量 286 文件 PASSED + 35/35 --mark-current 核销 + squash commit；进度 286/388（74.1%，剔 skipped 口径）。**全程最大批次（35 文件）逐组推进**；锚点注入 7 处（5 basename 片段锚 + 2 标题锚——sqlSupport 页内标题锚注入标题行之前；hibernateSupport/logging 消解 2 条豁免 + sqlSupport 批内闭环，groovy→cli +1 新增豁免）；restore 35/35 首轮全过（B20 回读习惯生效，零花括号缺陷）；validate 首轮 33/35（mongoSupport ③ Reactive Streams→响应式流物化、java9 ⑦ 占位符后漏空格），修复后全绿；reviewer 35/35 PASS 首轮零缺陷；占位符多重集校验发现 6 文件语序重排（合法）。词数实测 3078/2983（与 M1 inventory 一致）；段落 298。glossary +2（消息代理/发布者确认，现 25 术语）。⑤ 豁免 11→10 条（详见 reports/batch-B21.md）。冻结窗口遵守。**五个组全章译出（第九至第十三个全章）：serverlessFunctions 4/4、messaging、commandLineApps、configurations、logging**；languageSupport 章 8/50 起步。
- B22（2026-11-21 完成）：validate 全量 291 文件 PASSED + 5/5 --mark-current 核销 + squash commit；进度 291/388（75.4%，剔 skipped 口径）。锚点注入 0 处（registry 实测该 5 文件无登记引用）；validate 首轮 3/5（pythonRuntime ⑦ ×2、pythonThreading ⑦ ×1——行内码/占位符后紧跟全角开括号）修复后全绿；reviewer 5/5 PASS 首轮零缺陷。**glossary 滚动回流新错误模式**：新术语 visitor 收录触发既有文件 ③ ×3（evaluatedExpressions/annotationMetadata 宏路径误触补括注、classImport B06 旧译「访问器」统一为「访问者」）。词数实测 3045/3048（M1 值 3057/3062，口径基数差异以实测为准）；段落 104。glossary +6（访问者/装饰器/GIL/上下文池/虚拟线程/仪表，现 31 术语）。⑤ 豁免维持 10 条（0 消解 0 新增）。冻结窗口遵守。python 子章 6/24（B23–B25 继续 18 文件）；languageSupport 章 13/50（26%）。
- B23（2026-11-21 完成）：validate 全量 297 文件 PASSED + 6/6 --mark-current 核销 + squash commit；进度 297/388（77.1%，剔 skipped 口径）。锚点注入 2 处，**均为页内标题锚且批内闭环**（[[standardTypes]]/[[runtimeTypes]] 注入各自标题行之前——首轮曾误按 basename 锚置文件首行，核对 registry title 后纠正，教训：注入前必须核对条目 title 是否为空）；validate 首轮 2/6（⑦ 邻接 ×4）修复后全绿；reviewer 6/6 PASS 首轮零缺陷；restore 6/6 首轮全过。词数实测 3353/3378（与 M1 inventory 一致）；段落 103。⑤ 豁免 10→11 条（+1 新增 interfaces→generatedClasses，B24 消解）。冻结窗口遵守。python 子章 12/24；languageSupport 章 19/50（38%）。
- B24（2026-11-21 完成）：validate 全量 302 文件 PASSED + 5/5 --mark-current 核销 + squash commit；进度 302/388（78.1%，剔 skipped 口径）。锚点注入 1 处（[[generatedClasses]] 页内标题锚，title='Nested Classes'，注入 `== 嵌套类` 之前；B23 title 字段教训落实）；validate 首轮 3/5（⑦ 邻接 ×2）修复后全绿；reviewer 5/5 PASS 首轮零缺陷；restore 5/5 首轮全过。词数实测 3170/3224（M1 值 3199/3257，以实测为准）；段落 93。⑤ 豁免 11→11（−1 消解 interfaces→generatedClasses +1 新增 javaInterfaces→extendingJavaClasses，B25 消解）。冻结窗口遵守。python 子章 17/24；languageSupport 章 24/50（48%）。
- B25（2026-11-21 完成）：validate 全量 309 文件 PASSED + 7/7 --mark-current 核销 + squash commit；进度 309/388（80.1%，剔 skipped 口径）。锚点注入 2 处（[[extendingJavaClasses]] 标题锚消解 B24 豁免 + [[moduleScripts]] basename 锚**消解既有豁免** routing→moduleScripts）；validate 首轮 4/7（⑦ 邻接 ×3 + **④ 标题未译 ×2**——Chrome Inspector/Debug Adapter Protocol 补译名括注）修复后全绿；reviewer 7/7 PASS 首轮零缺陷；restore 7/7 首轮全过；asyncAwait 11 处 snippet:: 逐字节保留。词数实测 2996/3007（M1 值 3070/3096）；段落 111。⑤ 豁免 11→11（−2 消解 +2 新增 asyncio{Networking,Streaming}，B26 消解）。冻结窗口遵守。**python 子章 24/24 全章译出（第十四个全章）**；languageSupport 章 31/50（62%）。
- B26（2026-11-21 完成）：validate 全量 323 文件 PASSED + 14/14 --mark-current 核销 + squash commit；进度 323/388（83.7%，剔 skipped 口径）。锚点注入 2 处（[[asyncioNetworking]]/[[asyncioStreaming]] 标题锚，前者消解豁免、后者含 asyncioUnsupported 批内闭环）；**占位符多重集校验在 restore 前拦截 2 处真缺陷**（原文复指处误重复占位符，新错误模式）；validate 首轮 11/14（⑦ ×3，含中英文缺空格变体）修复后全绿；reviewer 14/14 PASS 首轮零缺陷；asyncioNetworking 116 占位符/1215 词为 python 章最重。词数实测 3407/3379（M1 值 3439/3416）；段落 160。⑤ 豁免 11→11（−2 消解 +1 新增 kotlin→cli）。冻结窗口遵守。**kotlin 子章 14/14 全章译出（第十五个全章组）**；asyncio 组 6/6 译出；languageSupport 章 45/50（90%）。
- B27（2026-11-21 完成）：validate 全量 340 文件 PASSED + 17/17 --mark-current 核销 + squash commit；进度 340/388（88.0%，剔 skipped 口径）。锚点注入 6 处（[[graal]] 标题锚消解既有豁免 + endpointConfiguration/healthEndpoint basename 锚 + providedEndpoints/beansEndpoint/infoEndpoint 标题锚，多数批内闭环；**beansEndpoint/infoEndpoint 首轮误置文件首，自查 registry title 后纠正——B23 教训二次生效**）；validate 首轮 13/17（⑦ ×5，URL 宏直贴汉字变体 4 处）修复后全绿；reviewer 17/17 PASS 首轮零缺陷；graalServices 78 段/761 词为批次最重。词数实测 3469/3399（M1 值 3538/3478）；段落 273。⑤ 豁免 11→11（−1 消解 graal +1 新增 stopEndpoint，B28 消解）。冻结窗口遵守。**graal 组 3/3 译出；languageSupport 章 49/50（98%，仅剩 overloads@B32）**；management 章 12/27（44%）。
- B28（2026-11-21 完成）：validate 全量 361 文件 PASSED + 21/21 --mark-current 核销 + squash commit；进度 361/388（93.5%，剔 skipped 口径）。锚点注入 8 处（[[cli]] 标题锚消解既有豁免 ×2 + caches/metrics basename 锚 + environment/loggers/refresh/routes/stop 标题锚批内闭环）；validate 逐个 --file **首轮 21/21 全绿（与 B20 并列批次内零修正纪录）**；reviewer 21/21 PASS 首轮零缺陷；createProject 51 段/883 词批次最重（5×5 命令大表+单元格内嵌代码块）。词数实测 3023/2955（与 M1 inventory 一致）；段落 213。**⑤ 豁免 11→7（−4 消解 +0 新增）：剩余 proxy（B29）+ i18n（M3）+ breaks ×3（B32）+ 裸锚点 ×2（M3）——清零在射程内**。冻结窗口遵守。**management 章 27/27 全章译出（第十六个全章）**；cli 章 3/10 起步。
- B29（2026-11-21 完成）：validate 全量 375 文件 PASSED + 14/14 --mark-current 核销 + squash commit；进度 375/388（97.0%，剔 skipped 口径）。锚点注入 5 处（[[proxy]] basename 锚消解既有豁免 jdkHttpClient→proxy + compilerArch/annotationArch/gradleReload basename 锚 + ideReload 标题锚批内闭环；**annotationArch 首轮漏注入，锚点 grep 核对环节发现后补齐**——B16 教训复用）；validate 首轮 9/14（⑦ ×9 + ③ visitor ×3——TypeElementVisitor 宏触发，补「类型元素访问者」括注）修复后全绿；reviewer 13/14——唯一 FAIL 为 xref 目标顺序的合法语序重排（多重集一致，按 B21 口径判定非缺陷）；commands 38 段/564 词批次最重（7 组命令表格）。词数实测 3252/3217（M1 值 3257/3226）；段落 191。⑤ 豁免 7→6（−1 消解 +0 新增）。冻结窗口遵守。**cli 章 10/10 全章译出（第十七个全章）**；i18n 组 2/2；appendix 章 4/12。
- B30（2026-11-21 完成）：validate 全量 379 文件 PASSED + 4/4 --mark-current 核销 + squash commit；进度 379/388（98.2%，剔 skipped 口径）。锚点注入 2 处（[[containerArch]] basename 锚批内闭环 + [[iocArch]] 标题锚批内闭环；**iocArch 首轮误置标题之后段落前，reviewer 拦截后纠正——B23/B27 教训第三次生效**）；**⑤ 硬拦 1 处——[[config]] 锚点在 B09 已译 config.adoc 中缺失，首引即触发，回溯补注入（B16 [[events]] 先例第 2 次）**；validate 首轮 ⑦ ×5（URL/XREF 宏直贴汉字）修复后全绿；reviewer 4/4 PASS（xref 多重集口径）；aopArch 50 段/1212 词批次最重。词数实测 3390/3371（M1 值 3401/3387）；段落 146。⑤ 豁免维持 6 条（0 新增 0 消解）。冻结窗口遵守。**architecture 组 6/6 译出**；appendix 章 8/12。
- B31（2026-11-21 完成）：validate 全量 382 文件 PASSED + 3/3 --mark-current 核销 + squash commit；进度 382/388。锚点 0 处（languageSupport/serverlessFunctions 引用锚点均在位，落盘即闭环）；faq 首轮 ⑦ ×1 修复后全绿；reviewer 3/3 PASS。词数实测 960/955（与 M1 inventory 一致）；段落 44。⑤ 豁免维持 6 条。冻结窗口遵守。appendix 章 11/12（仅剩 breaks）。
- B32（2026-11-21 完成，**M2 收官**）：validate 全量 **384 文件 PASSED** + 2/2 --mark-current 核销 + squash commit；**386 个 .adoc 全部处置完成（384 译出 current + 2 skipped 纯 include 壳文件；manifest 388 = 384 current + 2 skipped + 2 missing toc.yml）——全库 .adoc 初译完成**。锚点注入 1 处（[[breaks]] 标题锚）；breaks 首轮 ④ ×2（模块名标题补译名括注）+ ⑦ ×4 修复后全绿；reviewer 2/2 PASS（breaks 145 译段全对齐）；breaks 129 占位符/2908 词/166 段为全库单文件之最。词数实测 3181/3177（M1 值 3183/3180）；段落 181。**⑤ 豁免 6→3 条：breaks ×3 随落盘消解；剩余 i18n（M3 专项）+ 裸锚点 ×2（M3）**。冻结窗口遵守。**唯一遗留：toc.yml/toc-python.yml（manifest missing，M1 切分未排批）——M3 专项翻译 76 条导航标题 + 结构校验**。十七个全章全部 100% 见 reports/progress.md。

## 硬性纪律（每批次必守）

1. 认领批次先在本表改状态为 in-progress；同一文件严禁两个 agent 并发写（agent 并发上限 = 串行 1）
2. 批次进行期间为冻结窗口：禁止 sync --apply（初译期本就被门控禁用）；检测到的变更记录于本表备注
3. SOP 按 PLAN §5.1 七步走：protect → translator → restore → reviewer 五项 → validate 全绿 → --mark-current 核销 → squash commit + 批次报告
4. 术语先写回 glossary.yml 再继续；banned 0 命中是硬门禁
5. 被引用标题按 config/anchor-registry.yml 原位注入 [[原锚点]]
6. 每批次 squash commit（message 含批次号/段数/词数/上游日期）+ reports/batch-<N>.md 报告
7. 收尾更新本看板与 docs/handoff-latest.md
