# 批次报告：JMS-02（jms 第 2 批 4 文件 + toc，jms 收官批次）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-jms @ fe2c6998（5.2.x 分支）｜ 会话：M4.2 会话 7 续（messaging 组）

- 批次范围：JMS-02 = 4 文件（listenerRecovery/graalvm/repository/configuration-general）+ toc.yml（全量 23 键译出核销），**非代码词实测见 inventory**
- 段数：本批 5 条目核销 33 段（累计）；**jms 模块进度 24 current + 1 skipped = 25 条目全处置 = 100%（两批收官）**
- 0 字节壳：1 个（configuration.adoc 分组键）

## 批次过程

- 自查拦 configuration/general 多写 1 处占位符（5648f49a zh 3 vs src 2），删多余后全净
- restore 5/5 全过；**validate 显式确认 PASSED 后核销**（JMS-01 时序失误纠正执行）
- listenerRecovery 详述会话恢复机制（触发/重建/退避重试/限制），表格 4 配置项逐条译出

## 术语

- 零新术语；复用：监听器/会话恢复/退避重试/持久与共享订阅（批 1 口径）；ExceptionListener/Session/destination 保留英文
