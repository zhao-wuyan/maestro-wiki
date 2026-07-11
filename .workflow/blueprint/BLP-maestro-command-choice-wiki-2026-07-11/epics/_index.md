---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
phase: 5
document_type: epics-index
status: complete
generated_at: 2026-07-11T19:30:00+08:00
version: 1
dependencies: [../requirements/_index.md, ../architecture/_index.md]
---
# Epics & Stories: Maestro Command Choice Wiki

## Epic Overview
| Epic | Title | Priority | MVP | Stories | Size |
|---|---|---|---|---:|---|
| [EPIC-001](EPIC-001-trusted-snapshot.md) | 可信快照构建与原子发布 | Must | Yes | 4 | XL |
| [EPIC-002](EPIC-002-catalog-localization.md) | CLI Variant 目录与中文检索 | Must | Yes | 4 | L |
| [EPIC-003](EPIC-003-diagnosis-trace.md) | 确定性诊断与 DecisionTrace | Must | Yes | 4 | XL |
| [EPIC-004](EPIC-004-scenario-governance.md) | 基准、有界场景图与知识闭环 | Should | Yes | 3 | XL |
| [EPIC-005](EPIC-005-community-boundary.md) | 社区包导入与控制面边界 | Could | No | 3 | L |

## Dependency Map
```mermaid
graph LR
  E1[EPIC-001] --> E2[EPIC-002]
  E2 --> E3[EPIC-003]
  E3 --> E4[EPIC-004]
  E4 --> E5[EPIC-005]
```

## Recommended Execution Order
1. EPIC-001：建立可信数据底座。
2. EPIC-002：在稳定实体上提供目录与双语检索。
3. EPIC-003：消费目录并产生可解释诊断。
4. EPIC-004：扩展到场景解释、基准治理与终态闭环。
5. EPIC-005：在核心稳定后增加非 MVP 社区边界。

## MVP Scope
MVP 包含 EPIC-001 至 EPIC-004。EPIC-005 不进入 MVP，仅保留安全与依赖边界。

### MVP Definition of Done
- [ ] 相同输入构建语义哈希一致，失败原子保留 LKG。
- [ ] Command 与 CLI Variant 分离，中英文搜索和 stale locale 正确。
- [ ] 诊断只读、确定性、输出 1+2 候选和 DecisionTrace。
- [ ] ScenarioGraph 通过 12/6/3 门禁并有线性等价视图。
- [ ] WCAG 2.2 AA、性能、安全和可观测 NFR 通过。

## Traceability
| Requirements | Epic | ADRs |
|---|---|---|
| REQ-001,005,007 | EPIC-001 | ADR-001, ADR-002 |
| REQ-002,006,008 | EPIC-002 | ADR-002 |
| REQ-003,004 | EPIC-003 | ADR-003 |
| REQ-009,010,011 | EPIC-004 | ADR-003, ADR-004 |
| REQ-012,013 | EPIC-005 | ADR-004 |

## Risks
| Risk | Epics | Mitigation |
|---|---|---|
| 来源与镜像漂移 | 001,002 | 固定修订、字段证据、重建验证 |
| 规则过严无候选 | 003 | NO_MATCH 与 COMPARE 降级 |
| 图形不可访问 | 004 | 单一数据、线性等价视图 |
| 不可信社区内容 | 005 | quarantine、稳定错误码、无执行 |

