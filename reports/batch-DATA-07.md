# 批次报告：DATA-07（data 第 7 批 14 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-07 = 14 文件（dbcRepositories 下乐观/悲观锁 2 页、dbcCriteriaSpecifications、sqlMapping 主页及 10 子页），**非代码词 3054 / 总词 3048**（inventory 实测）
- 段数：本批 14 条目核销 136 段；data 进度 **70/129**（missing 59，过半）

## 批次过程

- protect 14 文件共 187 占位符
- 初稿自查三件套：占位符计数全一致；**邻接 grep 拦 2 处**（sqlAssociationFetching `}}（` 括注枚举 + sqlAssociationMapping 表格 `}}（默认）`——破折号/「默认——」改写），连续第三批自查前置生效
- restore 14/14 首轮全过；validate 首轮拦 1 项 ③（sqlNaming 宏 Factory 触发 factory→工厂，实测结论 19 散文落「工厂类」）；复跑 14/14 全绿

## 锚注入与引用债

- **首行注入 4 处**：`[[optimisticLocking]]`（消解 DATA-05 dbc.adoc + DATA-04 exceptions.adoc 已译页引用，悬空 1 条终态消解）+ `[[dbcExplicitQueriesPagination]]`（消解 DATA-01 paginationHttp/explicitQueries + DATA-01 pagination 3 处引用的悬空锚——DATA-01 开局最大注入债之一闭环）+ `[[dbcCriteriaSpecifications]]`（消解 DATA-04 criteriaSpecifications.adoc 引用的悬空 1 条）+ `[[sqlAssociationFetching]]`（批内 sqlAssociationMapping L33 引用）
- 批内闭环：dbcCriteriaSpecifications → criteriaSpecifications/otherRepositoryVariations（DATA-04 锚 ✓）、sqlMapping → jdbcQuickStart（DATA-06 锚 ✓）
- 悬空 href：19 → 16（optimisticLocking / dbcExplicitQueriesPagination / dbcCriteriaSpecifications 各 −1）
- DATA-01 的 22 条原始注入债至此已消解 10 条，余 9 条随 DATA-08…13 消解 + 新引用动态计入

## 术语

- 零新术语；复用：乐观锁/悲观锁（toc 既译口径）、命名策略/驼峰（camel case 首现括注）/连接表（join table）/拥有方（owning side 首现括注）/反向方/级联（cascade）
- ETag 组注解（GeneratedETag/ETagValue/ETaggable）保留英文注解名

## 核销

- --mark-current 14/14，data 模块进度 **70/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
