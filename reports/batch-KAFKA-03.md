# 批次报告：KAFKA-03（kafka 第 3 批 13 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-kafka @ 07f5515f（6.3.x 分支）｜ 会话：M4.2 会话 7 续（messaging 组）

- 批次范围：KAFKA-03 = 13 文件（kafkaListenerBatch/kafkaSendTo/kafkaErrors + kafkaApplications×5 + kafkaStreams×4），**非代码词实测见 inventory**
- 段数：本批 13 条目核销 223 段（累计）；**kafka 模块进度 35/40**

## 批次过程

- 自查四件套拦 kafkaStreams 漏「配置 Kafka Streams」整大节（单流/多流配置、禁用、测试配置，28 个占位符）——占位符计数比对定位，补译后全净
- validate 首轮拦 4 项全修复：⑦ 邻接 ×2（`ConsumerRecord`（如 / `Serdes`（——改句式）+ ③ graceful shutdown→优雅关闭（glossary 口径，「优雅关机」改「优雅关闭」×3 文件）+ ⑦ URL 前 CJK 紧贴（「见https://」DATA-06 口径）
- restore 13/13 全过；validate 35/35 全绿（kafkaSerialization 的 kafkaDockerized 豁免警告为批 1 已闭环锚）

## 锚注入与注入债

- kafkaOffsets（批 2）的 `xref:kafkaErrors.adoc[错误策略]` 相对路径引用目标页 kafkaErrors.adoc 本批已译——**该 xref 为 `xref:文件名[]` 形式（非 <<>>），渲染 href 解析为 #kafkaErrors 的闭环待收口渲染核验；若悬空则按实测结论 27 在 kafkaErrors zh 首行补 [[kafkaErrors]]**
- 批 1 [[kafkaDockerized]]（kafkaSerialization 引用）已闭环（批 1 首行注入）

## 术语

- 零新术语；复用：优雅关闭（glossary graceful shutdown 口径，本批统一 3 文件）、死信主题（dead letter topic 首现括注式译名）、重试主题、响应式、分布式追踪
