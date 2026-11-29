# 批次报告：DATA-01（data 首批 9 文件 + toc.yml）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 1

- 批次范围：DATA-01 = 9 文件（introduction / buildConfig / shared / shared/{repositories,validation,querying} / shared/querying/{criteria,pagination,cursored-pagination}）+ toc.yml 导航 156 键全量译出，**非代码词 3422 / 总词 3433**（inventory 实测）
- 段数：data 账本 129 条目合计 2122 段，本批 10 条目核销（9 adoc + toc.yml）

## 开工前置（P1 17 模块逐一 gh api 实测，2026-11-29）

| site | repo | ref | 依据 |
|---|---|---|---|
| data | micronaut-data | 5.2.x | 分支存在（head 45963d42） |
| sql | micronaut-sql | 5.2.x | 分支存在（7b00646a）；M4.0「sql 404」教训实为分支查询方式误判，仓库名规律命中 |
| r2dbc | micronaut-r2dbc | 5.2.x | 11171aca |
| mongodb | **micronaut-mongodb** | 5.2.x | slug 规律 16/17 唯一例外：micronaut-mongo 不存在，实仓为 micronaut-mongodb（有 5.2.x，9f5c6ac4） |
| redis / neo4j / cassandra / coherence | micronaut-{redis,neo4j,cassandra,coherence} | 5.2.x | e530c467 / 94d22b79 / 0296dcce / 8ca096e2 |
| eclipsestore | micronaut-eclipsestore | **2.1.x**（非默认分支） | 官方 /5.2.x/eclipsestore/ 徽标 **v2.1.0**，且默认分支 2.2.x 与 2.1.x docs 树 blob 不一致——坑位 28 双重验证不通过，按官方 5.2.x 页内容口径取 2.1.x（a968c09a）；与 tracing（默认分支验证通过取默认）方向相反，逐仓独立判定 |
| liquibase / flyway | micronaut-{liquibase,flyway} | 5.2.x | 4c9bfe13 / 5eec8522 |
| kafka | micronaut-kafka | **6.3.x**（默认分支） | 官方徽标 v6.2.0，6.2.x≡6.3.x docs 树 blob 逐 sha 一致（tracing 先例同款无漂移），07f5515f |
| rabbitmq / nats / jms | micronaut-{rabbitmq,nats,jms} | 5.2.x | 327f89b9 / 79105936 / fe2c6998 |
| pulsar | micronaut-pulsar | **3.2.x**（默认分支） | 官方徽标 v3.2.0 与分支线一致；3.1.x docs 有真实演进故须验证，6200ecef |
| mqtt | micronaut-mqtt | **4.2.x**（默认分支） | 官方徽标 v4.2.0 一致；4.3.x≡4.2.x blob 一致，d9cd3764 |

- 以上 17 组 repo/branch/batch_prefix 已补填 `config/modules.json`（前缀=site 大写：DATA/SQL/R2DBC/MONGODB/REDIS/NEO4J/CASSANDRA/COHERENCE/ECLIPSESTORE/LIQUIBASE/FLYWAY/KAFKA/RABBITMQ/NATS/JMS/PULSAR/MQTT）；其余 16 模块快照随各批次开工落地
- 官方徽标核实通道：curl 代理（docs.micronaut.io 直连超时，网络回退规则），2026-11-29

## 基建缺陷修复（随本批发现）

- **assemble_zh.py build_header 引用未定义变量**：回退路径（条目无 per-file upstream_commit）引用 `main()` 局部变量 `manifest`，应为函数本地 `m`——本会话按 SOP §4 将 `--collect-commits` 延后到批次首日恰好踩中（129/129 补采后走正常路径）。**实测结论 4 记载的「assemble 两级兜底」自 M4.0 起实际从未生效**（此前模块均先采集后装配）。修复一行 + py_compile + 本批 14 次 assemble 实跑冒烟（9+5 文件两次落盘）。
- 周检备注：check_all 的 sha8 字段为上游 HEAD（docs 外提交亦前移），code=0 即 docs 树无变更；本会话周检 7 模块全 0。

## data 快照与切批

- 快照：129 条目（128 adoc + toc.yml）、2 图镜像、0 壳文件、2122 段；1 个白名单外文件告警（resources/img/finderpattern.eps 不入库，SOP §4 口径）
- inventory：**13 批**（DATA-01…13，双指标 非代码词 ≤3500），全模块 38100 非代码词——**P1 最大模块**（约为 security 2.9 倍），预计 DATA 全模块 4–6 批次会话

## DATA-01 批次过程

- restore 9/9 首轮全过（初稿 grep `}}（` 自查零违规）
- validate 10 文件全绿；⑤ 豁免警告=registry core 域盲区裸锚（实测结论 12 口径）+ 未译页 xref（预期中间态）；glossary 写回后复验 10/10 仍全绿
- **锚注入 5 处**（批内目标，实测结论 13 译文首行路径）：shared / buildConfig / querying / repositories / criteria——introduction 与 shared/querying 的裸 `<<target>>` 页级引用全部闭环
- 术语写回 glossary modules.data **+4**：repository→仓库（含 repositories/Repository 别名；core 既译 12 处同口径）、dirty checking→脏检查、persistence context→持久化上下文、lazy loading→延迟加载
- toc 键结构特例实测：data toc 的 dbc/hibernate/mongo/azureCosmos/hibernateReactive 等分组键**均存在同名页面文件**（与 security 的纯分组键不同），后续批次译到时注入 [[basename]] 即闭环；dataUpdates/transactions/criteriaSpecifications 等 22 个批外目标形成注入债，随 DATA-02…13 逐批消解（SEC-01→02 口径）

## 渲染冒烟（data.html 首上线）

- 全站渲染 failureCount 0；data 128 片段：35 渲染（9 译页 + 26 分组键页头）、missingPage 93（未译叶页，预期中间态）、img=2 随站复制
- **data.html href→id 悬空 22 条全部为未译页目标**（批内 5 锚闭环实测通过），随后续批次归零
- **回归对照（差异穷举核对，实测结论 18 口径）**：本会话渲染曾在锚注入前误触发（`--help` 非法参数被当无参全量渲染），未及备份——改用 **v1.1 tag worktree 重渲染基线**（/tmp/mzd-v11-site，7 页 failures 0）比对：七模块页各仅 module-bar 1 行差异（新增 `href="data.html">Data` 链接，旧行无 data 字样）+ landing 仅 1 处 `<li class="todo">Data</li>`→`<li><a href="data.html">Data</a></li>`，**无其他字节变化**
- HTTP 冒烟 9 页全 200（127.0.0.1:8321）

## 核销

- --mark-current 10/10（9 adoc + toc.yml），data 模块进度 10/129
- 冻结窗口遵守：批次期间未运行 sync --apply
