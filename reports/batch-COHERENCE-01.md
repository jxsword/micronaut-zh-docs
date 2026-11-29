# 批次报告：COHERENCE-01（coherence 第 1 批 18 文件 + toc，共 4 批）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-coherence @ 8ca096e2（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7 续（coherence+eclipsestore 组）

- 批次范围：COHERENCE-01 = 18 文件 + toc.yml（introduction/releaseHistory/quickStart/breaks/bootstrap×4/repository×4/injection 组×6），**非代码词 3452 / 总词 3483**（inventory 实测）；toc.yml 全量键译出（含批次 2–4 章节标题）
- 段数：本批 19 条目核销 216 段；**coherence 模块进度 19/50（38.0%）**

## 批次过程

- 自查四件套拦 2 处：injectNamedMap 漏译一对占位符（"其他更专门形态"句 94758654/6bf25344，补回）；bootstrap/configuration 的 0ba8b7d0 奇形占位符（上游不平衡反引号产物，值 "'s scope name is `"）首译误删后修正保留
- validate 首轮拦 2 项，处置：
  - **④ 标题未翻译「[source, java]」= 校验器真缺陷**：RE_HEADING_LINE `\s+` 跨行匹配，裸 `====` 示例块分隔符与其后属性行伪配成"标题"且属性行不可译必然误报——**基建修复**：`\s+` → `[ \t]+`（仅水平空白）；py_compile + pytest 123 全绿 + 全 15 账本 validate 回归（core 387 + 14 模块全绿，零行为漂移）
  - **⑤ `<<messagingWithTopics.adoc,…>>` 目标解析失败**：裸文件名 xref 被按引用文件所在目录解析（实际目标在 guide 根）——按 SEC-01 裸 xref 口径规范化为 `<<messagingWithTopics,…>>`（页级目标语义不变，官方站经 toc 键解析同款），目标页批 2 注入锚闭环

## 锚注入与注入债

- **首行注入 1 处**：`[[quickStart]]`（bootstrap/defaultSession 的 `<<quickStart,快速开始>>` 批内目标）
- **注入债 3 条（登记，批 2/3 目标页译文首行注入）**：`[[messagingWithTopics]]`（injectNamedTopic 2 处引用，批 2）、`[[filterBinding]]` + `[[valueExtractorBinding]]`（injectViews 各 1 处，批 3）
- validate ⑤ 4 条豁免警告均对应上述目标

## 上游笔误保留备案

- injectNamedTopic L55–56 重复句（"For example, assume…" 连续两行）逐句保留
- repository/limitations 尾部不平衡反引号（`` `AbstractCoherenceAsyncRepository``）原样保留
- releaseHistory `<<distributedConfiguration,文档>>` 为批 4 注入债（预登记）

## 术语

- 零新术语；复用：响应式（事件监听段）、仓库（Micronaut Data repositories）、bean 小写；Coherence 领域名词保留英文（Session/NamedMap/NamedCache/NamedTopic/ContinuousQueryCache/Filter/ValueExtractor/Coherence*Extend/CohQL/CQC）
