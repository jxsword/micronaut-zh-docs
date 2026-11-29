# 批次报告：CASSANDRA-01（cassandra 模块首批 + 收官批，单批全模块）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-cassandra @ 0296dcce（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 7（mongodb+redis+neo4j+cassandra 组）

- 批次范围：CASSANDRA-01 = 7 文件 + toc.yml（introduction/releaseHistory/setup/health/additional/graalvm/repository），**非代码词 309 / 总词 322**（inventory 实测），双指标单批放行
- 段数：本批 8 条目核销 38 段；**cassandra 模块进度 8/8 = 100%（单批全模块）**

## 批次过程

- 初稿自查三件套（含垃圾 `{{` 残留检查）：**releaseHistory 生成期占位符损坏 2 次**（一次空格替代下划线、一次 hash 尾部错写）均被占位符计数比对当场拦下，以六模块同款已通过行为模板重写后全净——生成期损坏拦截再次实证自查价值
- restore 8/8 首轮全过；validate 首轮 8/8 全绿零错误

## 术语与口径

- 复用：bean 小写（additional.adoc 3 处散文命中）；CqlSession/CqlSessionBuilder/Datastax Java Driver/lightbend/config/DefaultDriverOption 等保留英文（产品名/API 名）；Display text 译出：「DefaultDriverOption 枚举」「键空间事件」同类口径
- 零新术语

## 核销

- --mark-current 8/8（validate 显式确认全绿后核销）
- 冻结窗口遵守：批次期间未运行 sync --apply
