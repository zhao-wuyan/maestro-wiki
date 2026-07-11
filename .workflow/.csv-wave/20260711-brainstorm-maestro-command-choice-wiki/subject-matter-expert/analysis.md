# Subject Matter Expert Analysis: Maestro Command Choice Wiki

Evidence baseline: `maestro-flow@125c61e8fbc4415a4d96342b0903d55a3ce8428b`.

## 1. Role Mandate

本角色负责把 Maestro 的命令语义、路由边界、生命周期状态与知识闭环规则转译为可验证的产品决策。重点不是罗列命令，而是回答三个问题：用户此刻 SHOULD 先运行什么、为什么不选相似命令、哪些后续分支由项目状态或产物证据触发。结论 MUST 以 pinned revision 的 chain、CLI 定义、workflow 与 guide 交叉取证；同名命令的 Codex/Claude 行为 MUST 保留为独立 CLI Variant。chain terminal MUST NOT 被解释为知识沉淀完成，`spec-add`、`manage-learn`、`manage-harvest` 只能按知识形态与平台可用性条件化推荐。证据冲突、缺失 variant、失效 schema 引用和不可达图边 MUST 显式暴露，不能由产品文案静默修补。

## 2. Decision Digest

### Decisions

| Feature | SME decision | Normative consequence | Primary evidence |
|---|---|---|---|
| F-001 | 建立按来源类型隔离的 registry，并以 pinned revision 生成不可变 snapshot。 | builder MUST 直接发现六类源；MUST 执行 JSON、schema-reference、node-reference 与 availability 校验。 | `maestro-flow/chains/_intent-map.json`; `.codex/skills/*/SKILL.md`; `.claude/commands/*.md`; `.claude/skills/*/SKILL.md` |
| F-002 | Command Entity 只保存共同意图，调用、参数、执行模型和副作用全部下沉到 CLI Variant。 | 同名条目 MUST NOT 仅按文件名合并；缺失平台 variant MUST 显示为 unavailable。 | `.codex/skills/Maestro/SKILL.md` purpose/invariants; `.claude/commands/maestro.md` purpose/invariants; Codex/Claude `team-coordinate` definitions |
| F-003 | 诊断采用“路由域判定 -> 候选评分 -> 硬前置过滤 -> 低置信比较”四段式。 | `maestro-next` 的原子选择域、`maestro` 的静态编排域与 `maestro-ralph` 的自适应域 MUST 分开评分。 | `.codex/skills/maestro-next/SKILL.md:33-49,118-173`; `chains/_router.json`; `.codex/skills/maestro-ralph/SKILL.md:31-35` |
| F-004 | 场景图只发布结构完整、有限、可解释的 graph；终点仅表达链执行状态。 | missing target、无可达 terminal 或无循环上限的内置图 MUST 被隔离；closure MUST 作为独立 policy overlay。 | `chains/full-lifecycle.json`; `chains/quality-loop.json`; `chains/_router.json` |
| F-005 | 所有规范化字段保留 selected observation、全部 observations、resolution rule、freshness 与 conflict。 | 文档、router、chain 和 variant 的矛盾 MUST 可见；阻断级结构冲突 MUST 阻止 built-in 发布。 | `chains/brainstorm-driven.json`; `.codex/skills/Maestro/SKILL.md:462-484`; `.claude/commands/maestro-next.md:157-186` |
| F-006 | 中文解释按行为 clause 绑定 source hash，而非只按整文件绑定。 | 命令名、参数和路径 MUST 保持原样；conflicted clause MUST NOT 被翻译成确定性当前事实。 | `guide/maestro-workflow-diagnosis.md:52-89`; current `chains/_intent-map.json` |
| F-007 | 社区场景包引用稳定 command IDs、允许的 variants、revision range 和 evidence refs，不携带任意执行脚本。 | importer MUST 校验命令存在性、CLI 支持、分支目标、隐私与 closure policy；community MUST 与 built-in 分区。 | `chains/*.json` graph shape; guidance section 8.2 |
| F-008 | 闭环按“稳定规范 / 单条洞察 / 多产物回收 / 无闭环”四类分流。 | `spec-add`、`manage-learn`、`manage-harvest` SHOULD 条件化出现；产品 MUST NOT 自动追加通用 harvest 尾链。 | `.codex/skills/spec-add/SKILL.md`; `.codex/skills/manage-learn/SKILL.md`; `workflows/harvest.md:94-266` |

### Interfaces

> **Cross-Role Resolution (S-003)**: Every actionable reference from diagnosis, scenario nodes, community packages, and closure evaluation MUST resolve to a command ID plus an eligible CLI Variant or an explicit unavailable state. A shared command name alone MUST NOT be actionable.

| Interface | SME contract | Consumer obligation |
|---|---|---|
| Source adapter -> Normalizer | 输出原始名称、frontmatter、行为 clause、路径、revision、hash、parser warning。 | Normalizer MUST 保留 observation 粒度，不能只保留最终摘要。 |
| Chain adapter -> Scenario validator | 输出 entry、typed nodes、edge predicates、delegate graph、terminal 与 `max_visits`。 | Validator MUST 做跨节点引用和可达性检查，JSON parse 成功不等于可发布。 |
| Variant adapter -> Catalog | 输出 platform、invocation、arguments、allowed tools、execution model、state effects、availability。 | Catalog MUST 将 Codex skill、Claude command、Claude skill 分开展示。 |
| Catalog -> Diagnosis | 提供 command fingerprints、硬前置条件、candidate domain、平台可用性。 | Diagnosis MUST 先移除不可用/前置不满足候选，再评分。 |
| State evidence -> Diagnosis | 提供 initialized、roadmap、milestone、artifact type、review/UAT status。 | Diagnosis MUST 标明使用的是 coordinator-state route 还是 atomic-next route。 |
| Terminal -> Closure policy | 提供任务是否完成、产物数量、知识稳定性、复用范围、CLI。 | Closure policy MAY 推荐闭环命令，但 MUST NOT 改写原 graph topology。 |
| Provenance -> Localization | 提供 clause ID、source hash、revision、conflict/freshness。 | Localization MUST 在 hash 变化或 conflict 时标 stale/冲突，不得显示为“当前已验证”。 |
| Community package -> Validator | 提供 graph、first-command profile、variant constraints、revision range、license。 | Validator MUST 拒绝未知命令、任意 shell payload、断边与未声明来源。 |

### Cross-Cutting Positions

| Position | Decision |
|---|---|
| Router ownership | `_intent-map` 是候选生成证据，`_router` 是 coordinator continuation 证据，`maestro-next` 是原子推荐契约；三者 MUST NOT 合成一个无来源的“自然下一步”。 |
| First-command priority | 明确原子意图 SHOULD 直达原子命令；未知原子下一步用 `maestro-next`；稳定多步链用 `maestro`；链需要运行中重判时用 `maestro-ralph`。 |
| Epistemic commands | `grill` 验证已有主张，`brainstorm` 发散方案，`analyze` 形成证据化判断，`blueprint` 产正式规格，`plan` 产可执行任务；这些命令 MUST NOT 只按“都是前期工作”合并。 |
| CLI asymmetry | 平台不可用性是硬事实，不是 UX 缺口。产品 SHOULD 显示替代项，但 MUST NOT 冒充同一 invocation。 |
| Terminal semantics | `status: success` 只代表图运行完成；知识闭环、发布完成和里程碑完成是不同状态。 |
| Low confidence | top candidates 接近、来源冲突或 CLI 未知时 MUST 进入比较态，并显示被排除候选与缺失信息。 |
| Evidence silence | 来源未声明的前置条件、参数或副作用 MUST 保持 unknown；产品 MUST NOT 用 guide 示例补成规范事实。 |
| Historical guidance | 已被 pinned source 推翻的 guide clause SHOULD NOT 参与默认推荐评分，但 MAY 保留为历史证据。 |

### Findings Summary

| Feature | One decision-backed finding | Impact |
|---|---|---|
| F-001 | 53 个 chain JSON 的相对 `$schema` 引用均无法在声明位置解析；`full-lifecycle` 另有 3 个 missing node references。 | snapshot builder 需要自有结构验证与隔离区，不能只依赖 `$schema`。 |
| F-002 | 同名 `maestro` 在 Codex 中“协调器内顺序直调”，在 Claude 中“建 session 后交给 ralph executor”；同名 `team-coordinate` 也使用不同并发架构。 | 共同实体只能聚合意图，不可聚合执行模型。 |
| F-003 | 相同项目状态在 `_router` 与 `maestro-next` 中可能得到不同下一步，因为二者服务不同路由域。 | 诊断结果必须先说明“单命令推荐”还是“协调器续跑”。 |
| F-004 | `full-lifecycle` 的 `fix_plan`、`fix_execute` 目标不存在；可解析但不可完整遍历。 | 内置场景发布门必须检查边目标和 terminal 可达性。 |
| F-005 | `brainstorm-driven` chain JSON 与 Codex `maestro` chain table 的步骤集合不同，且 `verify` 在 Codex/Claude `maestro-next` 中路由不同。 | 冲突需要字段级保留，不能用 source priority 抹去。 |
| F-006 | 2026-06-23 的 diagnosis guide 声称 intent map 缺少 grill/blueprint/analyze-macro，但 pinned map 已包含这些 pattern。 | 解释层需要 clause hash 与 stale 标记。 |
| F-007 | 社区图若只携带命令名，会在跨 CLI 或 revision 变化时失去语义。 | package 必须绑定 command ID、variant constraints 和 revision range。 |
| F-008 | 13 个命名 chain graph 中没有一个包含 `manage-harvest`，但 coordinator chain tables 多次追加 harvest；`manage-learn` 同时被另一 skill 声称已替代。 | closure 必须是可冲突、可跳过、平台感知的 policy overlay。 |

## 3. Cross-Cutting Foundations

### 3.1 Pitfall Taxonomy

| ID | Pitfall | Concrete fingerprint | Required product response |
|---|---|---|---|
| P-01 | 同名异构 | Codex `team-coordinate` 使用 CSV waves；Claude `team-coordinate` 使用 dynamic `team-worker` + message bus。 | MUST 生成独立 variants，并显示 execution model 与 state path。 |
| P-02 | 路由域泄漏 | `_router` 可委派多步 graph；`maestro-next` 明确排除 orchestrators。 | MUST 先判定 router domain，再比较候选。 |
| P-03 | 语义邻近误合并 | grill/brainstorm/analyze/blueprint/plan 都发生在实现前，但产物与问题类型不同。 | SHOULD 展示“输入证据、输出产物、何时不要用”。 |
| P-04 | 拓扑与闭环混淆 | graph terminal 无 harvest；coordinator 表追加 harvest。 | MUST 将 closure 建模为 overlay，不得改写 graph。 |
| P-05 | 解析成功假阳性 | `full-lifecycle.json` JSON 有效但引用缺失节点。 | MUST 做 referential、reachability、loop-bound validation。 |
| P-06 | 目录快照漂移 | `maestro-help/index/catalog.json` 记录 63 commands/44 skills，而源目录为 65/45。 | MUST 从源目录发现，手工 catalog 仅作 observation。 |
| P-07 | 知识动作混淆 | `maestro-learn` 负责思考路由；`manage-learn` 负责单条记录；`manage-knowhow-capture` 又声明 insight 替代 former manage-learn。 | MUST 按 intent 与 storage contract 分开，并标记迁移 conflict。 |
| P-08 | 无平台替代幻觉 | Claude 无 `manage-learn.md`，Codex 有 `manage-learn/SKILL.md`。 | MUST NOT 输出不存在的 Claude invocation；MAY 展示显式替代项。 |

### 3.2 Pattern Fingerprints

| Fingerprint | Signals | Commands |
|---|---|---|
| Atomic selector | 只选一个 skill；无 session/goal；候选池排除 orchestrator。 | `maestro-next` |
| Small-task executor | 任务已理解、范围小、追求低仪式；可无 init；内部仍 analyze -> plan -> execute。 | `maestro-quick` |
| Static lifecycle coordinator | 一次分类得到有界 chain，按顺序执行；失败可停/续。 | `maestro`，但 execution model 按 CLI Variant 展示 |
| Adaptive lifecycle coordinator | 初始序列不确定，decision node 会重判并动态增删步骤。 | `maestro-ralph` |
| Adversarial validator | 已有 idea/plan/requirement，需要代码证据挑战假设。 | `maestro-grill` |
| Divergent synthesizer | 需要多角色观点、特性分解和冲突审查。 | `maestro-brainstorm` |
| Evidence investigator | 需要多维探索、评分、scope verdict 或 gap root cause。 | `maestro-analyze` |
| Formal specification producer | 需要 Product Brief/PRD/Architecture/Epics 与 readiness gate。 | `maestro-blueprint` |
| Execution planner | scope 已足够明确，需要 plan.json 与可验证 TASK 文件。 | `maestro-plan` |
| Knowledge closure | 单条稳定规则、单条洞察或多产物提取。 | `spec-add` / `manage-learn` / `manage-harvest` |

### 3.3 Domain-Silence Decisions

1. 当 source 没有声明某 CLI variant 时，目录 MUST 显示 unavailable，不能从同名另一平台推断。
2. 当 chain terminal 只写 `success` 时，产品 MUST NOT 推断已执行 harvest、spec 或 learn。
3. 当 guide 与 pinned source 冲突时，guide MAY 提供历史解释，但 MUST 标 stale，且不得主导命令行为。
4. 当 top1/top2 差距未知或评分证据不完整时，产品 SHOULD 展示并列比较，MUST NOT 伪造百分比置信度。
5. 当 `manage-learn` 与 `manage-knowhow-capture insight` 的替代关系未由统一迁移声明解决时，closure engine MUST 标记 conflict；Claude MAY 展示后者为平台替代，但 MUST NOT 命名为 `manage-learn` variant。
6. 当社区包缺少 evidence refs 或 revision range 时，导入 MAY 预览，但 MUST NOT 获得 current/validated 状态。

### 3.4 Differentiation Thesis

Maestro 命令选择的核心不是“最像哪个关键词”，而是识别用户当前缺少哪种确定性。缺少一个原子动作时选 selector；缺少链路时选 coordinator；缺少边界真实性时选 grill；缺少候选方案时选 brainstorm；缺少证据化判断时选 analyze；缺少正式约束包时选 blueprint；缺少可执行任务结构时选 plan。产品 MUST 先识别确定性缺口，再用项目状态和 CLI 可用性筛选首命令。关键词只能生成候选，MUST NOT 直接决定结果。

### 3.5 Crosswalk

| User situation | First command | Branch condition | Similar command excluded and why | Evidence clause |
|---|---|---|---|---|
| “下一步是什么”，只想执行一个动作 | `maestro-next` | 项目状态可读，目标 CLI variant 可验证。 | 排除 `maestro`：它构建并运行 chain。 | `.codex/skills/maestro-next/SKILL.md:8-20,33-49` |
| 已知是多步任务，链可一次确定 | `maestro` | scope 基本稳定，允许 session/chain。 | 排除 `maestro-next`：候选池禁止 orchestrator；排除 ralph：无需动态重判。 | `.codex/skills/Maestro/SKILL.md:8-19`; `.claude/commands/maestro.md:16-18` |
| 最优序列不清楚，预计质量门会改变步骤 | `maestro-ralph` | 需要 living chain 和 decision nodes。 | 排除 `maestro`：静态/一次选择语义不足。 | `.codex/skills/maestro-ralph/SKILL.md:31-35` |
| 小而明确的实现或修复 | `maestro-quick` | 范围小、模式已知；可无 `.workflow/`。 | 排除 `maestro-plan`：单独规划仪式过重；排除 `maestro-next`：用户已知要执行。 | `.codex/skills/maestro-quick/SKILL.md:8-39` |
| 已有方案，需要挑战假设和边界 | `maestro-grill` | 有可检查的 idea/plan/requirement，最好有代码证据。 | 排除 brainstorm：后者生成/扩展观点，不负责先证伪。 | `.codex/skills/maestro-grill/SKILL.md:7-15,48-89` |
| 需要多角色发散和产品功能分解 | `maestro-brainstorm` | 目标仍需观点扩展或跨角色决策。 | 排除 analyze：后者以证据探索和评分为主。 | `.codex/skills/maestro-brainstorm/SKILL.md:8-13,46-53` |
| 需要可引用的技术判断、影响面或 scope verdict | `maestro-analyze` | topic/phase 可定义，需多维证据。 | 排除 brainstorm：不以评分和 Go/No-Go 为核心。 | `.codex/skills/maestro-analyze/SKILL.md:8-17,88-101` |
| 需要正式 Product Brief/PRD/Architecture/Epics | `maestro-blueprint` | `.workflow/` 可初始化，接受 P0-P6 gates。 | 排除 brainstorm：不是正式规格包；排除 plan：不拥有产品规格。 | `.codex/skills/maestro-blueprint/SKILL.md:7-10,69-91` |
| scope 已确定，需要可执行任务与收敛标准 | `maestro-plan` | 有 phase、upstream artifact、directory 或 adhoc scope。 | 排除 analyze：分析不负责生成 TASK 执行合同。 | `.codex/skills/maestro-plan/SKILL.md:8-12,65-101,214-235` |
| 主动工作中出现一条可复用洞察 | `manage-learn`（Codex） | 目标是 append-only 单条记录，且该 variant 可用。 | 排除 `maestro-learn`：它路由学习分析；排除 harvest：无需批量提取。 | `.codex/skills/manage-learn/SKILL.md:8-16,41-58`; `.codex/skills/maestro-learn/SKILL.md:8-35` |
| 已形成稳定项目规则或架构约束 | `spec-add` | 用户确认稳定性、category 与 scope/平台前置。 | 排除 manage-learn：洞察尚可演化；排除 harvest：已有单条明确结论。 | `.codex/skills/spec-add/SKILL.md:8-39`; `.claude/commands/spec-add.md:12-28` |
| 多个完成产物需要提取、去重并路由 | `manage-harvest` | 任务已完成，有 artifact bundle，接受 preview/dedup/provenance。 | 排除 spec-add：它不负责多源提取；排除 manage-learn：无批量去重路由。 | `.codex/skills/manage-harvest/SKILL.md:8-18,51-82`; `workflows/harvest.md:94-266` |

## 4. File Index

| File | Purpose |
|---|---|
| `analysis-F-001-source-registry-snapshot-builder.md` | 来源权威、发现、结构验证与 snapshot 发布决策 |
| `analysis-F-002-command-catalog-cli-variants.md` | Command Entity、CLI Variant 与相似命令差异化 |
| `analysis-F-003-initial-command-diagnosis.md` | 首命令规则、评分、硬前置与低置信降级 |
| `analysis-F-004-bounded-scenario-graph-explorer.md` | graph 类型、分支、循环、终点与发布门 |
| `analysis-F-005-provenance-conflict-freshness.md` | 字段级来源、冲突、stale 与 tombstone |
| `analysis-F-006-chinese-first-localization-pipeline.md` | 中文 clause、技术 token、hash drift 与搜索 |
| `analysis-F-007-community-scenario-packages.md` | 社区 package、兼容性、信任与 fork lineage |
| `analysis-F-008-conditional-knowledge-closure.md` | `spec-add` / `manage-learn` / `manage-harvest` 条件分流 |
| `findings-source-conflicts.md` | 已验证的结构、路由、平台与知识迁移冲突登记 |

## 5. Outstanding TODOs

1. 上游 MUST 明确 `manage-learn` 是否正式弃用，以及 `.workflow/specs/learnings.md` 与 `.workflow/knowhow/INS-*` 的迁移关系。
2. 上游 SHOULD 修复 `chains/full-lifecycle.json` 的 `fix_plan`、`fix_execute` 引用并补回归 fixture。
3. pipeline owner MUST 决定 chain `$schema` 的发布位置；当前 53 个相对引用均不可解析。
4. product/data roles SHOULD 定义 router-domain 枚举，例如 `atomic-next`、`static-chain`、`adaptive-chain`、`state-continuation`。
5. test strategy MUST 增加 Codex/Claude `verify` 路由冲突、同名 `maestro` execution model、缺失 `manage-learn` variant 的 fixtures。
6. content owner SHOULD 标记 `guide/maestro-workflow-diagnosis.md` 中已被 pinned intent map 推翻的 clause 为 stale，而不是删除历史证据。
7. closure policy MUST 由用户确认“稳定性”和“产物完成度”两个信号；仅检测到 terminal success 不足以自动闭环。
