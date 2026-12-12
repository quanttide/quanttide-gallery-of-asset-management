# 领域第二大脑

## 契约

### 目标

领域第二大脑是领域的资产目录：以[产物类别](../category/second-brain.md)为骨架存放领域知识，使各领域结构一致、可互相引用（跨领域框架见《量潮标准范畴》）。

### 一般格式

```text
{domain}/
├── data/                       陈述型九宫格与不占格资产
│   ├── report/ library/ history/      过去：报告、参考、历史
│   ├── journal/ profile/ brochure/    现在：日志、档案、宣传册
│   ├── roadmap/ insight/ intention/   未来：路线图、洞察、意图
│   └── context/ archive/              默认入口与备份出口
├── docs/                       程序型的文档类
│   ├── bylaw/ specification/          宪法：章程、规格
│   ├── handbook/ gallery/             法律：手册、案例
│   └── tutorial/ essay/               法理：教程、札记
├── packages/{domain}-toolkit/  Toolkit：标准库
├── apps/{app}/                 Platform：平台
└── examples/default/           Example：实验室
```

目录是位置声明：过去、现在、未来三层，加默认入口与备份出口，各层目录名取资产类型名。各资产独立成仓、父仓库只追踪引用。Context 是默认入口，Archive 是过时资产的出口；产出按流动规则转出到目标领域的对应资产，不在上游留副本。

### 验收

- 目录集合与产物类别对得上，另有标准库、平台、实验室。
- 每件资产是独立仓库，父仓库只追踪引用，不直接改子仓库文件。
- 默认入口与备份出口齐备：context/ 与 archive/。
- 与已建成的领域第二大脑并排比对，结构一致——跨领域因此可关联分析。
