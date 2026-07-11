---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
phase: 3
document_type: requirements-index
status: complete
generated_at: 2026-07-11T18:40:00+08:00
version: 1
dependencies: [../product-brief.md, ../glossary.json]
---
# Requirements: Maestro Command Choice Wiki

## Requirement Summary
| Priority | Count | Coverage |
|---|---:|---|
| Must | 8 | 可信快照、目录、诊断、解释、证据、更新与基础本地化 |
| Should | 3 | 场景图、知识闭环、诊断基准治理 |
| Could | 1 | 社区场景包本地安全导入 |
| Won't | 1 | 公共账号、发布、审核与排名控制面 |

## Functional Requirements
| ID | Title | Priority | Traces To |
|---|---|---|---|
| [REQ-001](REQ-001-trusted-snapshot.md) | 可信快照构建与激活 | Must | G-001, F-001 |
| [REQ-002](REQ-002-command-catalog.md) | Command 与 CLI Variant 目录 | Must | G-003, G-004, F-002 |
| [REQ-003](REQ-003-initial-diagnosis.md) | 首命令诊断 | Must | G-002, G-003, F-003 |
| [REQ-004](REQ-004-decision-trace.md) | DecisionTrace 与比较解释 | Must | G-002, G-004, F-003 |
| [REQ-005](REQ-005-provenance-gate.md) | 字段证据与 Publication Gate | Must | G-001, G-004, F-005 |
| [REQ-006](REQ-006-localization-freshness.md) | 中文优先与翻译新鲜度 | Must | G-006, F-006 |
| [REQ-007](REQ-007-snapshot-recovery.md) | 快照更新与 LKG 恢复 | Must | G-001, F-001, F-005 |
| [REQ-008](REQ-008-two-speed-navigation.md) | 诊断与专家检索双入口 | Must | G-003, F-002, F-003 |
| [REQ-009](REQ-009-scenario-graph.md) | 有界 ScenarioGraph 与线性视图 | Should | G-005, F-004 |
| [REQ-010](REQ-010-knowledge-closure.md) | Conditional Knowledge Closure | Should | G-002, F-008 |
| [REQ-011](REQ-011-benchmark-governance.md) | 诊断基准治理 | Should | G-002, F-003 |
| [REQ-012](REQ-012-community-import.md) | 社区场景包本地导入 | Could | G-007, F-007 |
| [REQ-013](REQ-013-public-control-plane.md) | 公共社区控制面 | Won't | F-007 |

## Non-Functional Requirements
| ID | Category | Target |
|---|---|---|
| [NFR-P-001](NFR-P-001-performance.md) | Performance | 搜索 p95 <=200ms，诊断 p95 <=500ms |
| [NFR-S-001](NFR-S-001-security.md) | Security | 不可信包资源、路径、URL、许可全量校验 |
| [NFR-R-001](NFR-R-001-reliability.md) | Reliability | 原子激活且永不混合 snapshot hash |
| [NFR-U-001](NFR-U-001-accessibility.md) | Accessibility | WCAG 2.2 AA 与全键盘完成 |
| [NFR-M-001](NFR-M-001-maintainability.md) | Maintainability | schema/策略版本化且确定性重建 |
| [NFR-O-001](NFR-O-001-observability.md) | Observability | 构建、激活、诊断、导入结构化事件 |

## Data Requirements
| Entity | Key Attributes |
|---|---|
| SnapshotManifest | snapshot_hash, source_revision, schema_version, parser_version, policy_ids, shards |
| Command | command_id, canonical_name, intent_tags, lifecycle, evidence |
| CLI Variant | variant_id, command_id, cli, invocation, arguments, eligibility |
| DecisionTrace | trace_id, snapshot_hash, profile, candidates, exclusions, confidence |
| ScenarioGraph | scenario_id, nodes, edges, entry, terminals, bounds |
| EvidenceRef | source_path, revision, hash, position, authority_tier, evidence_status |
| LocaleMessage | key, locale, source_hash, protected_tokens, freshness |
| CommunityPackage | package_id, version, compatibility, lineage, license, validation |

## Data Flow
```mermaid
flowchart LR
  S[固定源码] --> P[发现/解析/规范化]
  P --> V[调和与验证]
  V --> M[不可变快照]
  M --> C[目录与搜索]
  M --> D[诊断与 DecisionTrace]
  M --> G[ScenarioGraph/线性视图]
```

## Priority Rationale
MVP 采用 Must + 关键 Should。可信读取闭环是所有用户功能的前置；场景解释和知识闭环进入关键 Should；社区能力只保留安全本地导入，公共控制面明确延后。

## Traceability Matrix
| Goal | Requirements |
|---|---|
| G-001 | REQ-001, REQ-005, REQ-007, NFR-R-001, NFR-M-001 |
| G-002 | REQ-003, REQ-004, REQ-010, REQ-011 |
| G-003 | REQ-002, REQ-003, REQ-008, NFR-P-001 |
| G-004 | REQ-002, REQ-004, REQ-005, NFR-O-001 |
| G-005 | REQ-009, NFR-U-001 |
| G-006 | REQ-006 |
| G-007 | REQ-012, NFR-S-001 |

## Open Questions
- [ ] 诊断置信带阈值等待标注语料校准。
- [ ] 公共社区控制面的所有者与 SLA 延后决定。
