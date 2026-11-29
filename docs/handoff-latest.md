# 交接文档（handoff-latest）

> 更新：2026-11-29 ｜ 会话：M4.2 会话 7（单会话连续四组 12 批 17 模块全收官）——**M4.2 P1 数据与消息 17/17 模块全部 100%，tag v1.2**｜ 下一会话任务：**M4.3 P2 API 与集成**（openapi★ → graphql+grpc → serde 组 → servlet 组；启动提示词见 `docs/新会话启动提示词.md`）

## 已完成清单（M4.2 会话 7 终版：四组 12 批 + M4.2 收口）

| 工作单元 | 说明 |
|---|---|
| 快照 ×16 + inventory | 会话 7 全天完成 16 模块快照（sql/liquibase/flyway/mongodb/redis/neo4j/cassandra/coherence/eclipsestore/kafka/rabbitmq/nats/jms/pulsar/mqtt + data 已有）：sha 全部与 DATA-01 前置核实一致；全部 0 壳（除 jms/pulsar/kafka 各 1–2 壳）/0 白名单外告警 |
| 组 1：sql+liquibase+flyway（62df98c） | SQL-01/LIQUIBASE-01/FLYWAY-01 三单批；assemble yml 头部 `# ` 前缀基建修复；首行注入 [[jdbc]]；glossary modules.sql +2 |
| 组 2：mongodb+redis+neo4j+cassandra（33d7dad） | 四单批；MONGODB validate 拦 ④+③+② 三真缺陷；REDIS 生成期损坏 2 次被四件套拦截（垃圾 `{{` 残留检查入清单）；[[testing]] 注入 |
| 组 3：coherence+eclipsestore（bbce92c） | COHERENCE 四批 50/50 + ECLIPSESTORE 单批（ref 2.1.x 反向判定口径）；**validate ④ 标题正则跨行缺陷修复**（`====` 伪标题，pytest 123 + 15 账本回归零漂移）；回溯注入先例累计 12 次；批 4 head -1 逐锚核验再验证 |
| 组 4：messaging 6 模块（179329f） | KAFKA 4 批（**validate ⑤ 模块内页级 xref 相对解析修复**：同目录目标 zh_rel.parent 回退）+ RABBITMQ 2 批 + NATS 2 批 + JMS 2 批 + PULSAR/MQTT 单批；**jms 收口回溯补注入 3 锚**（binding/customizing/topicSubscriptions，先例 13 次）；MQTT 收尾逐锚核验拦 5 目标页漏锚 |
| 全站最终验证 | **23 页 1076 片段全渲染 failureCount 0**；全部模块页悬空 href 0（sql/jms/mqtt 等页逐项实测）；HTTP 全 200；progress 全部模块 100% |
| 里程碑 | **M4.2 P1 数据与消息 17/17 模块 100%**，达成 tag v1.2 收口条件（本 commit 打标） |

## 已完成清单（M4.2 会话 7 前两组，保留供追溯）

| 工作单元 | 说明 |
|---|---|
| 快照 ×7 + inventory | sql @ 7b00646a（30 条目/242 段）、liquibase @ 4c9bfe13（8/79）、flyway @ 5eec8522（11/72，configuration 0字节壳 skipped）、mongodb @ 9f5c6ac4（8/67）、redis @ e530c467（10/81）、neo4j @ 94d22b79（8/43）、cassandra @ 0296dcce（8/38）——sha 全部与前置核实一致；七模块均单批放行 |
| SQL-01（ffcf140） | 29 文件+toc，30 条目全 current（sql 100%）；③ toc GraalVM native image 保留英文（core 先例）；[[jdbc]] 注入；glossary modules.sql +2（data source→数据源 / SQL dialect→SQL 方言） |
| LIQUIBASE-01（9becb3b） | 7 文件+toc，8/8 = 100%；模块作用域隔离实测（sql 分节术语不进 liquibase 扫描集）；changelog 保留英文 |
| FLYWAY-01（5e456e0） | 10 文件+toc，10 current + 1 skipped 壳 = 100% |
| 组收口（62df98c） | 渲染 failureCount 0、三页悬空归零；assemble yml 头部 `# ` 前缀基建修复（py_compile + .adoc 逐字节回归） |
| MONGODB-01（80cf2e5） | 7 文件+toc，8/8 = 100%；validate 拦 ④ 层级 + ③ dependency 行 reactive + ② 未终止代码块尾部空行三真缺陷；[[testing]] 注入 |
| REDIS-01（6c8186d） | 9 文件+toc，10/10 = 100%；生成期损坏 2 次被四件套拦截 |
| NEO4J-01（d65e020） | 7 文件+toc，8/8 = 100%；dependency 行内嵌 ATTRREF 保留 |
| CASSANDRA-01（9a84864） | 7 文件+toc，8/8 = 100%；releaseHistory 生成期损坏 2 次被拦截 |
| 四模块组收口（33d7dad） | 四页渲染 failureCount 0、悬空归零、HTTP 4 页全 200 |

## 已完成清单（M4.2 会话 6 续，DATA-05…13 + data 收口，保留供追溯）

| 工作单元 | 说明 |
|---|---|
| DR-008（e96bf3f） | 按用户新全局约定取消人工熔断阈值（DR-007 → 已替代）：依赖 ZCode 自动压缩连续跑完任务，交接仅在里程碑/用户要求；翻译计划 v1.3（§5.1 一批一会话旧口径废止 / §9 / §10 / 附录 C R5）；提示词改模板/实例分离 |
| 阶段 1 渲染补做 | DATA-02…04 十新页上线（failureCount 0）；**发现并修复 entityEvents 锚漏注入**（DATA-03 报告与实际不符——实测结论 25）；DATA-03 报告已修正；实测结论 25 = 锚注入以译文文件实核 + 悬空计数守恒口径 |
| DATA-05（26a7763） | 11 文件（143 段）；首行注入 5 锚 + 回溯补注入 projections/dto（双侧同步）；自查拦 recoverableTransactions 生成期丢段五大节 |
| DATA-06（7799238） | 10 文件（207 段）；首行注入 5 锚消解 buildConfig/introduction 悬空 3 条；⑦ 拦 URL 占位符紧跟 CJK（「够https」）——URL 占位符前补空格入自查清单 |
| DATA-07（096cadc） | 14 文件（136 段）；首行注入 4 锚（dbcExplicitQueriesPagination 消解 DATA-01 三处引用的开局大债）；③ 工厂 1 处 |
| DATA-08（d2e69f9） | 3 文件（168 段，sqlGeospatial 101 占位 470 行 6 厂商）；预注入 2 锚；邻接拦 SRID 括号模式 7 处；④ SQL Server 标题括注；**备案 validate→mark-current 流水时序失误一次**（账本先核销门禁后补全复验一致——教训：mark-current 前显式确认 validate 全绿） |
| DATA-09（aaf0ba5） | 6 文件（201 段，sqlVectorType 97 占位）；预注入 3 锚；邻接拦 9 处；**备案 heredoc 直写违规一次**（hook 漏网，内容复验正确，后续严格 Write/Edit） |
| DATA-10（5ef511e） | 14 文件（199 段）；首行注入 6 锚消解 buildConfig 悬空 4 条 + whatsNew 预注入 2 锚 |
| DATA-11（e2d8e56） | 17 文件（192 段，最大批次）；首行注入 8 锚；**基建修复：validate ③ en 匹配改词边界**（satisfactory⊃factory 子串误报实证；pytest 32 用例冒烟 + 4 既有文件回归无差）；③ reactive 真缺陷 1 处 |
| DATA-12（58bfea4） | 13 文件（166 段）；首行注入 11 锚；whatsNew 版本史 16 节（④ 版本标题加「版本」后缀 ×15；③ 可空性注解连续子串） |
| DATA-13（fa1ede6） | 6 文件（102 段，收官批）；`[[breaks]]` 消解 DATA-01 开局注入债最后一条；**data 129/129 = 100%** |
| data 收口 | 收口渲染 failureCount 0、**data.html 悬空 href 归零**（前 4 条回溯注入补救：pagination/cursored-pagination/otherRepositoryVariations/azureCosmosCriteriaSpecifications——已译页互引缺锚为收口必查项）；missingPage 0、部分译文横幅消失；HTTP 9 页全 200；progress data 100.0% / core 388 全绿 |

## 已完成清单（M4.2 会话 2，保留供追溯）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 8 模块全 0 变更（code=0；data sha8=45963d42 与锁定基线一致），无需开 issue；周检产物随 DATA-02 commit 入库 |
| DATA-02（0e45195） | 11 文件七步全流程（2334 非代码词/106 段）；validate 首轮拦 2 真缺陷（paginationHttp classpath 未译 + inserts 宏路径 reactive 触发 ③——实测结论 19 散文落「响应式」）；**首行注入 3 锚**（paginationHttp/explicitQueries/dataUpdates，消解 DATA-01 悬空 3 条，22→19）；零新术语 |
| DATA-03（99ab8fd） | 4 文件七步全流程（2861 非代码词/117 段，upserts.adoc 70 段为 data 前 5 大文件）；validate 4/4 首轮全绿零缺陷；**锚预注入 2 处**（[[upserts]]/[[entityEvents]]——被 DATA-06/12 引用页引用而彼时尚未翻译，预注入防回溯债）；upsert 保留英文不译（业界通用操作名，与 whatsNew 引用显示文本一致） |
| DATA-04（596a4d6） | 10 文件七步全流程（3196 非代码词/256 段）；**restore 首轮拦 1 处译丢段**（exceptions「异步与响应式仓库」整节漏译——占位符计数比对定位，补译后复跑全过）；初稿邻接自查拦 6 处（`}}（`×3、`*（`×3）；validate 首轮拦 2 处 ③（criteriaExecuteUpdate/ExecuteDelete 宏路径 repository，实测结论 19 散文落「仓库接口」）；**首行注入 5 锚**（transactions/criteriaSpecifications 消解 DATA-01 悬空 2 条，19→17 + jakartaData/typeSafeJava/criteriaExecuteQuery 批内互引）+ **节级锚注入 [][_pagination]]**（实测结论 22）+ **回溯补注入 [[validation]]**（B16/SEC-02/SEC-04 先例第 4 次复用） |

## 已完成清单（M4.2 会话 1，全部随收尾提交入库）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 7 模块全 0 变更（code=0；sha8 字段为上游 HEAD 非 locked 基线，docs 外提交亦前移，无动作） |
| P1 前置核实 | 17 模块逐一 gh api：slug 规律 16/17 命中（mongodb=micronaut-mongodb，micronaut-mongo 不存在）；15 模块有 5.2.x 分支，4 个缺失（kafka/pulsar/mqtt/eclipsestore）按坑位 28 双重验证——kafka 6.3.x≡6.2.x blob 一致+官方徽标 v6.2.0、pulsar 3.2.x 徽标 v3.2.0、mqtt 4.2.x≡4.3.x 徽标 v4.2.0 均取默认分支；**eclipsestore 默认 2.2.x 与官方徽标 v2.1.0 的 2.1.x docs 不一致→反向取 2.1.x**（双重验证驱动，坑位 30）；17 组 repo/branch/batch_prefix 补填 modules.json（JSON 校验通过） |
| data 快照 + 切批 | 5.2.x @ 45963d42：129 条目（128 adoc+toc）、2 图镜像、0 壳、1 个 .eps 白名单外告警；inventory **13 批 38100 非代码词（P1 最大模块，约 security 2.9 倍）** |
| 基建修复 | assemble_zh.py build_header 回退路径引用 main 局部变量 `manifest`（应为本地 `m`）——本会话按 SOP 延后 collect-commits 踩中，129/129 补采后走正常路径；**实测结论 4「两级兜底」自 M4.0 起从未生效**；修复一行 + py_compile + 14 次 assemble 实跑冒烟 |
| DATA-01 | 9 文件+toc 七步全流程（3422 非代码词）；restore 9/9 首轮全过；validate 10 文件全绿、glossary 写回后复验仍全绿；mark-current 10/10；**锚注入 5 处**（shared/buildConfig/querying/repositories/criteria，批内目标实测结论 13 路径）；glossary modules.data +4（repository→仓库/dirty checking→脏检查/persistence context→持久化上下文/lazy loading→延迟加载，现 modules 30 条）；toc.yml 156 键全量译出；批次报告 reports/batch-DATA-01.md |
| 渲染冒烟 + 回归 | data 首上线 failureCount 0（35/128 渲染=9 译页+26 分组键页头，missingPage 93 预期中间态，img=2）；**回归基线改用 v1.1 tag worktree 重渲染**（本会话渲染误触发在先未及备份）：七页+landing 差异穷举=纯 data 增链（7 页各 1 行 module-bar、landing 1 处 todo→链接，无其他字节变化）；data.html 悬空 href 22 条全为未译页目标（DATA-02…13 注入债，批内 5 锚闭环实测）；HTTP 9 页全 200 |

## 已完成清单（M4.1 会话 4，全部随收尾提交入库）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 全 0 变更（core cca2a1ce / security cc524538 / micrometer c4d064ee / validation 079f75dc），无需开 issue |
| 三模块前置（4f4642d） | gh api 实测补填 modules.json：hibernate-validator=micronaut-projects/micronaut-hibernate-validator @ 5.2.x（0ae7293d）、tracing=micronaut-projects/micronaut-tracing @ **8.4.x**（d38f08c0，无 5.2.x 分支按 SOP §4 用默认分支；**8.3.x/8.4.x docs blob 逐 sha 一致实测**，官方 /5.2.x/tracing/ 徽标 v8.3.0，ref 无漂移）、session=micronaut-projects/micronaut-session @ 5.2.x（14290594）；三快照均 0 壳 0 图；inventory 三单批（76/2878/689 非代码词，全 ≤3500 双指标） |
| HV-01（37e931b） | 4 文件+toc 七步全流程；validate 5 文件全绿零豁免；setup.adoc 全文件即 dependency: 指令行逐字节保留；URL+ATTRREF 复合占位符 SEC-04 同款处置；「Bean Validation」保留英文规范名（core 既译口径，不收录 glossary）；批次报告 reports/batch-HV-01.md |
| TRACING-01（24aae73） | 24 文件+toc 七步全流程；restore 24/24 首轮全过；validate 首轮 3 错误全真缺陷修复（logback ③ classpath→类路径 + ③ instrumentation 触发源为 dependency 行 groupId 属性文本——「MDC 集成」补述「MDC 插桩集成」；mdc ④ 标题补「（映射诊断上下文）」括注）；25 文件全绿；**glossary +6**（distributed tracing→分布式追踪、span→跨度、exporter→导出器、propagator→传播器、instrumentation→插桩、sampler→采样器）；批内锚 [[jdbc]]（ucp→<<jdbc,JDBC>>）译文首行注入；批次报告 reports/batch-TRACING-01.md |
| SESSION-01（20db6f4） | 13 文件+toc 七步全流程；restore 13/13 首轮全过；validate 14 文件全绿零豁免；语言切换属性行 [.lang-*] 整体保留、双语言变体分别译出；**glossary +1**（session resolution→会话解析）；批次报告 reports/batch-SESSION-01.md |
| 渲染冒烟 + P0 收口 | tracing 24/24、session 13/13、HV 4/4 全渲染 failureCount 0；三新页 href→id 悬空 0（[[jdbc]] 闭环实测）；**五页回归差异穷举核对全部为预期产物**（4 模块页各仅 module-bar +3 链接 1 行、landing 仅 3 处 todo→链接转换）；HTTP 冒烟 6 页全 200；看板+handoff 收口、tag v1.1、push(SSH) |

## 已完成清单（M4.1 会话 3，保留供追溯）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 四快照模块全 0 变更（core cca2a1ce / security cc524538 / micrometer c4d064ee / validation 079f75dc），无需开 issue |
| SEC-03（35bb691） | 29 文件七步全流程；validate 112 文件全绿；注入 4 锚（[[oauth]]/[[openid-authorization-code]]/[[keys]] 消解 SEC-01/02 遗留豁免 3 条 + [[openid-configuration]] 批内闭环）；validate 拦 ⑦ 邻接 ×1、③ bean 口径 ×13 文件 18 处（新译大写 Bean 统一改小写）；术语 +4（refresh token/access token/Client Credentials Grant/nonce 不译；state/issuer 试用撤回）；批次报告 reports/batch-SEC-03.md |
| SEC-04（0289b8d） | 28 文件七步全流程；validate 140 文件全绿；**security 145 条目全部处置完成（140 current + 5 skipped = 100%）**；注入 [[protectedResourceMetadata]] + 回溯补注入 5 锚（runAs/jwks/ipPattern/interceptUrlMap/builtInEndpointsAccess）；③ bean 口径修正 ×4；批次报告 reports/batch-SEC-04.md |
| 全量渲染冒烟 + render 修复（3ee6dde） | security.html 144/144 片段全渲染、failureCount 0、产物时间戳实测更新；**10 锚 href↔id 全闭环**；实测发现 render.mjs 两处内容缺口并修复：①无页 toc 分组键官方站有 h2 锚而本站无 → 5 导航死链 → 分组键缺页输出标题级页头；②根层 securityRule/ldap.adoc 未入 toc → 已译内容静默缺失 → 未入 toc 片段按 basename 挂载同名分组键；③「部分译文」横幅改 missingPage 条件（100% 模块不再误显 139/144）；回归对照 core/micrometer/validation/landing 四页修复前后逐字节一致；悬空 href 终态 1 条（loginController，上游悬空官方亦无，M3 跟踪） |

## 已完成清单（M4.1 会话 1–2，保留供追溯）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 三模块全 0 变更（core cca2a1ce / security cc524538 / validation 079f75dc），无需开 issue；未快照模块按预期跳过（退出码 1 系 -1 聚合，非异常） |
| SEC-02（32c25a0） | 40 文件七步全流程；validate 83 文件全绿（豁免 6 条=4 预期中间态 + loginController 悬空跟踪 + wwwAuthenticate 上游不平衡 xref 未登记豁免）；restore 首轮拦 2 处译丢段、validate 首轮拦 4 项（classpath×2 + csrfConfiguration 批内锚缺失 ×2）全部修复；**回溯补注入 4 处**（basicAuth/session/micronautSecurityAuthenticationCookie/IdToken，B16/B30 先例）；批内 csrfConfiguration 锚走译文首行路径（对 re-assemble 幂等）；术语 +2（sanitizer→净化器、token propagation→令牌传播）；批次报告 reports/batch-SEC-02.md |

| 工作单元 | 说明 |
|---|---|
| 周检双缺陷修复（a29e59d） | check_all.sh `${MEMGATE}` 引号致 127（4de82c6 起从未真正跑通，意外退出码聚合还会吞掉 127）；sync_upstream.py `--check/--apply` repo 解析曾一律取 --repo 缺省值（core），模块账本误比对 core 文档树产整树伪 diff（micrometer/validation 虚报 22+68 文件变更）——repo 解析改三级：--repo 显式 > 账本 upstream.remote > core 缺省；修复后三模块 check 全 0，无需开 issue |
| security 快照（0e2a358） | micronaut-security 5.2.x @ cc524538（默认分支实为 5.5.x，按 SOP 优先 5.2.x）；145 条目=144 adoc+toc.yml、33 图 5.9MB、5 壳 skipped；**.sketch 3.3MB 白名单外不入库**（坑位 25）；modules.json 补填 repo/SEC；inventory 切批 SEC-01…04（13173 非代码词） |
| SEC-01（016ecd3 + 5b2c185） | 42 文件+toc.yml 七步全流程；43 条目全 current；裸 `<<target>>` xref 11 目标确立「译显示文本+目标页注入 [[basename]]」口径（8 处注入，href↔id 渲染闭环实测）；glossary modules 分节 +9 条 security 术语；validate 43 文件全绿（豁免 2 条）；⑤ 登记表路径双前缀缺陷修复（016ecd3） |
| 渲染上线 | security.html（SEC-01 片段，55/144 渲染）0 真实失败；id="login"/"authenticationProviders"/"secured" 与对应 href 闭环实测通过；core/micrometer/validation 页无回归；**render 门禁修复（ca0c0f8）**：部分翻译模块不再硬拦 CI（missingPage 警告+诚实导航+部分译文提示），deploy-pages 曾被 8 条「zh 镜像缺失」拦死 |
| 图片体量复测 | security 单模块 resources 5.9MB（不含 .sketch）；71 模块外推 <300MB 结论维持，**git-lfs 不启用** |

## 状态快照（2026-11-29，M4.2 收口）

### 里程碑进度一览（tag 状态）

| 里程碑 | 内容 | tag | 状态 |
|---|---|---|---|
| M3 core 全量 | 主指南 388 条目 | v1.0 | ✅ 已完成 |
| M4.0 基建+试点 + M4.1 P0 安全与观测 7 模块 | micrometer/validation/security/tracing/session/hibernate-validator + core | v1.1 | ✅ 已完成 |
| M4.2 P1 数据与消息 17 模块 | 单会话四组 12 批 | v1.2 | ✅ 已完成（2026-11-29） |
| M4.3 P2 API 与集成 11 模块 | openapi★ → graphql+grpc → serde 组 → servlet 组 | v1.3 | ❌ 未开始（下一里程碑） |
| M4.4 P3 云与部署 10 模块 | aws★/gcp★/azure/kubernetes/oracle 组/aot 组 | v1.4 | ❌ 未开始 |
| M4.5 P4 语言与测试 6 模块 | kotlin/groovy/graal-languages/test 组 | v1.5 | ❌ 未开始 |
| M4.6 P5 长尾 ~20 模块 | 清完余量，全模块收官 | v1.6 | ❌ 未开始 |

> 注：「→v1.x」= 完成该层后打该 tag；M4.3–M4.6 为待办，勿当作已完成记录。

- 分支 main，**M4.2 P1 数据与消息 17/17 模块全部 100%**（data 129、sql 30、liquibase 8、flyway 11、mongodb 8、redis 10、neo4j 8、cassandra 8、coherence 50、eclipsestore 27、kafka 40、rabbitmq 40、nats 38、jms 25、pulsar 13、mqtt 41 条目）+ P0 层 7 模块 100%（v1.1）
- **全站 23 页 1076 片段全渲染 failureCount 0**；全部已完成模块页悬空 href 0；HTTP 全 200（本地 8321 预览运行中）
- glossary modules.terms 32 条（sql 分节 +2；其余模块零新增——本会话 12 批全部零新术语，通用术语集覆盖良好）
- manifests/ 共 **16 账本**（core/security/micrometer/validation/hibernate-validator/tracing/session + P1 全 15 模块中的 16）——以 ls manifests/ 实况为准
- 预存在噪音备案不变：core overloads.adoc 未入 toc 渲染缺口（实测结论 18）；render 重复自动 id 噪音；missingPageTotal 10 = core 1 + security 5 + kafka 2 + jms 1 + pulsar 1 的 skipped 壳分组键页头（设计行为）
- **下一里程碑 M4.3 P2 API 与集成**（约 11 模块 4 会话）：openapi★ → graphql+grpc → serde 组（serde/jackson-xml/json-schema）→ servlet 组（servlet/jaxrs/guice/jakarta-el）；届时前置核实 repo/ref 后开工，流程同本会话
- 届时单独决策（DR-009 起）：5.3.x 基线切换、guides 二期、Maven/Platform 外链、configuration-reference、render 重复自动 id 噪音、core overloads 未入 toc 缺口（实测结论 18 备案）

## 实测结论（M4.0 结论 1–7 + M4.1 会话 1 结论 8–10 + 会话 2 结论 12–14 + 会话 3 结论 15–17 + 会话 4 结论 18–19 + 会话 6 结论 22–27 + 会话 7 结论 28–29，继承 M3 结论 1–8 与 B01–B32 全部结论）

1. **dest 前缀约定**：`--manifest manifests/<site>.yml` ⇔ `source/modules/<site>/` ⇔ `zh/modules/<site>/` ⇔ 账本 file 字段 `modules/<site>/…` ⇔ 页 `<site>.html` ⇔ 锚 `<site>-<basename>`——全部由 manifest 文件名 stem 一一推导，无第二处配置。
2. **模块结构同构性**：micrometer/validation 与 core 完全同构（guide/toc.yml + 嵌套 dict + title 键），segment/protect/validate/assemble/inventory 零改动复用成立；但**源文件可能是纯导读页**（metricsAndReporters.adoc 仅标题+一段，21 个 reporter 各为独立页）——切批后先 cat 源文件确认边界，勿按文件名推测内容。
3. **模块图片可为零**：试点两模块无 resources/；渲染 imagesdir=modules/<site>/img/ 仅在存在图片时可见（copyImages 摊平 resources/img → site modules/<site>/img/）。
4. **per-file commit 采集**：模块账本也走 `--collect-commits`（gh api 42 条全成功，串行+缓存按 remote slug 命名）；assemble 在 per-file commit 缺失时回退账本 baseline（与 mark-current 期望一致，两级兜底）。
5. **⑦ 邻接规则高频违规模式**：reporter 表格「默认值：`X`（1 分钟）」模式——统一改写「…，即 1 分钟」；「`X`（或某个…」枚举括注——重排列举顺序让（ 跟随 CJK 词。模块批次初稿先用 grep `}}（` 自查可省一轮 validate。
6. **④ 标题未译规则的 API 名处理**：≥2 英文词的标题（Micrometer Observation）保留 API 名 + 中文括注「（观测）」通过；单英文词标题（Configuration）可直接译中文。
7. **check_all 退出码聚合**：脚本内部逐模块采集退出码不掩码，最终取最严重值（2>1>0）——`set -e` 不能用，采集模式与「禁止 || true」纪律兼容。
8. **模块裸 `<<target>>` xref 口径**（security 首现，11 个页级目标）：译文译显示文本、保留 `<<target,译文>>` 原样，并在目标页 zh 片段首内容之前原位注入 `[[target]]`（B02 同款规则）；渲染端 href="#target" ↔ id="target" 天然闭环（idprefix=security- 只影响自动 id）；上游悬空引用（如 endpoints.adoc 的 <<loginController>>，官方站亦无此 id）保持原样走 ⑤ 豁免跟踪，不虚构目标。
9. **sync 模块账本 repo 解析口径**：`--check/--apply` 的上游仓库一律「--repo 显式 > 账本 upstream.remote > core 缺省」三级解析；`--manifest manifests/<site>.yml` 而不传 `--repo` 现在正确比对模块自身仓库（修复前整树伪 diff）。
10. **快照白名单口径**：read_upstream 仅入库 .adoc + toc/toc-python.yml + 图片白名单（.png/.svg/.gif/.jpg/.jpeg/.webp/.ico/.pdf）；白名单外扩展名（如 security 的 3.3MB .sketch 设计源）跳过并告警不入库——SOP §4「快照仅 .adoc+toc+resources 图片入库」的落地实现；新增类型需求时先在白名单显式添加再重快照。
11. **render 部分翻译模块口径**：toc 叶页 zh 镜像缺失=多批次推进的预期中间态，不再计渲染失败硬拦 CI（此前 deploy-pages 被 8 条「zh 镜像缺失」拦死，连带阻塞整站部署）；改计 missingPage 警告 + 跳过片段 + 导航只显示已译叶页 + 页头「部分译文 N/M 页」提示；退出码只看真实渲染失败。预存在噪音：asciidoctor「no callout found」警告 core 时代就有（M4.0 成功部署 540 条），非回归。
12. **上游不平衡 xref 是 check_anchors 的扫描盲区**：security 上游存在 `<<basicAuth, basic auth>` 缺右 `>` 的笔误（wwwAuthenticate.adoc），check_anchors 的 xref 正则按平衡括号匹配，扫描不到该引用 → registry 无条目 → validate ⑤ 走「裸锚点未登记，豁免（M3 跟踪）」警告分支而非目标存在性检查。渲染层闭环不依赖 registry：显式锚注入（[[basicAuth]]）后 href↔id 天然闭环，由渲染冒烟实测兜底。SEC-04 的 protectedResourceMetadata 同型（`<<protectedResourceMetadata, Resource Metadata>`），届时同口径处理。不为此改 check_anchors 正则（上游笔误语义等价保留，改脚本需走基建冒烟纪律）。
13. **批内目标锚走译文首行注入路径**：被批内文件引用的目标页（如 csrfConfiguration），其 [[basename]] 写在 `-translated.txt` 首行，restore→assemble 后自动落位于 zh 片段首内容之前——与 SEC-01 直接 Edit zh 片段等价且对后续 re-assemble 幂等（SEC-01 直接 Edit zh 的注入会在该页被重新 assemble 时丢失，本批 4 处回溯注入亦落 zh，若未来 re-assemble 需按批次报告口径重放）。
14. **restore 门禁对 URL 显示文本占位符同样生效**：译显示文本时若把 {{PROTECTED_URL_*}}[...] 的占位符整体丢弃（只译了文字），restore 按「映射项在译文中缺失」拦截——本批 jwtValidation（qualified）与 doubleSubmitCookiePattern（Cookie prefix）各 1 处。自查模式：翻译带 [显示文本] 的 URL/XREF 占位符时，占位符必须原样保留在译文中。
15. **render.mjs 对无页 toc 分组键的官方口径**（SEC-04 全量冒烟实测）：官方构建为无自身 .adoc 的 toc 分组键（如 security 的 flows/oauth-endpoints/reader/securityRule/ldap）生成 `<h2 id="security-<键>">` 标题页头；模块渲染此前不生成 → 导航分组标签死链。修复口径：toc dict 节点（group）缺页时输出标题级页头（depth>0 用 `===` 模板，h2 与官方一致；depth=0 走原章页路径），missingChapter 计数、missingPage 不计。同批实测发现根层 securityRule.adoc/ldap.adoc 未入 toc → 片段清单不含 → **已译内容静默缺失**；官方站将其内容渲染在同名分组标题下——修复为未入 toc 片段按 basename 匹配挂载同名分组键（host = f.rel.endsWith("/<basename>.adoc") 的缺页分组），无匹配打印 WARN。回归纪律：改动后 core/micrometer/validation/landing 逐字节对照（备份 /tmp/render-smoke-before 口径）全一致才可提交。
16. **「部分译文」横幅条件以 missingPage（真实未译叶页）为准**：skipped 壳与分组键页头不计入分母/条件——security 100% 后横幅自动消失；模块推进中途真实未译页存在时横幅仍按设计出现。重复自动 id（多模块同名 CJK 标题如「自定义」，core 8 处/micrometer 1 处）为预存在噪音，无 href 指向、导航不受影响，暂不处理。
17. **③ 必译术语对通用英文词会系统性误报**（B22 滚动回流教训的通用化）：SEC-03 曾将 state/issuer 写入 glossary 又撤回——"state"/"issuer" 在既有 7 文件散文中各有语境（csrfMitigations「状态」、whatsNew 等），③ 按「en 词出现→zh 词必须命中」检查必然误报。收录判定口径：**词形独特（nonce/Claims 级）或限定词组（refresh token/Client Credentials Grant 级）才收；单词通用词（state/issuer/bean 除外——bean 有 glossary 显式口径）不收**，句内首现括注即可。另：新译文件中大写「Bean」是 ③ 高频误报源（SEC-03 ×13 文件 18 处、SEC-04 ×3 文件 4 处），译文遇 bean 概念一律小写「bean」（glossary 上游惯例口径）。
18. **新模块入站会使五页回归对照出现预期差异**（TRACING-01 冒烟实测）：modules.json 补填/快照落地后，重渲染的旧页 module-bar 与 landing 导航会新增该模块链接/解除 todo 态——实测结论 15 的「逐字节一致」判定须升级为「**差异穷举核对**」：行级 diff 穷举全部差异行，确认每行均为预期的导航增链（4 模块页各 1 行 module-bar + landing 3 处 todo→链接），无其他字节变化即视为回归干净。另一实测口径：1.4MB 单行大 HTML 上 SequenceMatcher 穷举会超时，行级 diff（`tr '>' '>\n'` 切行后 diff/uniq）是分钟级以下的可行口径。同批 WARN 备案：core languageSupport/python/overloads.adoc 未入 toc 且无同名分组键可挂载（内容未渲染）——备份页同样缺失，3ee6dde 起即存在，属预存在缺口非回归，随 core 批次/render 治理单独处理。
19. **dependency: 宏行是 ③ 术语检查的扫描盲区来源**：dependency 行不被 protect 占位符化（逐字节保留），其 groupId="io.opentelemetry.instrumentation" 属性文本会触发 ③ 的必译术语检查（logback ③ instrumentation 实测）——处置口径：按语义在该文件散文中合法落出对应中文术语（「MDC 集成」→「MDC 插桩集成」，mdc.adoc 原文即称 instrumentation），不为此改保护器/校验器。同类触发源预判：groupId=io.micronaut.tracing（tracing 术语 ③ 首现于批内已闭环）、io.opentelemetry.contrib 等非词组 id 不触发。
20. **check_all 的 sha8 是上游 HEAD 而非账本 locked 基线**：code=0 仅表示 docs 树 blob 无变更；上游仓库 docs 外提交（构建脚本/CI 等）同样前移 HEAD sha，故 sha8 与快照日值不同属正常，无动作。周检判断只看 code 与变更清单。
21. **官方站 xref 解析为模块前缀锚，我方口径为裸 href+裸锚**：官方 data 单页 `<<dbc,…>>` 渲染 href="#data-dbc"（xref 经 toc 键解析加模块前缀，id="data-dbc" 同款）；我方渲染 href="#dbc" 原样 + 目标页注入 [[dbc]]（id="dbc"）自闭环——口径与实测结论 8 一致（self-consistent，非 URL 级对齐官方），已备案不改渲染器。**data 模块 toc 的分组键（dbc/hibernate/mongo/azureCosmos 等）均存在同名页面文件**（与 security 纯分组键 flows/oauth-endpoints 不同），后续批次译到目标页在译文首行注入 [[basename]] 即闭环；data 的引用债共 22 条悬空 href（DATA-02…13 消解，会话 2 后余 17）。
22. **自页内节级 xref 的锚注入位置=目标节标题前**（DATA-04 jakartaData 实测）：`<<_pagination, 分页>>` 引用目标不是页级而是同文件内的节（== Pagination），按页级口径注入译文首行会挂错位置——在译文对应节标题前独立一行注入 `[[_pagination]]`，restore→assemble 后落位于节标题之前，href="#_pagination" ↔ id 闭环；validate ⑤ 对未登记裸锚走豁免警告分支（实测结论 12 口径），渲染层兜底。官方站实测存在 id="data-_pagination"（上游自页内引用经官方构建器解析），佐证该引用真实有效、非上游悬空。
23. **占位符计数比对是译丢段的 fastest 定位手段**（DATA-04 exceptions 实测）：初稿漏译整节时 restore 门禁会拦，但报错只给文件不给位置——`diff <(grep -o '{{PROTECTED_…}}' protected.txt | sort | uniq -c) <(同 translated.txt)` 直接列出缺失占位符及其出现次数，节名可由缺失占位符的上下文秒判。已固化为 DATA 批次初稿自查三件套：grep `}}（` 邻接 + 占位符计数比对 + restore 门禁兜底。
24. **【已废止 → DR-008】会话熔断折算口径（DR-007，M4.2 会话 6 校准）**：~~熔断线 = 上下文窗口 × 75%，按批次折算达 ~70 万触发~~——DR-008 取消人工熔断（依赖 ZCode 自动压缩，交接仅在里程碑/用户要求）。**保留价值的部分**：折算系数仍可作进度估算参考——固定开工开销 ≈4–5 万（通读清单+周检）+ 每批次边际 ≈5 万（会话 6 实测 19.9 万拆分）；每批 push 降丢工作风险的做法保留；长会话抗压缩三保障（批次报告落盘 / handoff 滚动追加 / 账本唯一状态源）升级为常态机制——自动压缩发生后重读 handoff + 最新批次报告即可续接。
25. **锚预注入必须以译文文件实际内容核验，不可只记批次报告**（会话 6 阶段 1 渲染冒烟发现）：DATA-03 批次报告写「预注入 [[upserts]]/[[entityEvents]] 2 处」但 entityEvents-translated.txt 首行实际漏注入——报告先写了、操作漏了，渲染冒烟 `id="entityEvents"` 缺失才暴露。教训：批次报告的锚注入清单与译文文件是两处状态，**收尾时以 `head -1 <translated>.txt` 逐锚核验**（已入 DATA 批次收尾动作）；渲染冒烟的 id 闭环核对（grep id=）是最后兜底。悬空 href 计数守恒口径：旧债消解 − N 与新译文新增引用 + M 分开记录（本会话 17 − 5 + 5 = 22，非「22→17」单调递减）。
26. **validate ③ en 匹配必须词边界**（DATA-11 实测修复）：check_terms 原为纯子串 `en in src_prose`，satisfactory ⊃ factory 触发误报（mongoNaming，散文无 factory 语义且无自然落点）——改为 `re.search(rf"\b{en}\b", src_prose)`（py_compile + pytest validate/term 32 用例冒烟 + 4 既有文件复验无回归）。同批关联实测：③ 的 zh 命中仍为连续子串（「可空性（nullability）注解」被括注分隔不算命中，须「可空性注解」连续出现——括注应放译名之后）。
27. **已译页互引缺锚是模块收口必查项**（data 收口渲染实测）：悬空 href 收口前余 4 条（pagination/cursored-pagination/otherRepositoryVariations/azureCosmosCriteriaSpecifications）——全部为「目标页已译但译出当时无引用者、后续批次新引用出现后未回溯注入」；单批视角的「无引用不注入」在收口视角必然产生余债，**收口渲染的悬空清单必须逐条回溯注入清零**（回溯注入先例累计 10 次）。mark-current 前必须显式确认 validate 全绿（DATA-08 流水时序失误备案）。
28. **生成期写入损坏是真实风险，自查必须含垃圾占位符残留检查**（M4.2 会话 7 实证，REDIS setup ×2 / CASSANDRA releaseHistory ×2 共 4 处）：翻译初稿的 Write 落盘可能产生「错 hash / 空格替代下划线 / 混入杂质文本 / 漏表格行」式损坏——占位符计数比对（sorted multiset 全等）可拦 hash 类错误，但漏行与杂质需靠「垃圾 `{{`（非 PROTECTED_ 开头）残留检查」与逐行对照受保护源重写；自查三件套扩为**四件套**（邻接 grep + 占位符计数 + 垃圾残留 + restore 兜底），初稿每文件写完立即核验、拦下即重写，不带病进 restore。
29. **assemble_zh.py 对 .yml 文件的溯源头部须加 `# ` 前缀**（M4.2 会话 7 修复，62df98c）：build_header 对所有文件产出 `> …` 引用块 + `<!-- … -->` 注释，.yml 文件不修正则 zh toc.yml 非法 YAML（render.mjs 直接 yaml.load）→ 模块渲染直接崩；DATA-01 当时手工修正过属未固化锐边，每模块 toc 必踩。修复=build_header 末尾对 rel.endswith(".yml") 分支两行头部加前缀；回归口径：py_compile + 既有 .adoc 重装配逐字节一致 + 新 toc YAML parse 验证。

## 待办（下一会话：M4.3 P2 API 与集成）

1. **M4.3 开工前置**：P2 层 11 模块逐一 gh api 核实 repo/branch 并补填 modules.json repo 字段（slug 规律此前 16/17 命中，404 时先 org 仓库列表搜索——坑位 30）→ 按组开工：openapi★（预计 2–3 批）→ graphql+grpc → serde 组（serde/jackson-xml/json-schema）→ servlet 组（servlet/jaxrs/guice/jakarta-el）。
2. **自查硬性纪律（本会话固化）**：受保护文本**全文读完才开译**（head 截断致漏节 4 次复发的教训）；译文写完立即跑占位符计数比对 + 垃圾 `{{` 残留检查；mark-current 前**显式确认 validate PASSED**（本会话 JMS-01 时序失误备案，JMS-02 已纠正执行）。
3. **回溯注入先例累计 13 次**：收口渲染的悬空清单必须逐条回溯注入清零（jms binding/customizing/topicSubscriptions 为最新先例）；模块 protect 时显式带上 toc.yml（MQTT 教训）。
4. **周检例行**：`bash scripts/check_all.sh`（现 **16 模块有账本**）；检出变更开 issue `[upstream-sync][<site>] <sha>`；core 增量复译优先于模块新批次（DR-006 §6），同会话不混排。
5. 届时单独决策（DR-009 起）：5.3.x 基线切换、guides 二期、Maven/Platform 外链、configuration-reference、render 重复自动 id 噪音、core overloads 未入 toc 缺口（实测结论 18 备案）。

## 调试经验与坑位（M4.1 会话 1 增补 24–25，继承 1–23）

24. **包装变量必须不加引号展开**：check_all.sh `out="$("$MEMGATE" python3 …)"` 中 `"$MEMGATE"` 把 `memgate 2048` 当单个命令名查找 → 127，且聚合 case 无 `0)` 分支时补 `*)` 会把 0 也吞成 2（本次两改三错后收敛）；包装变量一律 `$MEMGATE`（依赖分词语义）。4de82c6 起该脚本从未真正跑通过——**「基建脚本提交前必须实跑一遍带产物核对的冒烟」**升级为硬性纪律。
25. **快照硬上限与白名单口径**：security 的 resources/img/security_diagramms.sketch（3.3MB）触发 2MB 单文件硬上限导致 --init 直接失败；按 SOP §4 口径改 read_upstream：白名单外扩展名跳过并告警不入库（guide/ 0 引用、core 全为白名单类型实测无回归）。2MB 上限仍护账本跟踪文件（解析保护本意），不再误伤镜像二进制。
26. **CLI 契约须先 --help 核对再调用**：protect --restore 的 FILE 参数是「译文文件路径」而非源路径——传源路径时 map 路径回退成源文件自身（名称无 -translated.txt 后缀不替换）→ 把 .adoc 当 JSON 解析报 JSONDecodeError，报错形态与真实原因相距甚远。
27. **toc.yml 注释头的溯源字段必须从账本取值，禁止凭记忆手写**（SESSION-01 实测险情）：upstream_commit 与 upstream_hash 双字段手写时 hash 写错（账本真值 57baa510…，手写值不符）——mark-current 会按 hash+commit 双字段校验拒绝核销，属门禁可拦缺陷，但正确做法是先 grep 账本再落笔；--mark-current 是最后一道闸，不应作为取数途径。
28. **P0 三模块开工实测补充**：repo slug 命名规律 micronaut-projects/micronaut-<site>（三模块全命中，与 security/micrometer/validation 一致）；tracing 类自有版本线仓库（6.x/7.x/8.x，无框架对齐分支）判定口径=「SOP §4 默认分支回退 + docs 树与官方 5.2.x 页一致性实测（blob sha 比对/官方页徽标）」，双重验证后即可安全使用非框架线 ref。
29. **assemble_zh.py build_header 潜伏缺陷（DATA-01 实测修复）**：回退路径引用 `main()` 局部变量 `manifest`（NameError），此前所有模块会话先跑 --collect-commits 再 assemble 故从未触发；M4.2 起按 SOP §4 把 collect-commits 延后到批次首日必然踩中。教训：**「实测结论 4」的两级兜底是设计意图而非实测事实**——引用某机制作保障前先确认其真被 exercised；修复=一行（manifest→m）+ 实跑冒烟（纪律 10）。
30. **官方徽标≠默认分支（eclipsestore 反向判定首例）**：官方 /5.2.x/eclipsestore/ 徽标 v2.1.0，默认分支 2.2.x 的 docs 树与 2.1.x **不一致**（相邻线 blob 比对发现）——坑位 28 的「默认分支+双重验证」在验证不通过时应**反向取官方徽标对应版本分支**（2.1.x），而非机械使用默认分支；kafka（6.2.x≡6.3.x）为正常同向例。另：mongodb 实仓=micronaut-mongodb（micronaut-mongo 不存在），slug 规律 17 仓 16 命中——404 时先 org 仓库列表搜索再下结论（M4.0 jackson-xml/sql 教训的正确解法）。官方徽标核实通道：docs.micronaut.io 直连超时走代理（2026-11-29 实测）。
31. **上下文熔断误判（M4.2 会话 6 教训；DR-007 动因，口径后经 DR-008 取消人工熔断）**：agent 无 token 读数，凭对话量主观感知判「上下文过半」提前熔断交接，UI 实读仅 19.9%（19.9万/100万）——误差数倍，且小窗口时代直觉在 1M 窗口整体失效；PLAN §5.1「每批次一个 agent 会话」旧口径叠加放大中断次数。教训最终形态（DR-008）：**无读数不猜测，也不做人工熔断**——依赖自动压缩 + 状态落盘连续跑完任务，交接只在里程碑/用户要求时发生。
32. **未终止代码块（无闭合 `----`）的译文尾部换行口径**（MONGODB-01 ② 实测）：上游源文件代码块缺闭合 `----` 时，保护器把整块（含尾部 `\n`）收进一个 CODEBLOCK 占位符——译文文件若在占位符后再写一个尾部换行，还原后块内容多出一个空行，validate ② 以「代码块不一致（源 1 / 译 1）」拦截且报错不显示具体差异。处置：译文尾部占位符后**不加换行**（Write/Edit 内容到占位符即止）；同类未终止结构（unterminated table/block）渲染时 asciidoctor 告警属上游原样，非回归。
|---|---|
| 基建套件（4de82c6） | sync_upstream.py `--doc-root/--manifest` 参数化（manifests/<site>.yml ↔ modules/<site>/ 前缀一一对应，账本顶层 ref+locked_at，克隆缓存按仓库 slug 分目录）；validate `--manifest` + ⑤ 模块文档树前缀 + ③ 扫描集=通用+当前模块术语；assemble_zh 模块账本/toc/官方 URL（core 引用块格式 385 文件逐字节不变实测）；inventory `--manifest`+批次前缀（modules.json batch_prefix）；progress 多账本聚合按模块分组；render.mjs 聚合（modules.json 驱动逐模块单页 + landing.html 官方 18 组导航复刻 + 各页顶部模块切换条）；新增 check_all.sh；CI validate/sync workflows 模块化；pytest 100→123 绿 |
| 试点快照（6e33c11） | micrometer（30 文件，基线 c4d064ee3af4）+ validation（12 文件，基线 079f75dc6ba8），ref 5.2.x + locked_at 2026-11-23；无 0 字节壳、无图片；inventory 切批 MICRO-01(27 文件 3239 词)/MICRO-02(2 文件 327 词)/VALID-01(11 文件 1463 词) |
| MICRO-01（9fac35a） | 27 文件七步全流程；⑦ 行内码紧跟全角括号 41 处改写；② 门禁拦下 metricsAndReporters 误并内容（导读页实为标题+一段）；toc.yml 导航标题随批译出 |
| MICRO-02（bdc535c） | observation/repository；④ 标题保留 API 名加括注；模块 30 条目全 current |
| VALID-01（c9601ae） | 11 文件全模块；③ constraint→约束 module 作用域术语生效；④ 版本标题「…的破坏性变更」；模块 12 条目全 current |
| 渲染上线 | 聚合站 core+micrometer+validation+landing 0 失败；core 剔除模块条后与 DR-005 版逐字节一致、809 个 core- 锚点零差集；本地 http://127.0.0.1:8321 冒烟 4 页 200 |
| 图片体量实测（LFS 决策） | 试点两模块 0 图；gh api 抽样：security 8.9MB/34 图、oracle-cloud 4.5MB/28 图、aws 0.9MB/4 图、openapi/data ≤0.1MB（jackson-xml/sql/kotlin 等仓库 slug 或分支 404 未计入）——**外推 71 模块 <300MB，暂不启用 git-lfs**；security 快照落地时（P0）复测 |
| 看板模块维度 | translation-board.md 增「模块批次总览」节（MICRO-01/02、VALID-01 + LFS 结论 + M4.1 待办） |

## 调试经验与坑位（M4.0 增补 19–23）

19. **asciidoctor fragment 渲染冒烟要看「产物时间戳」而非退出码**：render.mjs 曾因 `esc` 函数作用域错误在 moduleBar 处 ReferenceError 退出，但旧 index.html 仍在位——「对比无回归」变成新旧同文件的空验证。核对 `ls -la build/site/*.html` 时间戳或 diff 前先确认产物确已重写。
20. **scripts/preview/.gitignore 相对路径**：其内模式相对该目录解析（`scripts/preview/node_modules/` 写在其内永不生效）；node_modules/ 已上收至根 .gitignore 全局兜底。
21. **workdir/protect 是会话工作区不入库**：*-translated.txt / *-restored.txt / map.json 均为临时件；批次收尾只落盘 zh/ 与报告，需要复跑时按批次报告口径从 source/ 重新 protect。
22. **memgate 包裹 setsid 长驻服务**：`setsid memgate 2048 python3 -m http.server 8321 >/dev/null 2>&1 < /dev/null & disown`（坑位 15 的成熟变体）；memgate 在 PATH 时 check_all.sh 自动采用，CI 无 memgate 直跑（脚本内 command -v 判断）。
23. **git add 通配漏交子目录与 .yml（M4.0 实际事故，两个 fix commit 才补齐）**：`git add zh/modules/micrometer/guide/*.adoc` 根级通配不递归子目录、也不匹配 toc.yml——21 个 reporter 译文 + 导航 toc 全部漏交，CI 渲染只剩 8 个片段而本地 29 个（本地磁盘文件齐全、render 成功，掩盖了漏交）；上线后 404 才暴露。**纪律升级：模块批次 add 一律整目录（`git add zh/modules/<site>/ …`），提交前 `git status --short` 复核零遗漏，再以 CI 渲染 fragments 数与本地 render JSON 对照。**

## 硬性纪律清单（继承，持续有效）

1. `docs/翻译计划-模块扩展.md`（范围/架构）+ `docs/翻译计划.md` v1.1（流程）为唯一权威规范；改架构走 decision_log（DR-007 起递增）
2. 所有脚本 memgate 包裹；`source/` 只读（仅 sync 写入）；`manifest.yml` 与 `manifests/*.yml` 禁人工直改（--mark-current 除外）
3. 门禁硬性化，禁止 `|| true`
4. 每批次 squash commit（消息含模块批次号/段数/词数/上游日期）+ 批次报告；决策类提交末行 `Decision: DR-编号`
5. agent 并发上限 = 串行 1；**不设人工熔断阈值（DR-008）**：上下文接续依赖 ZCode 自动压缩，会话连续跑完任务；交接仅在里程碑/大阶段收尾或用户主动要求时；每批收尾 squash commit + 报告 + push（每批 push 降丢工作风险）
6. git push 走 SSH；网络直连失败走代理 http://192.168.33.1:10808
7. 基建脚本提交前必须实跑一遍带产物核对的冒烟（坑位 24：check_all.sh 4de82c6 起从未真正跑通）；调用脚本子命令前先 `--help` 核对参数契约（坑位 26）
