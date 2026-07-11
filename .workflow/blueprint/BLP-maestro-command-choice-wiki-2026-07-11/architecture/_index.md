---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
phase: 4
document_type: architecture-index
status: complete
generated_at: 2026-07-11T19:10:00+08:00
version: 1
dependencies: [../product-brief.md, ../requirements/_index.md, ../discovery-context.json]
---
# Architecture: Maestro Command Choice Wiki

## System Overview
采用 static-first 平台架构：构建侧从固定 `maestro-flow` 修订生成不可变 Trusted Snapshot；读取侧在浏览器或静态托管环境中完成目录、搜索、诊断和场景浏览。公共社区写入控制面后置，且不得成为内置读取路径依赖。

```mermaid
graph TD
  R[maestro-flow pinned revision] --> A[Source Adapters]
  A --> N[Normalize & Reconcile]
  N --> V[Validation & Publication Gate]
  V --> S[Content-addressed Snapshot]
  S --> C[Catalog/Search]
  S --> D[Diagnosis + DecisionTrace]
  S --> G[ScenarioGraph + Linear View]
  S --> L[Locale Bundles]
  P[Community Package] --> Q[Quarantine Validator]
  Q --> G
```

## Components
| Component | Responsibility | Dependencies |
|---|---|---|
| Source Registry | 固定修订、来源优先级和适配器清单 | Git, source policy |
| Snapshot Builder | discover/parse/normalize/reconcile | adapters, schemas |
| Publication Gate | 完整性、冲突、图、locale 和安全门禁 | validation policies |
| Snapshot Store | manifest、分片、索引、locale bundle | content hashes |
| Catalog/Search | Command、CLI Variant、过滤和比较 | one snapshot hash |
| Diagnosis Engine | 资格过滤、排序、比较降级 | catalog, policies |
| DecisionTrace Store | 解释、重放、场景聚焦 | session storage |
| Scenario Renderer | 图与线性同源呈现 | ScenarioGraph |
| Package Validator | 隔离社区包并输出稳定错误码 | import policy |

## Technology Stack
| Layer | Choice | Rationale |
|---|---|---|
| Build | TypeScript / Node.js | 与上游源码和解析生态一致 |
| Web | React-compatible static SPA | 本地确定性读取与丰富无障碍交互 |
| Graph | Proven library selected after prototype | 不手写布局、键盘和边交互核心 |
| Data | Versioned JSON shards + prebuilt indexes | 可缓存、可内容寻址、静态托管 |
| Search | BM25 baseline, optional embeddings | 确定性优先，语义检索可降级 |
| Test | Vitest + schema fixtures + browser a11y | 匹配上游并覆盖数据/界面门禁 |

## Architecture Decision Records
| ADR | Status | Decision |
|---|---|---|
| [ADR-001](ADR-001-immutable-snapshot.md) | Accepted | 不可变快照、原子指针与 LKG |
| [ADR-002](ADR-002-build-time-ingestion.md) | Accepted | 构建期摄取与字段级证据 |
| [ADR-003](ADR-003-deterministic-diagnosis.md) | Accepted | 本地确定性诊断与 DecisionTrace |
| [ADR-004](ADR-004-shared-scenario-graph.md) | Accepted | 共享 ScenarioGraph，隔离权威命名空间 |

## Data Model
```mermaid
erDiagram
  SNAPSHOT ||--o{ COMMAND : contains
  COMMAND ||--o{ CLI_VARIANT : exposes
  COMMAND ||--o{ EVIDENCE_REF : supported_by
  SNAPSHOT ||--o{ SCENARIO_GRAPH : contains
  SCENARIO_GRAPH }o--o{ COMMAND : references
  DECISION_TRACE }o--|| SNAPSHOT : evaluated_on
  COMMUNITY_PACKAGE ||--o{ SCENARIO_GRAPH : provides
  LOCALE_MESSAGE }o--|| EVIDENCE_REF : tracks_source
```

## State Machines
```text
Snapshot: DISCOVERED -> BUILT -> VALIDATED -> PROMOTED -> ACTIVE
                         |           |             |
                         v           v             v
                      REJECTED    REJECTED      SUPERSEDED

Diagnosis: INPUT -> FILTER -> RANK -> RECOMMEND
                    |         |          |
                    v         v          v
                 NO_MATCH  COMPARE    SCENARIO/DETAIL
```
| Transition | Guard | Failure action |
|---|---|---|
| BUILT -> VALIDATED | schema, digest, evidence, graph and locale gates pass | REJECTED with report |
| VALIDATED -> PROMOTED | pointer update is atomic | retain LKG |
| FILTER -> RANK | at least one eligible CLI Variant | NO_MATCH with reasons |
| RANK -> RECOMMEND | calibrated margin and no blocking conflict | COMPARE |

## Configuration Model
| Field | Type | Default | Constraint |
|---|---|---|---|
| source_revision | git sha | required | immutable per build |
| schema_version | semver | required | reject unsupported major |
| source_priority | ordered list | chains, skill, workflow, guide | versioned |
| graph.max_nodes | integer | 12 | >=1 |
| graph.max_depth | integer | 6 | >=1 |
| graph.max_fanout | integer | 3 | >=1 |
| diagnosis.max_followups | integer | 2 | 0..2 |
| diagnosis.policy_id | string | required | included in DecisionTrace |
| import.max_bytes | integer | policy-defined | positive |
| import.allowed_schemes | list | [https] | no file/javascript |
| locale.default | enum | zh-CN | supported locale |

## Error Handling
| Component | Class | Recovery |
|---|---|---|
| Adapter | permanent/transient | isolate source; retry transient; block essential missing |
| Builder | permanent | fail build; retain previous snapshot |
| Promotion | transient/permanent | atomic rollback to LKG |
| Client load | degraded | verify cache; use LKG; show diagnostics |
| Diagnosis | degraded | NO_MATCH or COMPARE; never invent eligibility |
| Package validator | permanent | atomic reject with stable code; delete quarantine |
| Search embedding | degraded | fall back to BM25 |

## Security Architecture
- 内置静态读取不需要账号；公共控制面不在 MVP。
- Community Package MUST 在 quarantine 中执行大小、路径、URL、资源、许可和图验证。
- UI MUST 把社区文本当作不可信内容编码，禁止脚本与外部资源执行。
- DecisionTrace 与分析事件 MUST NOT 持久化私密自由文本。
- manifest 与 shard digest MUST 在激活前验证。

## Observability
| Metric/Event | Purpose |
|---|---|
| snapshot_build_duration_ms | 构建性能 |
| publication_gate_failures_total | 发布阻塞原因 |
| snapshot_activation_failures_total | 原子激活可靠性 |
| lkg_fallback_total | 降级频率 |
| diagnosis_no_match_rate | 资格规则健康 |
| diagnosis_compare_rate | 置信校准 |
| search_latency_ms_p95 | 用户查询性能 |
| stale_locale_messages_total | 翻译漂移 |
| package_rejections_total{code} | 导入安全 |

结构化事件：`snapshot_build_started/completed`、`publication_gate_failed`、`snapshot_promoted/rejected`、`diagnosis_completed`、`package_validation_failed`。健康检查验证 active pointer、manifest、分片摘要、索引和 locale bundle 一致。

## Codebase Integration
| Capability | Evidence module | Use |
|---|---|---|
| CLI registry | `maestro-flow/src/cli.ts` | authoritative runtime command aliases |
| Skill contracts | `maestro-flow/.codex/skills/*/SKILL.md` | canonical metadata evidence |
| Workflows | `maestro-flow/workflows/*.md` | detailed semantics |
| Cross-platform mirrors | `src/core/skill-converter.ts` | normalization reference |
| Search/credibility | `src/tools/wiki-search.ts`, `src/graph/kg/query/*` | reference patterns only |

## Risks
| Risk | Mitigation |
|---|---|
| pointer/cache race mixes shards | every request keys by immutable snapshot hash; activate only complete manifest |
| source adapters misalign evidence | preserve observations; schema fixtures; field-level diagnostics |
| strict filter yields no candidate | explicit NO_MATCH and comparison paths |
| community graph injects unsafe content | quarantine, encoding, no executable resources |

