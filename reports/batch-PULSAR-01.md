# 批次报告：PULSAR-01（pulsar 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-pulsar @ 6200ecef（**3.2.x 默认分支**——无 5.2.x，官方徽标 v3.2.0 双重验证口径；2026-11-29 锁定）｜ 会话：M4.2 会话 7 续（messaging 组）

- 批次范围：PULSAR-01 = 12 文件 + toc.yml（introduction/releaseHistory/quickStart/authentication/tls/protobuf=schemas/producer/consumer/reader/multitenancy/repository），**非代码词 3244 / 总词 3262**（inventory 实测），双指标单批放行
- 段数：本批 13 条目核销 123 段（12 current + 1 skipped 壳 schemas.adoc=protobuf 同文重复）；**pulsar 模块进度 13 条目全处置 = 100%（单批全模块）**
- 0 字节壳：1 个（schemas.adoc 与 protobuf.adoc 内容完全相同的上游重复文件——schemas 为壳，protobuf 正常翻译）

## 批次过程

- 自查四件套拦 multitenancy 漏大半文件（「配置/动态与固定租户名/静态/动态/组合方式」各节，20 占位符——head 截断教训第 4 次）+ 邻接 ×4（{{X}}（Y） 模式改句式）+ consumer 一处 Edit 后残余邻接复查捕获
- validate 首轮拦 ④ releaseHistory 漏 5 个版本标题段（head 截断同源）——补译 5 节版本史（④ 版本标题加「版本」后缀 ×5，DATA-12 先例）后 12/12 全绿
- restore 12/12 全过；schemas 壳 skipped 不译

## 上游笔误保留备案

- consumer.adoc callout 列表 <2>/<5>/<6>/<7> 为上游空占位（「-」），原样保留
- producer.adoc Kotlin 版 callout 同款空占位保留

## 术语

- 零新术语；复用：多租户/租户解析器/响应式/生产者/消费者/序列化器；Pulsar 领域名词保留英文（topic/subscription/reader/Key_Shared/Dead Letter Queue/PublishAck/schema/KeyValue）
