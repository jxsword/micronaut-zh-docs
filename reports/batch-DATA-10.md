# 批次报告：DATA-10（data 第 10 批 14 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-10 = 14 文件（dbc 的 NativeQueries/ExplicitQueriesPagination/Procedures + hibernate 主页及 7 子页 + hibernateReactive + mongo 主页），**非代码词 3113 / 总词 3070**（inventory 实测）
- 段数：本批 14 条目核销 199 段；data 进度 **93/129**（missing 36）

## 批次过程

- protect 14 文件共 186 占位符；hibernate 主页 0 占位符纯导读页
- 初稿自查三件套：占位符计数全一致；**邻接 grep 拦 3 处**（dbcExplicitQueriesPagination「（或…」「（即…」「（或 CursoredPage[]」模式——破折号/去括号改写），连续第六批自查前置生效
- restore 14/14 首轮全过；validate 首轮拦 1 项 ③（hibernateQuickStart 宏路径 repository，实测结论 19 散文落「仓库接口」）；复跑 14/14 全绿

## 锚注入与引用债

- **首行注入 6 处**：`[[hibernate]]` / `[[hibernateReactive]]` / `[[mongo]]` / `[[hibernateQuickStart]]`（消解 DATA-01 buildConfig 已译页 4 处引用，悬空 4 条终态消解）+ `[[hibernateProcedures]]` / `[[dbcProcedures]]`（whatsNew DATA-12 L32 预注入防回溯债）
- 批内闭环：dbcNativeQueries → pagination/dbcExplicitQueriesPagination（均已注入锚 ✓）；hibernateQuickStart → buildConfig（已注入 ✓）；hibernateReactive → hibernateQuickStart（本批注入 ✓）
- 批外未译目标维持注入债：sortingExplicitQueries（dbcExplicitQueriesPagination L12/L39 引用——inventory 未列此文件名？该目标是 DATA-13 的 dbc/kotlinData？不——sortingExplicitQueries 不在 129 条目清单，属上游引用债终态悬空，随渲染冒烟核对）、cursored-pagination（DATA-01 已注入 ✓）、paginationHttp（已注入 ✓）
- 悬空 href：16 → 12（hibernate/hibernateReactive/mongo/hibernateQuickStart 各 −1）

## 术语

- 零新术语；复用：流式处理（streaming）/会话缓存/一级缓存（Hibernate 语境）/实体图（entity graph）/别名（alias）/游标分页（DATA-01 cursored-pagination 口径）/存储过程（procedure）
- 「无状态」类措辞沿用 DATA-06 口径；N+1 查询问题保留 N+1 记法

## 核销

- --mark-current 14/14，data 模块进度 **93/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
