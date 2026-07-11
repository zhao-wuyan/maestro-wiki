# Test Strategist Analysis: Maestro Command-Choice Wiki

Evidence baseline: `maestro-flow@125c61e8fbc4415a4d96342b0903d55a3ce8428b` (2026-06-26). The product is independent from `maestro-flow/docs-site`; that site is drift evidence only.

## 1 Role Mandate

本角色负责定义一套可审计、可重放、风险驱动的质量策略，使“选对首个命令”建立在可信快照、CLI 变体、可解释规则和可验证用户结果上。测试 MUST 覆盖 `discover -> parse -> normalize -> reconcile -> validate -> publish` 全链路，并 MUST 把数据正确性、推荐正确性、图有效性、中文内容新鲜度、社区输入安全、可访问性和真实任务成功视为同一发布合同。

测试 MUST 使用 pinned revision 的真实文件作为 fixture，而 MUST NOT 只使用理想化 mock。关键规则 SHOULD 同时具备示例测试、属性测试和变异测试；发布候选 MUST 能从 manifest 重放全部断言。低置信度、来源冲突或 CLI 未知时，测试 MUST 验证产品降级到比较或无匹配状态，MUST NOT 接受伪造确定性。视觉回归 MAY 辅助发现布局漂移，但 MUST NOT 代替语义、键盘和屏幕阅读器验收。

核心证据包括 `chains/_intent-map.json`、`chains/_router.json`、`chains/full-lifecycle.json`、`chains/quality-loop.json`、`.codex/skills/*/SKILL.md`、`.claude/commands/*.md`、`.claude/skills/*/SKILL.md`、`workflows/*.md`、`guide/*.md`、`spec/inventory.json`、`src/coordinator/graph-loader.ts` 和 `src/coordinator/intent-router.ts`。外部模式来自 [ComfyUI workflow/template/share](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx)、[Node-RED Library](https://flows.nodered.org/)、[n8n Workflow Marketplace](https://n8n.io/workflows/) 与 [React Flow](https://reactflow.dev/learn)。

## 2 Decision Digest

### Decisions

> **Cross-Role Resolution (G-004)**: Tests MUST cover corrupted pointers, unsupported schemas, missing shards, digest mismatches, partial caches, offline startup, and rollback. Acceptance requires atomic activation of one complete snapshot and preservation of the last verified snapshot on every failure.

| Feature | Test decision | Release consequence | Primary evidence |
|---|---|---|---|
| F-001 Source Registry & Snapshot Builder | 每类 adapter 使用真实、异常、golden 三组 fixture，并执行跨 OS 的 pinned-revision 重放。 | 相同 revision、parser/policy 版本 MUST 产生相同 semantic digest；来源族缺失、无解释覆盖下降或非确定性 MUST 阻断发布。 | `chains/*.json`; Codex/Claude frontmatter; `spec/inventory.json` |
| F-002 Command Catalog & CLI Variants | Command Entity 与 Codex skill、Claude command、Claude skill 分层做 contract test。 | 同名异义、参数差异和平台缺失 MUST 保留；不存在的 variant MUST NOT 被合成。 | Codex/Claude `maestro-next`; Codex/Claude `team-coordinate` |
| F-003 Initial Command Diagnosis | 建立双人标注、版本化的 Diagnosis Profile benchmark，并记录完整 recommendation trace。 | 硬前置、CLI 可用性和 trust gate MUST 达到 100% 正确；top pick、备选、排除项和低置信降级均须回放。 | `_intent-map.json`; `_router.json`; `maestro-next` contracts |
| F-004 Bounded Scenario Graph Explorer | 对 graph data 运行 schema、引用、可达性、有限循环和规模属性测试，再验证图/线性视图语义等价。 | 无 entry、断边、不可达 terminal、无界循环或超预算图 MUST 被隔离；无效图 MUST NOT 进入正常 UI。 | `full-lifecycle.json`; `quality-loop.json`; `graph-loader.ts` |
| F-005 Provenance, Conflict & Freshness | 用 source mutation 和 snapshot diff 验证字段选择、冲突、stale、missing 与 tombstone 状态。 | 无 evidence 的内置事实、关键冲突和静默删除 MUST 阻断；解释性 stale MAY 降级发布但必须可见。 | chain/skill 冲突；stale `spec/inventory.json`; docs-site drift |
| F-006 Chinese-first Localization Pipeline | 对每条可翻译记录执行 source-hash mutation、技术 token 保真和跨语言搜索测试。 | 源 hash 改变后译文 MUST 立即 stale；命令名、参数、路径、schema key 和 hash MUST 保持原样。 | `workflows/chinese-response.md`; ComfyUI translation hash pattern |
| F-007 Community Scenario Packages | 所有包按不可信输入处理，结合 schema fuzzing、恶意 corpus、隔离验证和 canonical round-trip。 | 路径穿越、敏感字段、恶意 URL、未知命令、缺失许可或不兼容 revision MUST 被拒绝或隔离，且 MUST NOT 进入 built-in index。 | guidance 8.2; ComfyUI dependency/privacy; Node-RED/n8n discovery |
| F-008 Conditional Knowledge Closure | 使用四类决策表与 CLI-aware 变形测试验证闭环 policy，且与 graph terminal 独立测试。 | `spec-add`、`manage-learn`、`manage-harvest` 或无建议 MUST 由信号决定；通用强制尾链 MUST 永久失败。 | `spec-add`; `manage-learn`; `manage-harvest`; `full-lifecycle.json` |

### Interfaces

> **Cross-Role Resolution (G-003, S-002)**: Package validation MUST test size, expansion ratio, file count, nesting, graph depth, CPU/time budget, URL schemes, external-fetch suppression, and license outcomes with stable error codes. Diagnosis, scenario-focus, evidence, and UI tests MUST replay the published versioned `DecisionTrace` directly.

| Interface | Test contract | Required assertions |
|---|---|---|
| Source registry -> Adapter | 输入为 repository-relative path、revision、git blob hash、adapter/parser version。 | 发现集合完整、路径规范化、原始定位保留、异常隔离、diagnostic 稳定。 |
| Adapter -> Normalizer | 输出 typed observations 与 evidence envelope。 | golden normalized output 精确匹配；未知字段保留诊断；编码和换行差异不改变语义。 |
| Reconciler -> Publisher | 输出 resolved fields、conflicts、tombstones、coverage 和 validation report。 | 字段优先级可解释；critical conflict/missing 阻断；manifest 中的每个 digest 可复算。 |
| Catalog -> Diagnosis | 输出 command IDs、variants、prerequisites、tags、effects、trust state。 | 排序前先过滤无 CLI variant、前置不满足、revision 不兼容和阻断 trust。 |
| Diagnosis -> Scenario | 输出 profile、primary/alternatives、exclusions、confidence、scenario focus、snapshot/policy IDs。 | 同一输入可重放；聚焦节点与推荐 trace 一致；低置信状态不被 UI 改写。 |
| Graph data -> Graph/Linear UI | 两种视图消费同一 typed graph。 | 节点、边、条件、terminal、max visits 和选择状态语义等价。 |
| Locale -> All surfaces/search | 输出 message key、source field/hash/revision、status 和 fallback。 | 所有页面状态一致；stale 回退有标签；中文、英文原名、别名和 invocation 可检索。 |
| Package bytes -> Quarantine validator | 先限制大小/深度，再解析、验证、兼容性检查和内容消毒。 | 未验证内容不可执行、不可加载外部资产、不可进入 active index；失败理由机器可读。 |
| Product telemetry -> Task-success review | 仅记录枚举维度、snapshot、confidence、选择变化和错误码。 | 原始任务文本、路径、仓库名和包内容 SHOULD NOT 被采集；指标可关联 benchmark 版本。 |

### Cross-Cutting Positions

> **Cross-Role Resolution (G-001)**: Confidence bands MUST be calibrated against held-out, versioned cases. Benchmark edits MUST preserve reviewer identity, rationale, disagreement resolution, and semantic diff; policy changes MUST replay regression and untouched holdout sets.

| Position | Decision |
|---|---|
| Evidence over snapshots | Snapshot test 只用于稳定序列化；命令路由、冲突处理和安全规则 MUST 有可读断言，避免“错误被批准”为新 golden。 |
| Determinism | semantic digest MUST 排除构建时间并固定 key/order/path/newline；至少在 Windows 与 Linux runner 重放三次。原始 source blob hash 与规范化 digest MUST 分开验证。 |
| Test data ownership | `data/fixtures/sources/{chains,codex-skills,claude-commands,claude-skills,workflows,guides}` SHOULD 保存裁剪后的真实 fixture、许可/来源和 expected diagnostics；golden 更新需人工审查 semantic diff。 |
| Rule transparency | 诊断和闭环 policy MUST 是版本化纯函数；测试 MUST 能输出命中信号、权重、硬排除和 tie/compare 原因。 |
| Compatibility | 当前 schema major 与声明支持的 minor/revision range MUST 有矩阵测试；未知 major MUST fail closed，旧 snapshot MUST 保持可读或提供明确迁移错误。 |
| Accessibility | WCAG 2.2 AA 是发布门。自动扫描 MUST 配合键盘、缩放、屏幕阅读器和移动线性视图的人工脚本。颜色 MUST NOT 是唯一编码。 |
| Security boundary | community namespace、built-in namespace 和 search index MUST 有隔离 contract；任何失败包 MUST NOT 产生活动链接、脚本、资产请求或路径访问。 |
| User outcome | 代码覆盖率不能证明推荐有用。每个 milestone SHOULD 运行 novice/frequent-user task study，并将失败回灌到 benchmark 与 UX backlog。 |

### Findings Summary

| Feature | Verified finding | Test decision |
|---|---|---|
| F-001 | pinned tree 有 78 Codex skills、45 Claude skills、65 Claude commands、13 named graphs、38 single graphs 和 50 intent patterns。 | baseline coverage fixture MUST 锁定来源族与计数，任何下降必须有 tombstone 或显式批准。 |
| F-002 | Codex/Claude skill 名仅 8 个重叠；同名 `team-coordinate` 分别使用 CSV waves 与 dynamic team-worker。 | variant contract MUST 比较 invocation、arguments、tools、execution model 和 availability，而非只比较名称。 |
| F-003 | `intent-router.ts` 采用 ordered first-match，并在未知输入回退 `singles/quick`。 | intent map 只生成候选；benchmark MUST 证明 profile/state/CLI 过滤后才形成用户推荐。 |
| F-004 | 53 个 chain JSON 的 `$schema` 均无法按声明路径解析；`full-lifecycle.json` 另有 3 个 dangling targets。 | 这些文件成为 negative real fixtures；发布 validator MUST 独立完成引用、可达性和边界验证。 |
| F-005 | `spec/inventory.json` 标注 `2026-03-15`、含 `D:/maestro2/...` 机器路径，且 29/19 计数远低于当前 surface。 | freshness 和 coverage-delta 测试 MUST 阻止 inventory 成为 canonical，并验证路径脱敏。 |
| F-006 | 当前 Markdown checkout 使用 CRLF 且无 UTF-8 BOM；源内容包含中英混合与技术 token。 | adapter fixture MUST 加入 LF、BOM、无效 UTF-8 和 Unicode normalization 变体，保持技术 token 与语义稳定。 |
| F-007 | 外部 graph/package 模式会暴露 dependencies、assets、作者与兼容性信息。 | import preview MUST 在渲染前给出依赖、隐私、许可和 revision 报告；popularity MUST NOT 提升 trust。 |
| F-008 | named chain graph 不把 harvest 作为统一 terminal，而 skill/workflow 又描述不同闭环行为；Claude 还缺少 `manage-learn` command。 | closure policy MUST 独立于 topology 并按 CLI 过滤；缺失 variant MUST 显示不可用而非伪造调用。 |

## 3 Test Strategy

### 3.1 Test Layers

| Layer | Scope | Representative tests | Gate |
|---|---|---|---|
| L0 Static contracts | schemas, registries, policy files, locale keys | JSON/YAML schema, duplicate IDs, forbidden absolute paths, policy hash inclusion | Every change |
| L1 Adapter unit/golden | six source families plus intent/router special adapters | real/invalid/golden fixtures, frontmatter list/scalar forms, malformed JSON, CRLF/LF/BOM/encoding | Every change |
| L2 Reconcile/contract | identity, field precedence, provenance, conflicts, variants | same-name same/different semantics, observation retention, tombstone, stale inventory | Every change |
| L3 Property/model | graph, diagnosis, closure, package parser | generated bounded graphs, metamorphic profile changes, canonical round-trip, parser fuzz/no-crash | Every change; extended nightly |
| L4 Snapshot integration | full pinned revision build and semantic diff | three replay builds, cross-OS digest, coverage delta, manifest integrity, rollback artifact | Pull request candidate + release |
| L5 Component/a11y | catalog, diagnosis, graph/linear, evidence drawer, import preview | keyboard, accessible names, focus restore, contrast, 200%/400% zoom, long Chinese, reduced motion | Pull request for UI |
| L6 End-to-end journeys | diagnosis -> compare -> evidence -> scenario; search; import; closure | browser matrix, mobile linear default, offline/static snapshot, corrupted snapshot fallback | Release candidate |
| L7 Human/user outcome | novice and frequent-user tasks | command-choice success, rationale comprehension, time-to-choice, unsafe misconception, recovery | Milestone/beta gate |

### 3.2 Coverage Targets

| Area | Target |
|---|---|
| Extraction | 100% registered adapter types have at least one pinned real fixture, one abnormal fixture and one reviewed golden. Required source-family discovery and every published field evidence link MUST be 100%. |
| Determinism | Three consecutive builds on each supported OS MUST produce identical semantic digests; artifact digest verification and manifest reference integrity MUST be 100%. |
| Graphs | 100% node/edge references valid; unique entry; at least one reachable terminal; all reachable nodes can reach an allowed terminal or bounded loop exit; built-in limits `command <= 12`, `depth <= 6`, `decision fan-out <= 3`; every cycle has finite `max_visits`. |
| Diagnosis | Hard exclusions and unavailable-CLI prevention MUST be 100%. On a reviewed holdout set, top-1 SHOULD reach at least 90%, top-3 at least 98%, and conflict/unknown fixtures MUST enter compare/no-match with 100% recall. |
| Provenance/freshness | 100% visible facts resolve to evidence; critical conflict/missing and unexplained deletion gates have 100% negative-test coverage; stale translation/source mutations are detected on first build. |
| Localization | 100% technical-token preservation; 100% source-hash drift detection; zero duplicate message keys; search recall includes Chinese title/alias, English canonical name and invocation for every published command. |
| Community safety | 100% curated malicious fixtures rejected/quarantined; fuzz runs MUST have zero crash, hang, active link/asset fetch, built-in write or path escape; valid packages round-trip to canonical equality. |
| Accessibility | Zero axe critical/serious findings on primary screens; 100% critical journeys keyboard-completable; manual NVDA/VoiceOver smoke, 200% text zoom, 400% page zoom, reduced motion and mobile linear view pass before release. |
| Compatibility | Supported schema/revision matrix passes 100%; unknown major, invalid range and unsupported CLI fail closed with actionable diagnostics; last verified snapshot remains loadable after rollback. |
| User task success | Beta study SHOULD include at least 12 novices and 8 frequent users. At least 85% SHOULD choose a supported first command without moderator rescue, median first-choice time SHOULD be <= 2 minutes, and zero participant MAY leave believing a low-confidence or community-unverified result is verified. |

### 3.3 Risk-Based Prioritization

| Priority | Failure mode | Required cadence |
|---|---|---|
| P0 release blocker | wrong/unsupported command, missing evidence, nondeterministic snapshot, broken/unbounded graph, malicious package escape, trust-tier mixing | Every change plus full pinned replay on release candidate |
| P1 high | CLI variant merge, stale/conflict hidden, translation drift, closure misroute, keyboard/screen-reader failure, schema compatibility regression | Every affected pull request; nightly full suite |
| P2 medium | search ranking/recall, long-text/mobile layout, graph focus parity, import preview clarity, performance budget | Nightly and milestone regression |
| P3 low | non-semantic visual drift, secondary copy, optional analytics dashboard | Milestone review; MUST NOT mask P0/P1 failures |

P0/P1 tests SHOULD receive mutation-testing attention first. A flaky P0/P1 test MUST be quarantined only with an owner, issue, retained failure artifact and expiry; it MUST NOT be silently retried until green.

### 3.4 Tooling

| Need | Proposed tool/pattern | Rationale |
|---|---|---|
| Unit, contract, coverage | Vitest + V8 coverage | The pinned repository already uses Vitest 4.1.4 and colocated `*.test.ts`; the new product MAY reuse the convention without inheriting docs-site architecture. |
| JSON/YAML contracts | Ajv 2020-12, `yaml` parser with CST/source positions | Strict schema validation plus line-preserving evidence extraction; unresolved upstream `$schema` remains a diagnostic, not a parser dependency. |
| Property/fuzz tests | fast-check with fixed seeds and stored counterexamples | Generates graphs, profiles and packages while keeping failures replayable. |
| Graph invariants | A maintained graph library such as `graphology` plus explicit product-bound checks | Reachability, SCC/cycle and path-depth algorithms SHOULD use proven primitives; product limits remain local policy. |
| Browser/E2E | Playwright projects for Chromium, Firefox, WebKit and mobile viewports | Verifies static/offline loading, graph/linear parity, navigation state, long Chinese and snapshot rollback. |
| Accessibility | `@axe-core/playwright`, Testing Library semantics, manual NVDA + VoiceOver scripts | Automated rules catch broad failures; manual assistive-tech checks cover focus order, announcements and graph alternatives. |
| Security | schema fuzz corpus, URL/path sanitizer tests, dependency audit and time/memory limits | Community bytes are hostile input; parser resource ceilings and no-network rendering MUST be observable. |
| Golden/diff review | Canonical JSON serializer plus human-readable semantic diff artifact | Golden updates MUST show entity/variant/graph/locale/conflict deltas, never opaque blob replacement. |
| User research | Versioned task scripts, screen recording with consent, structured error taxonomy | Links task success back to profile/benchmark versions without collecting raw private repository data by default. |

## 4 File Index

| File | Purpose |
|---|---|
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | adapter fixtures, extraction correctness, stale source and deterministic snapshot tests |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | entity/variant reconciliation, search, compare and CLI compatibility tests |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | benchmark, route accuracy, calibration and task-success tests |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | schema, graph-theory, graph/linear parity and accessibility tests |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | evidence, conflict, stale, tombstone and release-gate tests |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | translation hash drift, token preservation, search and layout tests |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | package safety, compatibility, isolation, lineage and round-trip tests |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | closure decision-table, CLI-aware and graph-independence tests |
| [findings-pinned-source-fixtures.md](findings-pinned-source-fixtures.md) | verified pinned-source anomalies and fixture IDs |

## 5 Outstanding TODOs

1. Data/System owners MUST finalize v1 schemas, canonical serializer and semantic-digest exclusions before golden outputs are approved.
2. SME/Product owners MUST create a dual-reviewed diagnosis benchmark, resolve disagreement rules and hold back an unseen evaluation set.
3. Product MUST define the supported Maestro revision window and schema minor/major compatibility matrix for snapshots and community packages.
4. UX/UI owners SHOULD provide final keyboard order, screen-reader announcements, breakpoints and longest-string corpus for all primary journeys.
5. Security/Product owners MUST define allowed URL schemes, license allow/deny policy, package size/depth limits, moderation states and abuse retention.
6. Maintainers SHOULD decide whether upstream missing chain schemas and `full-lifecycle` dangling references are fixed upstream or retained as quarantined observations.
7. Localization owners MUST define clause granularity, reviewer workflow, fallback copy and whether pinyin indexing is included in MVP.
8. Analytics/Product owners SHOULD approve privacy-preserving task-success events and a research consent/retention policy before beta.
9. CI owners MUST select Windows/Linux runners, browser versions, NVDA/VoiceOver responsibility, fuzz duration and flaky-test governance.
