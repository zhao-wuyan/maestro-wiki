# Maestro Command Choice Wiki Roadmap

## Roadmap Decisions

| # | Decision | Choice | Source (user / code / default) |
|---|---|---|---|
| 1 | Requirement scope | Phased: MVP includes EPIC-001 through EPIC-004; community package import is a later milestone; public control plane remains out of scope | user |
| 2 | Decomposition strategy | Direct: use the 94% ready blueprint and its established Epic dependency chain; calibrate confidence thresholds and scenario budgets within their owning phases | user |
| 3 | Milestone boundaries | Two milestones: M1 delivers the complete MVP across EPIC-001 through EPIC-004; M2 delivers the EPIC-005 community extension | user |
| 4 | Phase dependencies and order | Strict sequence: EPIC-001 -> EPIC-002 -> EPIC-003 -> EPIC-004 -> EPIC-005; each phase must meet its success criteria before the next phase formally starts | user |

## Roadmap Gates

- **Strategy**: Direct; phases are roadmap outcomes, with no intra-phase task breakdown.
- **Source revision reconciliation**: Before Phase 1 can pass, reconcile the revision in `.workflow/project.md` (`125c61e8fbc4415a4d96342b0903d55a3ce8428b`) with the blueprint revision (`d6bf1bab2b86343a670885e1ec4521645081f37c`), select the authoritative pinned revision, and update traceability evidence so every snapshot and roadmap claim names that same revision.
- **Scope boundary**: REQ-013 (public accounts, publishing, moderation, and ranking control plane) remains explicitly out of scope. It is boundary evidence only and is not a delivery phase or release dependency.
- **Phase gate rule**: A phase starts only after its dependency phase meets every listed success criterion.

## Milestone 1: Complete MVP

**Goal**: Deliver the complete trusted, Chinese-first, read-only command-choice experience across EPIC-001 through EPIC-004.

### Phase 1: Trusted Snapshot and Atomic Publication (EPIC-001)

- **Goal**: Establish reproducible, evidence-backed immutable snapshots with publication gates, atomic activation, and Last Known Good recovery.
- **Depends On**: None; roadmap entry gate is source revision reconciliation.
- **Blueprint Requirements / NFRs**: REQ-001, REQ-005, REQ-007; NFR-R-001, NFR-M-001, NFR-O-001.
- **Project Active Requirement (primary)**: Keep documentation traceable to the pinned `maestro-flow` source revision.
- **Key Risks / Gates**: The confirmed project/blueprint revision mismatch must be resolved; evidence status, authority tier, and release severity remain separate; clients must never mix snapshot hashes.
- **Success Criteria**:
  - The authoritative source revision is identical in project context, snapshot manifest, evidence references, and release records.
  - Identical revision, schema, parser, and policy inputs produce the same semantic hash and complete manifest digests.
  - Missing evidence or blocking conflicts reject publication with a report; unmarked fields are not silently published.
  - Atomic activation points only to a complete snapshot, and an activation failure demonstrably retains the prior LKG without mixed shards.

### Phase 2: CLI Variant Catalog and Chinese Search (EPIC-002)

- **Goal**: Organize commands, workflows, and eligible CLI variants into a maintainable Chinese-first catalog with expert search and recoverable navigation state.
- **Depends On**: Phase 1 complete.
- **Blueprint Requirements / NFRs**: REQ-002, REQ-006, REQ-008; NFR-P-001, NFR-U-001.
- **Project Active Requirement (primary)**: Organize Maestro Flow concepts and workflows into a maintainable wiki.
- **Key Risks / Gates**: Source and mirror drift must remain visible through field evidence; Command and CLI Variant identity cannot be conflated; stale translations cannot appear current.
- **Success Criteria**:
  - Command details expose each variant's invocation, arguments, eligibility, and evidence, while ambiguous same-name commands remain split or flagged as conflicts.
  - Chinese and English queries resolve to the same Command; unavailable variants are explicitly non-actionable.
  - Source-hash changes mark affected localized messages stale while protected technical tokens remain unchanged.
  - Search p95 is at most 200 ms, core catalog flows meet WCAG 2.2 AA, and Back restores query, filters, and scroll position.

### Phase 3: Deterministic Diagnosis and DecisionTrace (EPIC-003)

- **Goal**: Provide local, deterministic, read-only diagnosis with eligible recommendations, comparison fallbacks, and replayable DecisionTrace explanations.
- **Depends On**: Phase 2 complete.
- **Blueprint Requirements / NFRs**: REQ-003, REQ-004; NFR-P-001, NFR-O-001.
- **Project Active Requirement (primary)**: None; this phase consumes the trusted catalog and prepares the workflow-artifact experience owned by Phase 4.
- **Key Risks / Gates**: Confidence thresholds require independently governed labeled calibration; strict filtering must retain explicit `NO_MATCH` and `COMPARE` paths; no recommendation path may execute commands.
- **Success Criteria**:
  - Eligibility filtering occurs before ranking and returns one preferred candidate plus no more than two alternatives, or an explicit `NO_MATCH`/`COMPARE` result.
  - Diagnosis asks no more than two follow-up questions and meets p95 latency of at most 500 ms.
  - The same input, snapshot, and policy versions replay to an identical DecisionTrace containing profile, exclusions, signals, policy ID, and snapshot hash.
  - Catalog, comparison, scenario, and evidence views reuse the same trace without losing selections or unknown values, and diagnosis emits structured completion events.

### Phase 4: Governed Scenarios and Knowledge Closure (EPIC-004)

- **Goal**: Complete the MVP with auditable diagnosis benchmarks, bounded ScenarioGraph guidance, an equivalent accessible linear view, and deterministic conditional closure.
- **Depends On**: Phase 3 complete.
- **Blueprint Requirements / NFRs**: REQ-009, REQ-010, REQ-011; NFR-U-001.
- **Project Active Requirement (primary)**: Support progressive specification, planning, and implementation through Maestro workflow artifacts.
- **Key Risks / Gates**: Validate the 12-node/6-depth/3-fanout budgets against representative workflows; graphical and linear presentations must remain equivalent; benchmark ownership and protected holdouts must be auditable.
- **Success Criteria**:
  - Benchmarks use double annotation, adjudication, protected holdouts, and policy IDs; each policy change produces an auditable regression result.
  - Build gates reject graphs exceeding 12 nodes, depth 6, or fanout 3.
  - Graph and linear views expose equivalent information, support full keyboard completion, and meet WCAG 2.2 AA.
  - Closure deterministically selects one of the allowed command outcomes or no recommendation, remains skippable, and never forces a trailing chain.
  - The combined M1 gates for reliability, maintainability, performance, accessibility, and observability pass before milestone completion.

## Milestone 2: Community Extension

**Goal**: Add safe local community package import after the complete MVP is stable, without introducing a public control plane or weakening built-in authority boundaries.

### Phase 5: Quarantined Community Package Import (EPIC-005)

- **Goal**: Import and round-trip compatible community ScenarioGraph packages through quarantine while preserving namespace, authority, lineage, and static-read isolation.
- **Depends On**: Phase 4 complete and Milestone 1 accepted.
- **Blueprint Requirements / NFRs**: REQ-012 and NFR-S-001. REQ-013 is a non-delivery boundary and remains out of scope.
- **Project Active Requirement (primary)**: None; this is an extension of the Phase 4 artifact model.
- **Key Risks / Gates**: Community governance ownership, license defaults, and support SLA must be assigned before release; untrusted paths, URLs, resources, licenses, compatibility, and graph bounds require complete validation.
- **Success Criteria**:
  - Every package is quarantined and validated for size, path traversal, URL scheme, resources, license, compatibility, and graph bounds before activation.
  - Any failed import is atomically removed, returns a stable error code, and cannot execute commands or external resources.
  - Valid import/export round trips preserve namespace, authority, lineage, and compatibility metadata without promotion to built-in authority.
  - The shipped product has no dependency on accounts, online publishing, moderation, ranking, or any other REQ-013 control-plane capability.

## Dependency Summary

`Phase 1 / EPIC-001 -> Phase 2 / EPIC-002 -> Phase 3 / EPIC-003 -> Phase 4 / EPIC-004 -> Phase 5 / EPIC-005`

The dependency graph is a single acyclic critical path. Phase 4 completion closes Milestone 1; Phase 5 is the only Milestone 2 delivery phase. REQ-013 has no delivery node.

## Progress

| Milestone | Phase | Epic | Status | Progress |
|---|---|---|---|---:|
| M1 Complete MVP | Phase 1: Trusted Snapshot and Atomic Publication | EPIC-001 | Pending | 0% |
| M1 Complete MVP | Phase 2: CLI Variant Catalog and Chinese Search | EPIC-002 | Pending | 0% |
| M1 Complete MVP | Phase 3: Deterministic Diagnosis and DecisionTrace | EPIC-003 | Pending | 0% |
| M1 Complete MVP | Phase 4: Governed Scenarios and Knowledge Closure | EPIC-004 | Pending | 0% |
| M2 Community Extension | Phase 5: Quarantined Community Package Import | EPIC-005 | Pending | 0% |
| **Roadmap Total** | **5 phases** | **EPIC-001..005** | **Pending** | **0%** |
