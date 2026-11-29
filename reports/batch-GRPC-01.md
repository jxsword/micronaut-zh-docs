# 批次报告：GRPC-01（grpc 模块首批，7 文件 + toc.yml）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-grpc @ e600357b（**5.2.x 分支 = 默认分支**；2026-11-29 锁定）｜ 会话：M4.3 会话 8

- 批次范围：GRPC-01 = 7 文件 + toc.yml（全量 13 键译出核销；introduction/gettingStarted/server/serverSecurity/client/serviceDiscovery 等），**非代码词 3490 / 总词 3586**（inventory 实测）
- 段数：本批 8 条目核销；grpc 账本 14 条目（余 GRPC-02 六文件）

## 批次过程

- 四件套自查拦 9 处邻接违规（client ×5 / server ×1 / gettingStarted ×1 / serverSecurity ×2——`}}（` 模式，全部改写为「即 X」/破折号/前置句式）
- validate 首轮拦 2 真缺陷：serverSecurity ④「JWT Metadata」标题（补「（元数据）」括注，结论 6 口径）+ serviceDiscovery ⑦ URL 前缺空格（DATA-06 口径补空格）
- **首次 assemble 管道异常致 3/8 部分写入，validate 结果不可信后全量重跑 assemble + 复验**（教训：管道输出解析失败时不得信任后续验证，已按全量重跑执行）
- restore 8/8 首轮全过；mark-current 前显式确认 8/8 validate PASSED
- client 的 `<<injectingStubs, 注入客户端 stub>>` 自页内节引用：上游显式锚 `[[injectingStubs]]`（ANCLINE 占位符）随保护/还原保留，渲染 href↔id 闭环实测通过（无需注入）
- ③ 术语落词：编译期依赖注入（introduction Compile Time Dependency Injection）、服务发现 ×2 文件、拦截器 ×3、断路器、健康指示器、工厂、属性源、类路径（server）；虚拟线程译法对齐 core（client/server）；零新术语

## 上游笔误备案

- serviceDiscovery "Discoverying Services"（Discovering 拼写笔误）——译文按正确语义译出
- gettingStarted ADMON "the {{c50ac018}} file and class" 语法不清——语义修正

## 本批产物

- zh/modules/grpc/guide/ 8 文件
- source/modules/grpc/ 快照入库（14 条目，2 图镜像）
- 账本 manifests/grpc.yml（ref 5.2.x，locked_at 2026-11-29）
- reports/inventory-grpc.md（2 批切分）、reports/sync-2026-11-30-e600357b.md
