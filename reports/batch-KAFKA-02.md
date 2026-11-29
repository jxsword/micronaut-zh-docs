# 批次报告：KAFKA-02（kafka 第 2 批 10 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-kafka @ 07f5515f（6.3.x 分支）｜ 会话：M4.2 会话 7 续（messaging 组）

- 批次范围：KAFKA-02 = 10 文件（kafkaListener 主文件 + Methods/Scope/Interceptors/Configuration/Offsets + Seek 组×4），**非代码词实测见 inventory**
- 段数：本批 10 条目核销 178 段（累计）；**kafka 模块进度 22/40**

## 批次过程

- 自查四件套拦 6 处：邻接违规 ×2（{{60404b5f}}（默认）/ {{5ac80003}}（或——⑦ 改句式）+ kafkaListenerMethods 漏「As an example」示例段（49a146fa ×3 + 32c4dc82 ×1 + DIRECTIVE_2679dec5）+ kafkaListenerConfiguration 漏「反序列化器覆盖 + 事务属性」整段（含 Transactional properties 节）——占位符计数比对定位，补译后全净
- **基建修复 validate ⑤ 模块内页级 xref 相对解析**（KAFKA-02 实测）：`xref:kafkaErrors.adoc[]` 同目录目标被 doc_prefix 拼接丢 guide/<子目录> 层误判不存在——修复为 src_file 缺失时按引用文件所在目录（zh_rel.parent）回退解析；py_compile + pytest 123 全绿 + 6 账本回归零漂移（data/sql/coherence/eclipsestore/kafka + core 387）
- restore 10/10 首轮全过；validate 22/22 全绿
- kafkaOffsets 的 OffsetStrategy 表格 7 行逐行译出；错误策略与提交行为 5 分支列表完整译出

## 锚注入与注入债

- 本批无新页级引用（kafkaErrors 引用属 validate 解析修复范畴，目标页在批 3；渲染层悬空随批 3 注入闭环）
- kafkaOffsets 上游 `xref:kafkaErrors.adoc[error strategy]` 保留原样（相对路径语义等价，我方渲染 href="#kafkaErrors" 由批 3 目标页 [[kafkaErrors]] 闭环——届时核验）

## 术语

- 零新术语；复用：偏移量/消费者组/响应式/反序列化器/事务；offset/seek/consumer group/Deseriapistes 等领域名词保留英文
