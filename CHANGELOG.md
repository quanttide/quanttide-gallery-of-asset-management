# CHANGELOG

## [Unreleased]

### Added
- 新增 AGENTS.md：写作纪律——宁可空着，也不变造
- 新增 catalog/root-second-brain.md：根第二大脑——根仓四轴结构，defaults/ 与 domains/ 的两级关系、设计意图与流水线约定
- 新增 catalog/domain-second-brain.md：领域第二大脑——领域仓的目录骨架、流动规则与已建成的领域清单，自 quanttide-gallery-of-knowledge-work 的 workspaces/ 迁入，首段改为资产目录口径
- 新增 pipelines/ 十二件管道案例：需求、意图、规格、实现四节，规格附同名 `.yaml` 作形式化表达，自 quanttide-gallery-of-knowledge-work 迁入
- 新增 category/ 十篇记忆类型资产类别：语境、日志、档案、宣传册、意图、洞察、路线图、规格、手册、案例，自 quanttide-gallery-of-knowledge-work 的 artifacts/ 迁入，标题与首段改为资产口径
- 新增 category/second-brain.md：量潮第二大脑资产类别——双轴组织、20 类标准资产仓库命名与组织结构，自章程仓 contract/ 降级迁入，资产中文名对齐《量潮标准范畴》
- 新增 category/platform.md：量潮平台资产类别——Git 仓库与 S3 存储桶的类别、命名与上架规则，自章程仓 contract/ 降级迁入

### Changed
- category/ 十篇统一为 目标/结构/流程/验收 四节，新增结构节八篇：只记篇目形态，仓库落点与仓名归 catalog/
- category/profile.md、brochure.md、insight.md、intention.md：流程中的「组织」步收入结构节，流程收为转入、转出两步
- category/roadmap.md：阶段三要素由流程·组织移入结构，转入只留转变轴的拆出与洞察的约束作用
- category/specification.md：「## 验收标准」改为「## 验收」
- README.md：首段补案例库职责——只记结构与做法，不记事实；日志类资产的流程改为六步
- index.md：退为入口页，条目只留链接，描述只活 README
- catalog/root-second-brain.md：删去两处数量与两处成员清单、删「目录」节（与四轴表重复），补 `.quanttide/` 一句
- catalog/domain-second-brain.md：删「目录」节的领域清单与两处「登记到目录」要求，删跟仓外链，「一一对应」改为位置声明
- category/context.md、category/insight.md：验收不再互测对方仓，去掉指向已删除的 journal 分流步骤
- category/journal.md：删去与 context 的分工一节，新增结构一节（`data/journal/` 目录树与单篇布局），流程改为捕获、分类、摘要、分层、书面化、清空六步，验收四条改为断言式
- catalog/root-second-brain.md：行文重排——概述、四轴、入口与分流、设计意图、约定与验收、目录
- README.md、index.md：目录节补根第二大脑
- index.md：首页补管道与目录两节，按组织形态、记忆类型、管道、目录四组编排，修正 GitHub 拼写
- README.md：收录十二份类别索引、管道案例与领域第二大脑
- index.md：修复 schema/second_brain.md 失效链接，指向第二大脑资产类别

## [v0.1.0] - 2025-04-21

### Added
- 添加第二大脑九宫格模型（陈述型记忆 + 程序型记忆）
- 添加资产类别定义：工作平台、第二大脑
- 添加资产名称定义：repo、tenant
- 添加资产类型定义：git_org、feishu_wiki
- 添加飞书Wiki资产发现流程

### Changed
- 重构飞书知识库资产目录结构