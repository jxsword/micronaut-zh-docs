# 批次报告：KUBERNETES-02（kubernetes 模块批 2）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-kubernetes @ d3418784（9.2.x）｜ 会话：M4.4 会话 9

- 批次范围：KUBERNETES-02 = 5 文件（kubernetes-operator/kubernetes-client-openapi 组前三），**非代码词 3413 / 总词 3500**
- 段数：kubernetes 模块进度 13/22（9 missing = KUBERNETES-03）

## 批次过程

- 四件套拦邻接 1 处（operator「{{CODE}}（若请求的是…」→ 破折号改写）+ 1 处占位符大小写笔误自纠（PROTECTED_code → PROTECTED_CODE，restore 前自查拦下）；占位符计数 5/5 一致；restore 5/5
- validate 首轮 5/5 全绿；mark-current 5/5
- **上游同文复用口径实践**：kubernetes-client-openapi 组三文件与 kubernetes-client 组同文（service-discovery/config-client/health-checks）——基于已译内容适配差异（依赖行/API 包名/openapi 版新增「启动期异常终止服务」两段 + 认证自定义节）逐段对照译出，非机械复制（占位符 hash 同内容同值，逐行核对差异段）
- operator 锁资源 RBAC YAML 块逐字节保留；[[_service_discovery_modes]] 节级锚同文复用
- 零新术语

## 本批产物

- zh/modules/kubernetes/guide/ 5 文件
- reports/batch-KUBERNETES-02.md
