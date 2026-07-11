# Maestro Command Choice Wiki - Brainstorm Guidance

本文中的 MUST、MUST NOT、SHOULD、SHOULD NOT、MAY 均 MUST 按 RFC 2119 的规范性含义解释。

证据快照固定为 `maestro-flow` revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b`。后续快照 MUST 显式记录新的 revision，且 MUST NOT 静默覆盖本文件中的证据基线。

## 1. Project Positioning & Goals

### 1.1 产品定位

- 本项目 MUST 是一个独立的、中文优先的 Maestro 命令选择 wiki 与决策支持产品。
- 产品 MUST 帮助用户从任务意图、项目状态、期望严谨度、可用时间和 CLI 环境确定首个命令，并 MUST 给出可核验的推荐依据。
- 产品 MUST 同时提供诊断入口、有限场景图、命令目录和社区场景分享，且 MUST NOT 强迫用户从空白画布开始。
- 产品 MUST 将 `maestro-flow/docs-site` 仅作为内容覆盖与历史实现的参考证据，并 MUST NOT 继承其架构、数据模型或手工目录作为本项目基线。
- 产品 MUST 面向首次接触 Maestro 的用户提供低门槛路径，并 SHOULD 为熟练用户保留直接搜索、CLI 变体比较和证据下钻能力。

### 1.2 核心目标

1. 初始命令诊断 MUST 输出一个首选命令、最多两个备选命令、推荐理由、前置条件、适用 CLI、置信度和来源证据。
2. 场景图 MUST 以一个用户目标为边界，并 MUST 展示命令节点、决策节点、前置条件、分支原因和终止状态。
3. 命令目录 MUST 覆盖 Codex skill、Claude command、Claude skill 及其平台差异，并 MUST NOT 将同名但语义不同的变体错误合并。
4. 数据管线 MUST 为每个规范化字段保留多来源 provenance、源 revision、内容 hash、解析器版本、提取时间和冲突状态。
5. 中文内容 MUST 是默认阅读层，技术名称和调用语法 MUST 保持原样，未来语言 MUST 通过稳定 locale key 扩展。
6. 社区分享 MUST 使用可版本化、可验证、可预览的场景包，并 MUST 将社区权威性与内置权威性明确分层。
7. 场景终点 MUST 条件化推荐 `spec-add`、`manage-learn` 或 `manage-harvest`，并 MUST NOT 将任何知识闭环命令设为通用强制尾节点。

### 1.3 成功标准

- 已发布命令和场景节点 MUST 达到 100% 可追溯到具体仓库路径与 revision。
- 诊断测试集中的每条建议 MUST 能解释命中的意图信号、项目状态信号、CLI 可用性和被排除候选。
- 内置场景图 MUST 通过节点数、深度、分支数、可达性和循环上限验证。
- 过期翻译 MUST 被显式标记，且 MUST NOT 以“当前”状态展示。
- 社区场景 MUST 在导入前通过 schema、命令存在性、CLI 支持、隐私字段和来源许可检查。

证据：`maestro-flow/chains/_intent-map.json`、`maestro-flow/chains/_router.json`、`maestro-flow/.codex/skills/maestro-next/SKILL.md`、`maestro-flow/.claude/commands/maestro-next.md`、`maestro-flow/docs-site/prebuild.js`、`maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx`。

## 2. Concepts & Terminology

| 术语 | 定义 | 规范性边界 |
|------|------|------------|
| Command Entity | 跨来源聚合后的稳定命令概念，使用不可变 `command_id` 标识。 | Command Entity MUST 只承载跨平台共同语义，并 MUST 将平台差异留在 CLI Variant。 |
| CLI Variant | 同一命令在 Codex skill、Claude slash command 或 Claude skill 中的可调用实现。 | 每个 CLI Variant MUST 独立记录 invocation、arguments、constraints、availability 和 source refs。 |
| Diagnosis Profile | 由任务目标、项目状态、严谨度、时间预算和 CLI 环境组成的选择输入。 | 诊断器 MUST 使用显式 Diagnosis Profile，并 MUST NOT 仅依赖关键词匹配。 |
| Scenario Graph | 围绕单一目标整理的有限命令链与决策图。 | Scenario Graph MUST 有唯一入口、有限节点、可解释分支和明确终点。 |
| Evidence Reference | 指向具体源文件、revision、定位片段和内容 hash 的引用。 | 每个可见事实与推荐理由 MUST 至少关联一个 Evidence Reference。 |
| Provenance Snapshot | 某一 Maestro Flow revision 经提取、规范化和验证后生成的不可变数据快照。 | 已发布 Provenance Snapshot MUST 可重建，并 MUST NOT 被原地修改。 |
| Built-in Scenario | 由项目维护者审核并随产品版本发布的场景。 | Built-in Scenario MUST 通过完整验证门，并 MUST 标注支持的 Maestro revision 范围。 |
| Community Scenario | 由社区作者提交、导入或 fork 的场景包。 | Community Scenario MUST 与 Built-in Scenario 分区，并 MUST 显示作者、许可、验证状态和兼容性。 |
| Closure Recommendation | 在任务结束条件满足时出现的知识沉淀建议。 | Closure Recommendation MUST 根据知识类型选择 `spec-add`、`manage-learn` 或 `manage-harvest`，并 MAY 被用户跳过。 |

## 3. Non-Goals

| 非目标 | 规范性决定 | 理由 |
|--------|------------|------|
| 通用可视化编程器 | MVP MUST NOT 提供任意节点、任意边和运行时执行能力。 | 无边界画布会扩大认知负担，并削弱经过策展的命令选择价值。 |
| Maestro 运行时替代品 | 产品 MUST NOT 执行 Maestro 命令、创建会话或复刻 Ralph 状态机。 | 产品职责是解释和选择，执行职责属于对应 CLI 与 skill。 |
| 现有 docs-site 的分支版本 | 项目 MUST NOT 复制 `maestro-flow/docs-site` 的页面结构、构建链或手工数据目录作为起点。 | `prebuild.js` 未覆盖完整 Codex surface，`QuickStartPage.tsx` 含手工重复元数据。 |
| 单来源绝对真相 | 管线 MUST NOT 将任意单个 JSON、SKILL.md、workflow、guide 或 inventory 视为所有字段的唯一真相。 | 不同来源分别掌握拓扑、平台语义、操作细节和解释性上下文。 |
| 跨 CLI 强行同构 | 规范化层 MUST NOT 抹平 Codex 与 Claude 的调用方式、候选池、工具约束和可用性差异。 | 同名命令可能具有不同 invocation、参数或协调模型。 |
| 无审核公共市场 | 首个版本 MUST NOT 提供无审核发布、自动置顶、付费排名或以热度替代可信度的市场机制。 | 社区分享需要先建立版本、许可、隐私和兼容性门禁。 |
| 强制知识尾链 | 场景 MUST NOT 默认在每条链后附加同一个 harvest 或 spec 命令。 | `spec-add`、`manage-learn` 和 `manage-harvest` 对应不同的知识闭环意图。 |

## 4. Role Decisions

### 4.1 Product Manager

- 产品主价值 MUST 定义为“可信地选对首个命令并理解后续有限路径”，而 MUST NOT 定义为“展示最多命令”。
- 一级使用模式 MUST 包含“诊断”“场景”“目录”“分享”，并 SHOULD 允许用户从任一模式进入命令详情。
- MVP MUST 优先服务个人开发者和采用 Maestro 的小型团队，并 MAY 在数据模型中预留组织级私有集合。
- 北极星指标 MUST 衡量有证据的选择完成率；辅助指标 SHOULD 包含诊断后改选率、证据展开率、过期内容率和社区场景验证通过率。
- 产品路线 MUST 先建立可信数据与只读选择体验，再 MAY 增加协作、审核自动化和组织治理。

### 4.2 Product Owner

- 一次诊断交付 MUST 包含首选、备选、排除理由和下一步场景入口，且 MUST NOT 只返回命令名。
- 内置场景的验收 MUST 要求所有节点可达、每个决策边有标签、每个命令有 CLI Variant、每个终点有完成含义。
- 命令目录的验收 MUST 支持按意图、生命周期、CLI、复杂度、前置条件和来源状态筛选。
- 社区 MVP MUST 支持导出、导入、预览、验证、fork 和来源署名，并 SHOULD 将公开托管与社交互动留到后续版本。
- 发布门 MUST 阻止 schema 错误、断链、缺失命令、未知 CLI、过期内置场景和未声明许可的社区包。

### 4.3 Subject Matter Expert

- 初始命令诊断 MUST 同时考虑字面意图与生命周期状态，并 MUST 将 `maestro` 的多步编排意图与 `maestro-next` 的单命令选择意图区分展示。
- `maestro-flow/chains/_intent-map.json` 的 50 个 pattern MUST 作为候选生成证据，并 MUST NOT 直接充当完整用户诊断模型。
- `maestro-flow/chains/_router.json` 的项目状态分支 MUST 作为生命周期证据，并 SHOULD 转译为用户可理解的状态标签。
- 复杂、跨阶段或高风险任务 SHOULD 推荐编排入口；边界明确的单动作任务 SHOULD 推荐原子命令；低置信度结果 MUST 展示并列候选而非伪造确定性。
- 知识闭环 MUST 按内容类型分流：稳定约束 SHOULD 使用 `spec-add`，单条可复用洞察 SHOULD 使用 `manage-learn`，多产物提取与分类路由 SHOULD 使用 `manage-harvest`。
- 已知链图中的终点 MUST 被解释为运行链完成状态，并 MUST NOT 自动等同于知识沉淀完成状态。

证据：`maestro-flow/chains/full-lifecycle.json`、`maestro-flow/chains/analyze-plan-execute.json`、`maestro-flow/.codex/skills/maestro/SKILL.md`、`maestro-flow/.codex/skills/maestro-next/SKILL.md`、`maestro-flow/.codex/skills/spec-add/SKILL.md`、`maestro-flow/.codex/skills/manage-learn/SKILL.md`、`maestro-flow/.codex/skills/manage-harvest/SKILL.md`。

### 4.4 Data Architect

- 规范化模型 MUST 至少包含 `command_id`、`canonical_name`、`aliases`、`intent_tags`、`lifecycle_tags`、`variants[]`、`prerequisites[]`、`effects[]`、`evidence[]`、`freshness` 和 `conflicts[]`。
- 每个 `variants[]` 项 MUST 包含 `platform`、`invocation`、`argument_hint`、`availability`、`source_path`、`source_revision`、`content_hash` 和 `parser_version`。
- 场景模型 MUST 将 command node、decision node、terminal node 分型，并 MUST 支持 entry、edge condition、max visits、CLI support 和 closure policy。
- 字段合并 MUST 使用字段级来源优先级，并 MUST 保留所有被覆盖值及覆盖理由。
- 同名实体合并 MUST 以稳定 ID 和语义证据为依据，并 MUST NOT 仅按文件名合并。
- 数据发布 MUST 生成不可变 manifest、schema version、source revision、构建时间、覆盖统计、warning 列表和内容摘要 hash。
- 翻译记录 MUST 使用独立 locale 表，并 MUST 关联源字段 hash、翻译状态、审校者和审校时间。

### 4.5 System Architect

- 项目 MUST 使用独立于 `maestro-flow/docs-site` 的应用与数据管线，并 MUST 只通过受控 source adapter 读取 `maestro-flow`。
- 数据流 MUST 采用 `discover -> parse -> normalize -> reconcile -> validate -> publish` 阶段，并 MUST 为每阶段输出机器可读诊断。
- 前端 MUST 只消费已验证的规范化快照，并 MUST NOT 在浏览器运行时抓取或解析仓库 Markdown。
- source adapter MUST 按来源类型隔离，以便 chains、Codex skills、Claude commands、Claude skills、workflows 和 guides 可独立升级解析器。
- 社区数据 MUST 存储在独立 namespace，并 MUST 经过验证后才能被标记为与内置数据兼容。
- 构建 MUST 支持 pinned revision 重放，且 SHOULD 支持两个 snapshot 之间的命令、变体、场景、翻译和冲突 diff。
- 未来服务端 MAY 提供账户、审核和私有集合，但静态快照浏览 MUST 保持可独立部署。

### 4.6 UX Expert

- 首屏 MUST 提供任务诊断、场景浏览和命令搜索三个直接入口，并 MUST NOT 显示空白节点画布。
- 诊断输入 MUST 限定为任务目标、项目状态、严谨度、时间预算和 CLI 环境五组，并 SHOULD 使用渐进披露减少首次负担。
- 诊断结果 MUST 先展示推荐理由和前置条件，再 MAY 展开完整 provenance 与冲突细节。
- 单个内置场景 SHOULD 限制为最多 12 个命令节点、路径深度最多 6、单个决策最多 3 个出边；超过任一限制时 MUST 拆分为子场景或集合。
- 图视图 MUST 提供线性步骤视图，且移动端 MUST 默认使用线性视图并 MAY 切换到缩放图视图。
- 用户 MUST 能从图节点进入命令详情、从命令详情查看所属场景、从诊断结果比较备选，且导航 MUST 保留原筛选状态。
- 低置信度诊断 MUST 使用比较态和缺失信息提示，并 MUST NOT 使用确定性成功文案。

### 4.7 UI Designer

- 界面 MUST 使用中文作为主要说明语言，命令名、参数、路径和 CLI 标识 MUST 保持技术原文。
- 工作界面 SHOULD 使用克制、信息密度适中的文档工具风格，并 MUST NOT 使用营销式大标题或装饰性卡片堆叠。
- CLI 选择 MUST 使用分段控件，来源与状态 MUST 使用一致的 badge，证据展开 MUST 使用侧栏或抽屉。
- 命令节点 MUST 有稳定尺寸，并 MUST 显示命令名、CLI、复杂度和状态；长文本 MUST 进入详情层而非扩大节点。
- 分支边 MUST 使用短标签描述条件，循环边 MUST 显示访问上限，终止节点 MUST 区分完成、阻断和可选闭环。
- 颜色 MUST NOT 成为 CLI、置信度或验证状态的唯一编码，且所有状态 MUST 同时提供文本或图标语义。
- 中文、英文和最长命令名的布局 MUST 通过桌面与移动视口验证，并 MUST NOT 出现文本遮挡或控件位移。

### 4.8 Test Strategist

- 每类 source adapter MUST 有真实 fixture、异常 fixture 和 golden normalized output，并 MUST 覆盖 frontmatter 缺失、重复名称、非法 JSON 和编码差异。
- schema 测试 MUST 验证 ID 唯一性、引用完整性、entry 可达性、terminal 可达性、分支上限、循环上限和 closure policy。
- reconciliation 测试 MUST 覆盖同名同义、同名异义、跨 CLI 参数差异、来源冲突和 stale source。
- 诊断测试 MUST 使用可审计的情景集，并 MUST 验证 top pick、备选、排除理由、CLI 可用性和低置信度降级。
- 快照测试 MUST 检测无解释删除、覆盖率下降、翻译 hash 漂移和内置场景兼容性退化。
- 社区包测试 MUST 包含 schema fuzzing、恶意链接、路径穿越字符串、敏感信息字段、未知命令和不兼容 revision。
- UI 验收 MUST 覆盖键盘导航、屏幕阅读器名称、颜色对比、缩放、移动线性视图和长中文文本。

## 5. Cross-Role Integration

系统 MUST 遵循以下数据与体验主线：`repository sources -> source adapters -> normalized snapshot -> diagnosis/catalog/graphs -> localization/provenance -> community package`。

| 接口 | 上游交付 | 下游约束 | 集成决定 |
|------|----------|----------|----------|
| Source adapters -> Data model | 解析值、source path、revision、hash、parser warning | Catalog、Graph、Localization | adapter MUST 输出统一 evidence envelope，并 MUST NOT 丢弃原始定位。 |
| Catalog -> Diagnosis | 命令实体、CLI variants、前置条件、意图与生命周期标签 | 推荐器 | 诊断器 MUST 只推荐目标 CLI 当前可用的 variant。 |
| Chains -> Scenario graphs | entry、node、edge、decision、terminal、max visits | 图与线性视图 | 场景层 MUST 保留结构事实，并 SHOULD 添加不改变语义的中文解释层。 |
| Diagnosis -> Scenario graphs | 首选命令、备选命令、profile、理由、置信度 | 路径定位 | 图视图 MUST 聚焦首选节点，并 MUST 标记备选进入点。 |
| Localization -> All surfaces | locale key、译文、source hash、review status | 搜索、目录、图、分享 | 所有表面 MUST 显示同一翻译状态，并 MUST 在 stale 时回退到标记后的源内容。 |
| Provenance -> All surfaces | evidence refs、conflicts、freshness | 详情、审核、发布门 | 用户可见结论 MUST 可下钻到来源，发布门 MUST 阻止无证据的内置内容。 |
| Community package -> Validator | graph、metadata、author、license、revision range、CLI support | 分享区 | 社区内容 MUST 在隔离区验证，并 MUST NOT 自动提升为 Built-in Scenario。 |
| Terminal node -> Closure policy | 产物类型、稳定性、数量、复用范围 | 闭环推荐 | 终点 MUST 根据 policy 选择 spec、learn、harvest 或无建议，并 MAY 同时展示多个互斥选项。 |

跨角色变更 MUST 先更新规范化 schema 或接口契约，再 SHOULD 更新各角色产物；任何破坏性 schema 变更 MUST 提升 schema major version。

## 6. Risks & Constraints

| 风险或约束 | 证据 | 必须采取的控制 |
|------------|------|----------------|
| 来源相互矛盾 | `chains/full-lifecycle.json` 终止于完成节点，而 `.codex/skills/maestro/SKILL.md` 的链表包含额外 harvest 尾链。 | 管线 MUST 标记字段冲突并保留双方证据，产品 MUST 将 harvest 解释为条件化闭环而非拓扑事实。 |
| CLI surface 不对称 | 当前 revision 含 78 个 Codex skills、45 个 Claude skills、65 个 Claude commands，Codex 与 Claude skill 名仅 8 个重叠。 | 目录 MUST 以 CLI Variant 建模，并 MUST NOT 用交集冒充完整覆盖。 |
| 过期 inventory | `maestro-flow/spec/inventory.json` 的 `generated_at` 为 2026-03-15，晚于该日期的源变更未被表达。 | inventory MUST 仅作提示性证据，并 MUST 在 revision 与 freshness 校验通过前拒绝作为 canonical input。 |
| docs-site 覆盖偏差 | `maestro-flow/docs-site/prebuild.js` 复制 Claude commands、Claude skills 与 guides，但未复制完整 Codex skills。 | 新管线 MUST 从仓库源目录直接发现内容，并 MUST NOT 复用 docs-site copied tree 作为输入。 |
| 手工元数据漂移 | `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx` 内嵌命令和场景说明。 | 可发布目录 MUST 由规范化快照生成，手工策展内容 MUST 仅引用稳定 ID。 |
| 图规模失控 | `chains/quality-loop.json` 含循环与 `max_visits`，大型场景可能在移动端难以理解。 | 图验证器 MUST 执行规模与循环上限，UI MUST 提供线性回退。 |
| 翻译陈旧 | 源定义持续变化，中文译文可能保持旧语义。 | 每条译文 MUST 绑定 source hash 与 revision，hash 变化后 MUST 转为 stale。 |
| 推荐过度自信 | 关键词与项目状态可能产生不同候选。 | 诊断器 MUST 记录分类理由和排除项，低置信度时 MUST 展示比较而非自动收敛。 |
| 社区内容安全与隐私 | 场景包可能包含私有路径、资产引用、恶意链接或不兼容命令。 | 导入器 MUST 默认不信任社区包，并 MUST 在展示前执行 schema、隐私、链接、许可和兼容性检查。 |
| 外部产品模式误用 | ComfyUI、Node-RED、n8n 与 React Flow 面向更宽泛的工作流生态。 | 本项目 SHOULD 借鉴图数据、模板依赖、分享和发现模式，并 MUST NOT复制其无限画布或通用自动化产品边界。 |

## 7. Source Reliability

### 7.1 当前证据事实

- 当前 revision 含 13 个命名场景图、38 个单命令图、50 个 intent pattern，fallback 为 `singles/quick`。
- 当前 revision 含 78 个 Codex skill 目录、45 个 Claude skill 目录和 65 个 Claude command 文件。
- Codex `maestro-next` MUST 通过 `maestro ralph skills --platform codex` 校验项目与全局 skill；Claude `maestro-next` MUST 从 Claude command surface 解析候选，因此产品 MUST 显示平台差异。
- `manage-learn` MUST 追加单条洞察到 append-only learning store；`manage-harvest` MUST 从多个产物提取、去重并路由；`spec-add` MUST 记录稳定规范条目。

### 7.2 字段级优先级

| 优先级 | 来源 | 允许主导的字段 | 规范性规则 |
|--------|------|----------------|------------|
| 1 | `maestro-flow/chains/*.json`、`chains/_intent-map.json`、`chains/_router.json` | 已知拓扑、entry、edge、decision、terminal、loop bound、基础 intent route | 图结构 MUST 优先采用有效 chain JSON；缺失语义 MUST 转交下一层补充。 |
| 2 | `maestro-flow/.codex/skills/*/SKILL.md`、`.claude/commands/*.md`、`.claude/skills/*/SKILL.md` | 实际名称、描述、参数、调用方式、平台约束、工具与副作用 | 平台行为 MUST 由对应 CLI 的定义主导，跨平台内容 MUST NOT 相互覆盖。 |
| 3 | `maestro-flow/workflows/*.md` | 详细阶段、存储位置、错误、操作契约 | workflow SHOULD 补充操作细节；与平台定义冲突时 MUST 标记 conflict。 |
| 4 | `maestro-flow/guide/*.md` | 教学解释、术语、示例、用户心智模型 | guide MAY 提供中文解释与别名，但 MUST NOT 单独创建权威命令事实。 |
| 5 | `maestro-flow/spec/inventory.json`、`maestro-flow/docs-site/**` | 覆盖线索、历史产品证据、漂移检测 | 这些来源 MUST 被标记为 secondary，并 MUST NOT成为本项目架构或 canonical catalog。 |
| 外部 | ComfyUI、Node-RED、n8n、React Flow | 产品模式、分享模式、图交互模式 | 外部证据 MAY 影响产品设计，并 MUST NOT 用于断言 Maestro 命令语义。 |

### 7.3 Provenance 与冲突规则

- 每个规范化字段 MUST 保存 `selected_value`、`selected_source`、`all_observations[]`、`resolution_rule` 和 `status`。
- `status` MUST 至少支持 `verified`、`conflicted`、`stale`、`missing` 和 `community-unverified`。
- 相同 revision、相同 parser version 的重复构建 MUST 生成相同内容 hash。
- 删除命令、变体或场景 MUST 产生显式 tombstone，并 MUST NOT 通过缺失静默传播。
- 内置发布 MUST 对 conflict 和 missing 使用阻断门；解释性文本的 stale MAY 降级发布，但 MUST 显示状态。
- provenance UI SHOULD 展示选中值与冲突摘要，并 MAY 展开完整来源片段。

仓库证据：`maestro-flow/.codex/skills/team-coordinate/SKILL.md` 与 `maestro-flow/.claude/skills/team-coordinate/SKILL.md` 展示了同名 skill 在协调模型与工具面的显著差异；`maestro-flow/workflows/harvest.md` 与 `maestro-flow/guide/harvest-guide.md` 展示了 workflow 细节和 guide 解释的分层关系。

## 8. Localization & Community Sharing

### 8.1 中文优先与未来 i18n

- 默认 locale MUST 为 `zh-CN`，中文标题、摘要、诊断理由和场景边标签 MUST 作为首要编辑内容。
- 命令名、参数、代码、路径、schema key 和 CLI invocation MUST 保持源语言与原始大小写。
- 所有可翻译文本 MUST 使用稳定 `message_key`，并 MUST 与结构化命令数据分离。
- 每条翻译 MUST 保存 `translation_source_hash`、`source_revision`、`translation_status`、`reviewer` 和 `reviewed_at`。
- 源 hash 变化后，翻译 MUST 立即标记为 stale；界面 MUST 显示 stale 状态，并 SHOULD 回退到带来源标识的最新源文本。
- 搜索索引 MUST 同时包含中文译名、中文别名、英文原名和调用语法，且 SHOULD 支持拼音首字母作为非权威辅助索引。
- 新 locale MAY 逐步覆盖内容，并 MUST 使用同一 provenance 与 freshness 规则。

外部证据：[ComfyUI 中文模板文档](https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx) 的 translation source hash 与 block hash 模式 SHOULD 被借鉴为 stale translation 检测模型；`maestro-flow/workflows/chinese-response.md` MAY 作为中文技术文本风格参考。

### 8.2 社区分享

- 社区场景包 MUST 是人类可读、可版本控制的 JSON 或等价结构化格式，并 MUST 包含 schema version、scenario ID、作者、许可、说明、graph、CLI support、Maestro revision range 和 evidence refs。
- 导出 MUST 默认排除本地绝对路径、私有仓库标识、环境变量值、会话内容和未声明资产。
- 导入 MUST 先展示依赖与兼容性预览，再 MUST 在隔离 namespace 中完成验证。
- 社区场景状态 MUST 区分 `unverified`、`validated`、`current`、`outdated`、`rejected`，且 MUST 显示验证 revision。
- fork MUST 保留 parent scenario ID、parent version 和修改摘要，且 SHOULD 支持差异视图。
- 搜索排序 SHOULD 优先兼容性、验证状态、任务匹配和作者信任，并 MUST NOT 仅按下载量或点赞量排序。
- Built-in Scenario 的晋升 MUST 经过维护者审核、证据补全和回归测试，并 MUST 生成新的内置 ID 或明确 lineage。

外部证据：[ComfyUI workflow](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx) 和 [template](https://raw.githubusercontent.com/Comfy-Org/docs/main/interface/features/template.mdx) 支持图与模板依赖的结构化分享；[ComfyUI share workflow](https://raw.githubusercontent.com/Comfy-Org/docs/main/cloud/share-workflow.mdx) 支持隐私与资产引用控制；[Node-RED Library](https://flows.nodered.org/) 支持 nodes、flows、collections 分层；[n8n Workflow Marketplace](https://n8n.io/workflows/) 支持按角色、场景、类别和作者发现内容。

## 9. Interaction Model

### 9.1 诊断入口

| 诊断维度 | 允许值示例 | 规范性行为 |
|----------|------------|------------|
| 任务目标 | 分析、规划、实现、审查、测试、调试、沉淀知识 | 诊断器 MUST 将目标映射到 intent candidates，并 MUST 保留未命中原文。 |
| 项目状态 | 未初始化、无 roadmap、有分析、有计划、已执行、质量阻断、里程碑完成 | 诊断器 MUST 使用状态排除前置条件不满足的命令。 |
| 严谨度 | 快速、标准、正式、多角色 | 诊断器 SHOULD 用严谨度区分原子命令、短链和完整编排入口。 |
| 时间预算 | 数分钟、单次会话、多阶段 | 诊断器 SHOULD 用时间预算调整链长度，并 MUST NOT 将时间预算当作跳过安全门的许可。 |
| CLI 环境 | Codex、Claude、未知 | 诊断器 MUST 仅推荐已验证 variant；未知环境 MUST 展示平台比较。 |

- 诊断结果 MUST 使用“首选 + 最多两个备选”的固定结构，并 MUST 显示理由、前置条件、预期产物、复杂度、CLI、置信度和证据状态。
- 复杂任务且存在可信 chain 时，首选 MAY 是 `maestro` 类编排入口；边界明确的单动作任务 SHOULD 优先原子命令或 `maestro-next` 类选择路径。
- top candidates 接近或证据冲突时，结果 MUST 进入比较态，并 MUST 显示补充信息标签而非继续自动收敛。
- fallback MUST 指向命令目录或低风险快速入口，并 MUST 标记为低置信度；`chains/_intent-map.json` 的 `singles/quick` fallback MUST NOT 被解释为普遍最佳选择。

### 9.2 场景与目录

- 场景页 MUST 同时提供图视图和线性视图，且两种视图 MUST 使用同一 graph data。
- 图节点 MUST 支持命令详情、前置条件、CLI variant、来源状态和预期产物下钻。
- 命令目录 MUST 支持搜索、筛选、比较和稳定 URL，并 SHOULD 允许按内置场景与社区集合反向导航。
- 命令详情 MUST 将“共同语义”与“CLI 变体”分区，并 MUST 显示每个变体的调用方式与来源。
- provenance 抽屉 MUST 显示 revision、path、hash、解析时间、冲突和 freshness，并 MAY 提供源文件定位复制操作。

### 9.3 条件化闭环

| 终点信号 | 推荐 | 规范性规则 |
|----------|------|------------|
| 单条、可复用、仍处于主动工作中的洞察 | `manage-learn` | 产品 SHOULD 推荐单条追加式记录，并 MUST 显示其 append-only 特性。 |
| 稳定的架构约束、约定、模式或质量规则 | `spec-add` | 产品 SHOULD 推荐规范化持久化，并 MUST 要求用户确认稳定性与类别。 |
| 多个完成产物需要提取、去重并路由到 wiki、spec 或 issue | `manage-harvest` | 产品 SHOULD 推荐批量闭环，并 MUST 显示 provenance、confidence 与 dedup 行为。 |
| 无可复用知识、任务尚未完成或证据不足 | 无闭环命令 | 产品 MUST 不显示强制尾链，并 MAY 提供稍后处理入口。 |

证据：`maestro-flow/workflows/learn.md`、`maestro-flow/workflows/harvest.md`、`maestro-flow/.codex/skills/spec-add/SKILL.md`、`maestro-flow/.codex/skills/manage-learn/SKILL.md`、`maestro-flow/.codex/skills/manage-harvest/SKILL.md`、`maestro-flow/guide/maestro-workflow-diagnosis.md`。

图组件实现 MAY 采用 [React Flow](https://reactflow.dev/learn) 或 [xyflow](https://github.com/xyflow/xyflow)，但产品规则 MUST 独立约束节点规模、移动回退和只读优先体验。

## 10. Feature Decomposition

以下 8 个功能 MUST 通过稳定 schema 和 fixture 解耦，并 MUST 能分别实现、演示和验收。

| ID | 功能 | 独立交付边界 | 验收条件 |
|----|------|--------------|----------|
| F-001 | Source Registry & Snapshot Builder | MUST 发现 chains、Codex skills、Claude commands、Claude skills、workflows 和 guides，并 MUST 发布带 manifest 的规范化快照。 | 相同 pinned revision MUST 可重复构建相同 hash；解析错误、覆盖统计和 source refs MUST 可见。 |
| F-002 | Command Catalog & CLI Variants | MUST 提供命令实体、Codex/Claude variants、搜索、筛选、比较和稳定详情 URL。 | 每个命令 MUST 至少有一个证据化 variant；同名异义与平台缺失 MUST 正确展示。 |
| F-003 | Initial Command Diagnosis | MUST 根据五维 Diagnosis Profile 输出首选、备选、理由、排除项、置信度和 CLI 可用性。 | 情景测试集 MUST 验证推荐与降级；低置信度 MUST 进入比较态。 |
| F-004 | Bounded Scenario Graph Explorer | MUST 渲染内置有限图、决策边、循环上限、终点、线性回退和节点详情入口。 | 图 MUST 通过可达性与规模验证；桌面和移动视图 MUST 保持可读。 |
| F-005 | Provenance, Conflict & Freshness | MUST 提供字段级来源、revision、hash、冲突、stale 和 tombstone 展示及发布门。 | 无证据内置字段 MUST 被阻断；冲突与 stale MUST 可从任一相关页面下钻。 |
| F-006 | Chinese-first Localization Pipeline | MUST 提供 `zh-CN` 默认内容、stable message keys、source-hash drift 和未来 locale 扩展。 | source hash 变化后译文 MUST 自动 stale；中文、英文原名和调用语法 MUST 可检索。 |
| F-007 | Community Scenario Packages | MUST 支持结构化导出、导入预览、验证、隔离存储、版本、许可、fork lineage 和状态标记。 | 恶意或不兼容 fixture MUST 被拒绝；合法包 MUST 可无损 round-trip。 |
| F-008 | Conditional Knowledge Closure | MUST 按终点信号推荐 `spec-add`、`manage-learn`、`manage-harvest` 或无建议。 | 规则测试 MUST 覆盖稳定约束、单条洞察、多产物回收和无闭环四类结果，且 MUST 不生成通用强制尾链。 |

## 11. Decision Tracking

| # | Decision | Choice | Source (user / code / default) |
|---|----------|--------|--------------------------------|
| 1 | Brainstorm mode | Full multi-role analysis | user |
| 2 | Role selection and count | 8 roles: product-manager, product-owner, subject-matter-expert, data-architect, system-architect, ux-expert, ui-designer, test-strategist | user |
| 3 | Upstream context | None; project state contains no prior artifacts | code |
| 4 | Research and visual direction | Enable external product research and the product identity / DESIGN.md sub-pipeline | user |
| 5 | Existing docs-site boundary | `maestro-flow/docs-site` is reference evidence only; this project MUST remain an independent wiki product and MUST NOT inherit or conflate the existing site's architecture | user |
| 6 | Wave 1 checkpoint | Proceed to product identity, visual direction, and multi-role analysis | user |
| 7 | Product register | Product tool surface; design serves repeated command-selection work rather than marketing or conventional documentation | user |
| 8 | Primary users | Serve novices through progressive diagnosis and frequent users through direct search, comparison, and scenario access | user |
| 9 | Core success moment | Quickly deliver an evidence-backed primary command and bounded continuation chain; comprehensive command learning is secondary | user |
| 10 | Brand personality | Clear, trustworthy, restrained | user |
| 11 | Positive references | Linear and Raycast for tool hierarchy; ComfyUI only for graph expression, not unrestricted-canvas complexity | user |
| 12 | Anti-references and accessibility | Reject marketing pages, traditional docs trees, decorative card walls, and infinite canvases; target WCAG 2.2 AA with keyboard, reduced-motion, and non-color encoding support | user |
| 13 | Visual direction | Variant A selected: Flat Functional with Inter, teal navigation/trust states, orange decisive actions, and product-boundary normalization | user |
| 14 | Wave 2 checkpoint | Proceed with the eight completed role analyses to cross-role review | user |
| 15 | Remaining cross-role findings | Accept G-001 through G-004 and S-001 through S-004 as shared-contract completions | user |

## 12. Cross-Role Resolutions

| Finding | Kind | Targets | Resolution | Result |
|---------|------|---------|------------|--------|
| C-001 | conflict | product-manager/analysis.md `Cross-Cutting Positions`; ux-expert/analysis.md `2.3 Cross-Cutting Positions`; ui-designer/analysis.md `Cross-Cutting Positions` | Diagnosis is the default root workspace; Diagnosis, Scenarios, Commands, and Plaza remain peer top-level destinations; Search and built-in Scenarios are present in the first viewport; direct expert routes bypass diagnosis. | all targets annotated |
| G-001 | gap | product-owner/analysis.md `Decisions`; test-strategist/analysis.md `Cross-Cutting Positions` | Diagnosis benchmark governance has named Product/SME ownership, independent dual annotation, documented adjudication, protected versioned holdout sets, and confidence calibration. | all targets annotated |
| G-002 | gap | data-architect/analysis.md `Interfaces`; system-architect/analysis.md `Cross-Cutting Positions`; ui-designer/analysis.md `Decisions` | Trust is modeled through separate `evidence_status`, `authority_tier`, and `release_severity` contracts with validated mappings and distinct presentation. | all targets annotated |
| G-003 | gap | system-architect/analysis.md `Decisions`; test-strategist/analysis.md `Interfaces` | Community import policy is versioned and bounded by bytes, expansion ratio, file count, nesting, graph depth, resource budgets, URL schemes, external resources, normalized paths, and licenses. | all targets annotated |
| G-004 | gap | system-architect/analysis.md `Interfaces`; ux-expert/analysis.md `2.2 Interfaces`; test-strategist/analysis.md `Decisions` | Snapshot activation is atomic; failed updates retain the last verified snapshot and different snapshot shards are never mixed. | all targets annotated |
| S-001 | synergy | product-manager/analysis.md `Interfaces`; system-architect/analysis.md `Cross-Cutting Positions` | Immutable snapshots, atomic promotion, local diagnosis, evidence health, and last-known-good fallback form one trusted read loop. | all targets annotated |
| S-002 | synergy | data-architect/analysis.md `Decisions`; ux-expert/analysis.md `2.2 Interfaces`; test-strategist/analysis.md `Interfaces` | A versioned `DecisionTrace` is shared by diagnosis explanation, comparison, scenario focus, evidence inspection, state restoration, and test replay. | all targets annotated |
| S-003 | synergy | subject-matter-expert/analysis.md `Interfaces`; product-owner/analysis.md `Interfaces` | CLI Variant eligibility is the common executable axis for catalog, diagnosis, graphs, community compatibility, and closure. | all targets annotated |
| S-004 | synergy | system-architect/analysis.md `Interfaces`; ui-designer/analysis.md `Interfaces` | Validated community scenarios reuse typed graph and terminal interfaces while preserving separate namespace, lineage, authority, and trust presentation. | all targets annotated |

### 12.5 Boundary Grill Results

| # | Type | Conflict | Resolution | Evidence |
|---|------|----------|------------|----------|
| C-001 | product IA | Peer entry modes conflicted with a diagnosis-root first viewport. | RESOLVED: use a diagnosis-default workspace with peer top-level navigation and direct expert bypass. | `product-manager/analysis.md:39`; `ux-expert/analysis.md:61`; `ui-designer/analysis.md:52,115` |
