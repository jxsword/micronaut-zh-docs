# 交接文档（handoff-latest）

> 更新：2026-11-30 ｜ 会话：M4.3 会话 8（单会话连续四组 + spring 补组，11 批 11 模块全收官）——**M4.3 P2 API 与集成 11/11 模块全部 100%，tag v1.3**｜ 下一会话任务：**M4.4 P3 云与部署**（aws★+gcp★+azure+kubernetes → oracle 组 → aot 组；启动提示词见 `docs/新会话启动提示词.md`）

## 已完成清单（M4.3 会话 8 终版：11 批 11 模块 + M4.3 收口）

| 工作单元 | 说明 |
|---|---|
| 周检 | check_all 23 个已快照模块全 0 变更（code=0），无需开 issue |
| P2 前置核实（0ab4d57） | 11 模块逐一 gh api 核实 repo/branch 补填 modules.json——6 模块 5.2.x 直接命中；serde 仓库名 404 → 实仓=micronaut-serialization（slug 规律第 2 例不命中，坑位 30 口径）；5 个无 5.2.x 模块官方徽标+相邻线 blob 双重验证：serde 3.2.x / json-schema 2.3.x 反向取徽标线（blob 不一致，eclipsestore 先例），spring 6.2.x / guice 2.2.x / jakarta-el 1.1.x 取默认（徽标一致或 blob 全一致 kafka 先例） |
| OPENAPI-01/02（3625360→1dbb614） | 59 条目 2 批（44+toc 3379 词 + 14 文件 1435 词）全 current；[[swaggerAnnotations]]/[[propertiesFileConfiguration]] 批内注入 + [[versionsAndGroups]] 预注入消解债；openapigroup `xref:../` 规范化裸 xref（相对页面链接单页站 404 规避，新先例）；rapidoc 生成期损坏 1 次整文件重写 |
| GRAPHQL-01（d4839af） | 14 条目单批全模块；[[data-loaders]] 注入闭环；breaks ④ 版本标题 ×2「版本」后缀；**备案 mark-current 时序失误第二次** |
| GRPC-01+02（aff6de8） | 14 条目 2 批全模块；[[injectingStubs]] 上游显式锚保留闭环；grpcWeb↔protocolBuffersJsonSupport 互引 xref 规范化 + 双向锚闭环；四件套拦邻接 12 处 |
| SERDE 组 3 批 + JACKSONXML + JSONSCHEMA 2 批（7b99b92） | serde 29 条目 3 批（jacksonAnnotations 84 占位符大表；生成期损坏 1 起）+ jackson-xml 7 条目单批 + json-schema 24 条目 2 批（records 管线/configurationValidator 校验器）全 100%；回溯注入 [[jacksonAnnotations]]（先例 14 次）；**备案时序失误第三次**；protect 路径失误 1 次重跑（toc 键无对应文件的 jacksonFilter 实在 guide 根） |
| SERVLET 组 4 模块（f2ff23b） | servlet 18 条目单批（[[jetty]]/[[tomcat]] 批内互引）+ jaxrs 9 条目单批（双注解映射表）+ guice 6 条目单批 + jakarta-el 11 条目 3 批 7110 词（P2 意外大模块；[[quickStart]]→[[examples]]→[[runtimeParsing]]/[[reflection]] 三批预注入链全闭环）全 100%；URL 前空格 ⑦ 集中 8 处；faq ③ 配置属性落散文（URL 括注显示文本不入 ③ 扫描集实测口径）；**备案时序失误第四次** |
| SPRING-01（本次提交） | 21 条目单批全模块——**计划分组疏漏补齐**（§3 P2 清单含 spring★ 但 §7 里程碑组未排组）；③ factory 新触发源（`link:{springapi}…` 宏路径 URL 路径残留入散文，RE_URL 只剥 http(s)——结论 19 散文落「工厂」）；springMvc 三大表；四件套拦 springMvc 漏 ADMON 占位符 |
| **M4.3 全站收口终验** | **全站 34 页渲染 failureCount 0**（core 385 片段全渲染）；missingPageTotal 10 = 预存在 skipped 壳分组键页头（设计行为未变）；**全站悬空 #href 仅 2 条预存在备案**（security loginController 上游悬空 M3 跟踪 + core i18n M3 遗留豁免）非新增；HTTP 全 200；**P2 全 11 模块 progress 100.0%**（openapi 59/graphql 14/grpc 14/serde 29/jackson-xml 7/json-schema 24/spring 21/jaxrs 9/servlet 18/guice 6/jakarta-el 11） |
| 里程碑 | **M4.3 P2 API 与集成 11/11 模块 100%**，达成 tag v1.3 收口条件（本次提交打标） |

## 状态快照（2026-11-30，M4.3 收口）

### 里程碑进度一览（tag 状态）

| 里程碑 | 内容 | tag | 状态 |
|---|---|---|---|
| M3 core 全量 | 主指南 388 条目 | v1.0 | ✅ 已完成 |
| M4.0 基建+试点 + M4.1 P0 安全与观测 7 模块 | micrometer/validation/security/tracing/session/hibernate-validator + core | v1.1 | ✅ 已完成 |
| M4.2 P1 数据与消息 17 模块 | 单会话四组 12 批 | v1.2 | ✅ 已完成（2026-11-29） |
| M4.3 P2 API 与集成 11 模块 | 单会话四组+补组 11 批（openapi 2+graphql 1+grpc 2+serde 3+jackson-xml 1+json-schema 2+servlet 1+jaxrs 1+guice 1+jakarta-el 3+spring 1） | v1.3 | ✅ 已完成（2026-11-30） |
| M4.4 P3 云与部署 10 模块 | aws★/gcp★/azure/kubernetes/oracle-cloud/object-storage/discovery-client/aot/crac/acme | v1.4 | ❌ 未开始（下一里程碑） |
| M4.5 P4 语言与测试 6 模块 | kotlin/groovy/graal-languages/test/test-resources/control-panel | v1.5 | ❌ 未开始 |
| M4.6 P5 长尾 ~20 模块 | 清完余量，全模块收官 | v1.6 | ❌ 未开始 |

> 注：「→v1.x」= 完成该层后打该 tag；M4.4–M4.6 为待办，勿当作已完成记录。

- 分支 main，**P0+P1+P2 共 35 模块 100%**（core 388 + P0 层 7 模块 + P1 层 17 模块 + P2 层 11 模块）
- manifests/ 共 **34 账本**（core manifest.yml + manifests/ 下 33 模块账本）——以 ls 实况为准
- glossary modules.terms 32 条不变（**M4.3 全部 11 批零新术语**——通用术语集覆盖持续良好）
- 预存在噪音备案不变：core overloads.adoc 未入 toc 渲染缺口（实测结论 18）；missingPageTotal 10 = skipped 壳分组键页头（设计行为）；全站悬空 href 2 条（security loginController + core i18n，M3 跟踪）
- **下一里程碑 M4.4 P3 云与部署**（10 模块 4 会话估算）：aws★+gcp★+azure+kubernetes → oracle 组（oracle-cloud/object-storage/discovery-client）→ aot 组（aot/crac/acme）；届时前置核实 repo/ref 后开工，流程同本会话；oracle-cloud 抽样图 4.5MB/28 图（M4.0 实测）——快照落地时复测图片体量
- 届时单独决策（DR-009 起）：5.3.x 基线切换、guides 二期、Maven/Platform 外链、configuration-reference、render 重复自动 id 噪音、core overloads 未入 toc 缺口（实测结论 18 备案）

## 实测结论（继承 M4.0–M4.2 结论 1–29 + M4.3 会话 8 新增 30–33）

30. **P2 无 5.2.x 分支模块的官方徽标抓取通道**（会话 8 实测）：docs.micronaut.io 模块页徽标是 JS 渲染骨架（badge-primary 是 skeleton），静态 HTML 中实际版本在页头 `Serialization <span class="font-mono text-muted-foreground">v3.2.6</span>` 模式——grep `font-mono text-muted-foreground">v` 即得；直连超时走代理 192.168.33.1:10808。徽标≠默认分支判定矩阵：blob 全一致取默认（kafka/spring 同向），不一致反向取徽标线（eclipsestore/serde/json-schema）。
31. **模块内页级 `xref:<page>.adoc` / `xref:../<page>.adoc` 必须规范化为裸 `<<basename,…>>`**（openapigroup/grpcWeb 两处实测）：渲染端只转换 `xref:guide/` 前缀（core 口径），模块相对路径 xref 渲染为相对页面链接（如 `href="../versionsAndGroups.html"`）在单页站 404——zh 侧规范化后 href="#basename" ↔ 目标页首行注入 [[basename]] 闭环；validate ⑤ 对规范化后的裸锚走豁免警告分支（预期）。翻译文件中占位符形态的 XREF 不能直接替换（restore 按缺失拦截），规范化在 restore 后的 zh 侧执行并记入批次报告（re-assemble 重放口径）。
32. **URL 括注显示文本不参与 ③ 术语扫描**（servlet faq 实测）：`https://…[configuration properties]` 整体被 RE_URL 剥除，括注内中英术语均不计——③ 命中的显示文本术语须落入散文正文（faq「通过以下配置属性启用：{{URL}}[Multipart configuration properties]」句式）。另一触发变体：`link:{springapi}…/beans/factory/…` 宏路径 URL 不被 RE_URL 剥除（只剥 http(s)），路径段 factory 残留入 src 散文触发 ③（springAnnotations/springInterfaces 实测）——同样按结论 19 散文落词。
33. **mark-current 时序失误复发 4 次**（GRAPHQL-01/JMS-01 同型、JSONSCHEMA-01、SERVLET 组、servlet faq）：validate 循环与 mark-current 循环在同一 shell 命令串联时，validate 的 FAIL 未阻断后续核销——**validate 确认与 mark-current 必须分成两个独立命令执行，前者人工确认全绿后才发后者**；失误后的补救路径：修复缺陷 → re-assemble → 复验 PASSED（账本 hash+commit 双字段为源侧值，zh 内容修复不影响账本一致性）。

## 待办（下一会话：M4.4 P3 云与部署）

1. **M4.4 开工前置**：P3 层 10 模块（aws/gcp/azure/kubernetes/oracle-cloud/object-storage/discovery-client/aot/crac/acme）逐一 gh api 核实 repo/branch 并补填 modules.json（slug 规律此前 26/28 命中；404 时先 org 仓库列表搜索——坑位 30）；aws/gcp 为 ★ 头部模块预计多批；oracle-cloud 图片 4.5MB/28 图快照落地时复测。
2. **自查硬性纪律（持续有效）**：受保护文本全文读完才开译；四件套自查（邻接 grep + 占位符计数比对 + 垃圾 `{{` 残留 + restore 兜底）初稿每文件写完立即跑；**validate 确认与 mark-current 分两条命令、显式确认全绿再核销**（实测结论 33，本会话 4 次复发教训）。
3. **回溯注入先例累计 14 次**：收口渲染的悬空清单必须逐条回溯注入清零；批外未译目标预注入记入批次报告，目标页翻译时首行注入闭环（本会话 versionsAndGroups/jacksonAnnotations/examples/runtimeParsing/reflection 五链全闭环）。
4. **周检例行**：`bash scripts/check_all.sh`（现 34 模块有账本）；检出变更开 issue `[upstream-sync][<site>] <sha>`；core 增量复译优先于模块新批次（DR-006 §6），同会话不混排。
5. 届时单独决策（DR-009 起）：5.3.x 基线切换、guides 二期、Maven/Platform 外链、configuration-reference、render 重复自动 id 噪音、core overloads 未入 toc 缺口（实测结论 18 备案）。

## 调试经验与坑位（M4.3 会话 8 增补 33，继承 1–32）

33. **（见实测结论 33——时序失误 4 次复发的操作根因与补救路径）** validate 循环 `for f in …; do validate; done` 与 mark-current 循环串联在同一 Bash 调用时互不阻断；正确姿势 = 两条独立命令 + 中间显式读输出确认「validate PASSED」。失误后账本已核销的文件：修复 zh → re-assemble → validate 复验 PASSED 即终态一致（upstream_hash/commit 是源侧字段，不随 zh 重装配变化），无需回滚账本。

## 硬性纪律清单（继承，持续有效）

1. `docs/翻译计划-模块扩展.md`（范围/架构）+ `docs/翻译计划.md` v1.3（流程）为唯一权威规范；改架构走 decision_log（DR-009 起递增）
2. 所有脚本 memgate 包裹；`source/` 只读（仅 sync 写入）；`manifest.yml` 与 `manifests/*.yml` 禁人工直改（--mark-current 除外）
3. 门禁硬性化，禁止 `|| true`
4. 每批次 squash commit（消息含模块批次号/段数/词数/上游日期）+ 批次报告；决策类提交末行 `Decision: DR-编号`
5. agent 并发上限 = 串行 1；**不设人工熔断阈值（DR-008）**：上下文接续依赖 ZCode 自动压缩，会话连续跑完任务；交接仅在里程碑/大阶段收尾或用户主动要求时；每批收尾 squash commit + 报告 + push（每批 push 降丢工作风险）
6. git push 走 SSH；网络直连失败走代理 http://192.168.33.1:10808
7. 基建脚本提交前必须实跑一遍带产物核对的冒烟（坑位 24）；调用脚本子命令前先 `--help` 核对参数契约（坑位 26）
