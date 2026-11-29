# 批次报告：SPRING-01（spring 模块首批 + 收官批，单批全模块，P2 收官批）

> 日期：2026-11-30 ｜ 上游：micronaut-projects/micronaut-spring @ 012fcd1d（**6.2.x 分支 = 默认分支**；官方徽标 v6.1.0 且 6.1.x≡6.2.x docs blob 全一致，kafka 同向先例取默认；2026-11-30 锁定）｜ 会话：M4.3 会话 8

- 批次范围：SPRING-01 = 20 文件 + toc.yml（全量 29 键译出核销；springToMicronaut 组 ×9/micronautInsideSpring 组 ×4/sharingLibraries/springGuides/breaks 等），**非代码词 2463 / 总词 2443**（inventory 实测），双指标单批放行
- 段数：快照 138 段；**spring 模块进度 21/21 = 100%（单批全模块）——P2 全 11 模块收官批**

## 批次过程

- 四件套拦 3 处邻接（springInterfaces `}}（但更推荐` ×3 → 破折号改写）+ 1 处占位符缺失（springMvc 漏 {{ADMON_fb80d9ed}}——计数比对拦下补回）
- validate 首轮 17/21，4 真缺陷全修复：springToMicronaut ⑦ URL 空格（「一个x」）+ springParentContext ⑦ URL 空格（「包括x」）+ **springAnnotations/springInterfaces ③ factory——`link:{springapi}…/beans/factory/BeanFactory.html` URL 路径残留触发（RE_URL 只剥 http(s)，link: 宏路径残留入散文）**——按实测结论 19 口径散文落「工厂」（@Configuration 行补「映射为 Micronaut 的工厂（@Factory）注解」、BeanFactory 行补「bean 工厂」、BeanFactoryAware 行改「查找 bean 工厂」）
- restore 21/21 首轮全过；mark-current 前显式确认全绿（4 缺陷修复后逐文件复验 PASSED）
- springMvc 为 spring 最重文件（三张 Spring MVC 注解/参数/返回类型大表逐行译出）
- 零新术语

## P2 全站收口验证（M4.3 验收）

- **全站 34 页渲染 failureCount 0**（core 385 片段全渲染 + 11 个 P2 模块页 + P0/P1 全部已上线页）；missingPageTotal 10 = 预存在 skipped 壳分组键页头（设计行为，未变）
- 全站悬空 #href 总数 2 = 预存在备案（security loginController 上游悬空 M3 跟踪 + core i18n M3 遗留豁免），**非本会话新增**
- progress：**P2 全 11 模块 100.0%**（openapi 59 / graphql 14 / grpc 14 / serde 29 / jackson-xml 7 / json-schema 24 / spring 21 / jaxrs 9 / servlet 18 / guice 6 / jakarta-el 11）
- HTTP spring.html 200

## 本批产物

- zh/modules/spring/guide/ 21 文件（20 adoc + toc.yml）
- source/modules/spring/ 快照入库（21 条目，0 图）
- 账本 manifests/spring.yml（ref 6.2.x，locked_at 2026-11-30）
- reports/inventory-spring.md、reports/sync-2026-11-30-012fcd1d.md
