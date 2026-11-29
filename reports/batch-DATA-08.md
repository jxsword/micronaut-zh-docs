# 批次报告：DATA-08（data 第 8 批 3 文件）

> 日期：2026-11-29 ｜ 上游：micronaut-projects/micronaut-data @ 45963d42（5.2.x 分支，2026-11-29 锁定）｜ 会话：M4.2 会话 6 续

- 批次范围：DATA-08 = 3 文件（sqlMapping 下 sqlGeospatial / sqlJsonType / sqlReservable），**非代码词 3007 / 总词 2908**（inventory 实测）
- 段数：本批 3 条目核销 168 段；data 进度 **73/129**（missing 56）

## 批次过程

- protect 3 文件共 150 占位符（sqlGeospatial 101 为 data 前 3 大占位符文件，470 行 6 数据库厂商小节）
- 初稿自查三件套：占位符计数全一致；**邻接 grep 拦 7 处**（SRID 常量列表「{{PROTECTED_CODE}}（4326）」模式 ×6 + L428——统一改写「——SRID 4326——」与「，即 SRID 3857，」），连续第四批自查前置生效
- **流程时序失误备案**：sqlGeospatial 首轮 validate FAILED（④ 标题「SQL Server」未译）时 mark-current 已被流水命令执行（validate→mark-current 同链时序错误）——账本先核销、门禁后补全：④ 按实测结论 6 口径加「（微软）」括注修复 → restore/assemble 复跑 → 3/3 validate 复验全绿，最终状态一致（核销对象 hash 未变）。教训：mark-current 前必须显式确认 validate 全绿，流水命令不再串联
- restore 3/3 首轮全过

## 锚注入与引用债

- **首行注入 2 处**（预注入防回溯债）：`[[sqlGeospatial]]`（breaks DATA-13 L21 + whatsNew DATA-12 L4/L19 引用）+ `[[sqlReservable]]`（whatsNew L3 引用）
- sqlJsonType 无跨页引用，不注入
- 悬空 href：16 → 维持 16（本批目标未被已译页引用；预注入 2 锚在 DATA-12/13 引用页译出时闭环）

## 术语

- 零新术语；地理空间组：GeoJSON / WKT / SRID / 轴顺序（axis order）保留英文，空间参考系/几何网格包围盒/无锁预留（lock-free reservation 首现括注）/可预留列
- 数据库厂商名（Oracle/PostgreSQL/MySQL/MariaDB/H2/SQL Server）保留英文；SQL Server 标题加「（微软）」括注过 ④

## 核销

- --mark-current 3/3（时序备案见上），data 模块进度 **73/129**
- 冻结窗口遵守：批次期间未运行 sync --apply
