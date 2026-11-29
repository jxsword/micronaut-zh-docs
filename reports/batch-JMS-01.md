# 批次报告：JMS-01（jms 第 1 批 19 文件，共 2 批）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-jms @ fe2c6998（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7 续（messaging 组）

- 批次范围：JMS-01 = 19 文件（introduction/whatsNew/breaks/quickStart + configuration×5 + binding/serdes/errorHandlers/successHandlers/messageSelector/deliveryOptions/producers/listenerConcurrency/healthAndMetrics/topicSubscriptions），**非代码词实测见 inventory**
- 段数：本批 19 条目核销 173 段；**jms 模块进度 19/24（1 skipped 壳另计）**

## 批次过程

- 自查四件套拦 producers 漏两大段（「传播上下文」段 + 「生产者会话」整节，6 个占位符）+ 邻接 ×3（binding/healthAndMetrics/producers 的 `X`（ 模式）——计数比对定位，补译与改句式后全净
- validate 首轮拦 4 项修复：④ breaks ActiveMQ Classic/Artemis 标题加中文括注（实测结论 6 API 名口径）+ ⑦ messageSelector link 宏前缺空格 + ⑦ producers 邻接
- **备案：本批 mark-current 在 validate 全绿前执行**（4 项错误尚在时先核销了 19 条目）——DATA-08 时序教训复发一次，修复后复验 validate 全绿、账本内容与 zh 一致；再次显式确认：mark-current 前必须先跑 validate 并确认 PASSED
- restore 19/19 全过

## 术语

- 零新术语；复用：破坏性变更/响应式/事务/持久订阅/共享订阅/死信无/追踪 span/插桩（tracing 分节先例）；JMS 领域名词保留英文（session/queue/topic/durable/shared/client ID/delivery mode/priority/time to live）
