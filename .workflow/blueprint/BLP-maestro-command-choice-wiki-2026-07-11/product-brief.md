---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
phase: 2
document_type: product-brief
status: complete
generated_at: 2026-07-11T18:22:00+08:00
stepsCompleted: [discovery, multi-perspective-synthesis, glossary]
version: 1
confidence: low-cli-high-source
dependencies:
  - blueprint-config.json
  - discovery-context.json
  - ../../.csv-wave/20260711-brainstorm-maestro-command-choice-wiki/context-package.json
---

# Product Brief: Maestro Command Choice Wiki

Maestro Command Choice Wiki 是一个独立、中文优先的 Maestro Flow 决策支持平台。它基于固定源码修订生成可信快照，通过简短诊断、直接搜索和有限场景图，为用户提供可解释的首命令、最多两个备选项以及明确的后续终止条件。

## Vision

让任何 Maestro Flow 用户都能在一分钟内得到一个有证据、可执行且适配当前 CLI 与项目状态的首命令，并能看清为什么选择它、为什么排除其他候选，以及何时应该停止或进入知识沉淀。

## Problem Statement

### Current Situation

Maestro Flow 的命令、skills、workflow、平台镜像和指南分布在多个目录中，并且不同 CLI 上同名能力并不必然等价。用户目前需要理解大量术语和生命周期状态，手工比对命令定义、参数、前置条件与文档新鲜度，才能决定从哪里开始。旧 inventory 或 docs-site 还可能落后于当前源码，放大错误推荐风险。

### Impact

- 新用户容易从错误的生命周期阶段或错误 CLI 表面开始，造成重复分析、无效计划或过早编排。
- 熟练用户被迫穿过长文档树，无法快速比较同名命令的 CLI Variant。
- 维护者缺少统一、可重放的来源快照和字段级证据，难以及时识别冲突、陈旧翻译和目录漂移。
- 社区场景若缺少隔离、兼容与谱系治理，会把不受信内容伪装成官方权威。

## Target Users

### 首次选择者
- **角色**：正在真实项目中首次或低频使用 Maestro Flow 的开发者。
- **需求**：用自然语言目标和少量项目状态获得首命令。
- **痛点**：不理解 Maestro 术语、CLI 差异和生命周期门禁。
- **成功标准**：60 秒内得到一个有理由、有前置条件、有备选的结果。

### 高频操作者
- **角色**：熟悉 Maestro、需要快速查询或比较命令的开发者。
- **需求**：直接搜索、键盘导航、CLI 过滤、稳定详情链接和反向场景入口。
- **痛点**：被迫重复诊断或在文档树中查找分散信息。
- **成功标准**：15 秒内定位可用命令或确认当前 CLI 不可用。

### 内容维护者
- **角色**：维护来源、中文内容、诊断基准和内置场景的人员。
- **需求**：可重放摄取、字段级证据、冲突与陈旧状态、发布门禁。
- **痛点**：生成目录漂移、源码变化未触发翻译或场景更新。
- **成功标准**：每次发布均可追踪到修订、解析器、策略和验证报告。

### 社区作者与审核者
- **角色**：创建、导入、复用和审核社区场景包的用户。
- **需求**：安全预览、兼容校验、谱系、许可和独立权威状态。
- **痛点**：隐私泄露、恶意资源、版本不兼容和人气替代可信度。
- **成功标准**：不安全或不兼容包被稳定拒绝，合法包可重放并保留来源。

## Goals & Success Metrics

| Goal ID | Goal | Success Metric | Target |
|---------|------|----------------|--------|
| G-001 | 发布可重放的可信快照 | 同修订与同策略重复构建的语义哈希一致率 | 100% |
| G-002 | 给出准确且诚实的首命令 | 标注基准中的首选一致率；低置信样本进入比较率 | >=90%；100% |
| G-003 | 支持新手与专家两种速度 | 新手诊断中位时长；专家查询中位时长 | <=60 秒；<=15 秒 |
| G-004 | 保证证据与兼容可见 | 已发布内置关键字段的来源覆盖率 | 100% |
| G-005 | 保证场景有限且可访问 | 图/线性视图任务完成一致性；键盘核心路径 | 100%；100% |
| G-006 | 控制中文内容漂移 | 源字段变更后受影响翻译被标记陈旧率 | 100% |
| G-007 | 隔离社区风险 | 恶意、不兼容、含私密路径测试包的拒绝率 | 100% |

## Scope

### In Scope

- F-001 来源注册表与不可变快照构建器。
- F-002 命令目录、统一命令身份和显式 CLI Variant。
- F-003 确定性首命令诊断与版本化 DecisionTrace。
- F-004 有界场景图、线性等价视图和状态恢复。
- F-005 字段级溯源、冲突、新鲜度和发布门禁。
- F-006 中文优先内容、受保护技术 token 与哈希新鲜度。
- F-007 隔离的社区场景包、校验、谱系和后续分享广场。
- F-008 基于终态信号的条件知识闭环。

### Out of Scope

- 不复用 `maestro-flow/docs-site` 作为产品架构或唯一权威数据源。
- 不执行 Maestro 命令，也不成为远程 Agent 运行时。
- 不提供无约束工作流编辑器或空白节点画布。
- 不因命令同名而推断跨 CLI 行为一致。
- 不在每条路径末尾强制推荐 `spec-add`、`manage-learn` 或 `manage-harvest`。

### Assumptions

- 每次发布绑定一个明确的 `maestro-flow` Git 修订和解析器版本。
- 内置读取、搜索、诊断和场景浏览可在静态快照上离线或静态托管运行。
- 社区写入与审核服务可以后置，且故障不得影响内置读取路径。
- 诊断基准由具名维护者双重标注并保留受保护 holdout 集。

## Competitive Landscape

| Aspect | Current State | Proposed Solution | Advantage |
|--------|--------------|-------------------|-----------|
| 命令发现 | 长文档、目录或全文搜索 | 诊断与直接搜索并列 | 同时服务新手和专家 |
| 工作流理解 | 自由画布或静态链图 | 有界场景图加线性等价视图 | 降低认知与无障碍成本 |
| 来源可信 | 页面级链接或无版本信息 | 字段级证据、快照哈希和冲突状态 | 可重放、可审计 |
| CLI 兼容 | 同名能力被合并展示 | 统一命令身份加独立 CLI Variant | 避免虚假跨 CLI 等价 |
| 社区内容 | 人气优先的模板市场 | 兼容、权威和谱系优先 | 降低供应链与误导风险 |

## Constraints & Dependencies

### Technical Constraints

- 客户端 MUST 只激活一个完整快照哈希，不得混用分片。
- 诊断 MUST 在候选排序前过滤不可用 CLI Variant 和阻塞前置条件。
- evidence_status、authority_tier 和 release_severity MUST 独立建模。
- 图与线性视图 MUST 来自同一 ScenarioGraph 数据。
- 技术命令、参数、路径和 sigil MUST 保持原文，不得翻译。

### Product Constraints

- 首屏 MUST 是可用诊断工作区，同时提供搜索和内置场景入口。
- 结果 MUST 解释推荐理由、排除理由、证据状态和未知信息。
- 产品 MUST NOT 执行命令；主要动作是复制、比较、查看场景和检查证据。
- 核心体验 MUST 达到 WCAG 2.2 AA，并支持 reduced motion。

### Dependencies

- 固定修订的 `maestro-flow` 子模块及其 canonical skill/workflow/CLI 注册代码。
- 本仓库的架构约束、设计系统和上游脑暴分析。
- 构建环境中的 Git、Markdown/JSON 解析和确定性规范化能力。

## Multi-Perspective Synthesis

### Product Perspective

价值顺序是可信快照、命令目录与诊断、场景解释与闭环、最后才是社区扩展。目录搜索不是诊断失败后的后备路径，而是高频用户的一级入口。成功必须按新手与高频用户分别测量。

### Technical Perspective

核心读取路径采用 static-first：构建阶段执行 discover、parse、normalize、reconcile、validate、publish，客户端只消费内容寻址快照。公共分享可以增加薄控制面，但不能成为内置目录、诊断和场景的依赖。

### User Perspective

最短可靠输入是“目标 + CLI”，只有在改变资格或排序时才继续询问项目状态、严谨度和时间。低置信时进入比较，而不是无限问答。移动端默认线性步骤，桌面图形视图保留等价信息和浏览器返回状态。

### Convergent Themes

- 可信性先于内容广度。
- 诊断与搜索是并列的两种速度。
- 场景必须有限、可解释、可线性化。
- CLI 差异、新鲜度和不确定性必须可见。
- 社区权威必须与内置权威隔离。

### Conflicting Views

唯一主要张力是社区分享的产品吸引力与治理风险。解决方案是把本地验证导入纳入完整产品规格，但将公共提交、账号和审核控制面设为非 MVP 能力；内置读取路径始终独立。

## Open Questions

- [ ] 诊断置信带的具体阈值需通过标注语料校准。
- [ ] 公共社区分享的运营所有者、许可默认值与滥用响应 SLA 尚待确定。
- [ ] 场景图的 12 节点、深度 6、决策扇出 3 上限需通过原型测试最终确认。

## References

- [Blueprint configuration](blueprint-config.json)
- [Discovery context](discovery-context.json)
- [Upstream guidance](../../.csv-wave/20260711-brainstorm-maestro-command-choice-wiki/guidance-specification.md)
- [Product analysis](../../.csv-wave/20260711-brainstorm-maestro-command-choice-wiki/product-manager/analysis.md)
- [System architecture analysis](../../.csv-wave/20260711-brainstorm-maestro-command-choice-wiki/system-architect/analysis.md)
- [UX analysis](../../.csv-wave/20260711-brainstorm-maestro-command-choice-wiki/ux-expert/analysis.md)

