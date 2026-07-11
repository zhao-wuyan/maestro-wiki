# F-005 Product Contract: Provenance, Conflict & Freshness

## Decision

Trust metadata is part of the user-facing product contract and the publication gate. Every normalized field MUST retain the selected observation, all competing observations, the resolution rule, and a status. No built-in fact MAY appear without traceable evidence.

## User Outcome

A user can understand where a command fact or recommendation came from, whether sources agree, how current the value is, and why one observation was selected. A maintainer can block unsafe releases and detect silent deletion or coverage regression.

## MVP Scope

The MVP MUST:

1. Store field-level `selected_value`, `selected_source`, `all_observations[]`, `resolution_rule`, and `status`.
2. Support at least `verified`, `conflicted`, `stale`, `missing`, and `community-unverified` states.
3. Retain source path, source revision, locator/snippet reference, content hash, parser version, and extraction time for every observation.
4. Apply field-specific precedence: chains for topology; per-CLI definitions for behavior and invocation; workflows for operational detail; guides for explanation; inventory/docs-site for secondary coverage evidence.
5. Produce explicit tombstones for removed commands, variants, scenarios, and locale records.
6. Block publication for missing evidence and unresolved built-in conflicts. Stale explanatory content MAY publish only with visible degradation and no effect on an unsafe recommendation.
7. Expose a consistent status summary and provenance drawer from catalog, diagnosis, graph, localization, and community preview.
8. Emit release diagnostics and a machine-readable snapshot comparison summary for additions, changes, deletions, conflicts, stale records, and coverage movement.

The MVP MUST NOT silently overwrite an observation, infer freshness from file existence alone, hide a tombstone, or let a community source acquire built-in authority. A full interactive historical diff browser MAY follow the MVP; the release pipeline still SHOULD emit a machine-readable diff summary.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F005-A Evidence envelope | Observation and selected-field schema | Every normalized field can resolve to at least one path/revision/hash. |
| F005-B Reconciliation | Field precedence, conflict detection, retained overrides | Same-name and cross-source conflict fixtures expose both values and the rule. |
| F005-C Freshness | Revision/hash freshness, stale translation hooks, secondary-source age | Hash or revision drift changes status without erasing prior evidence. |
| F005-D Tombstones/diff | Explicit deletion records and snapshot summary | A removed entity appears as a tombstone rather than disappearing. |
| F005-E Gates/UI contract | Release blocking and cross-surface provenance access | A missing or conflicted built-in fact blocks publish and identifies remediation. |

## Acceptance Criteria

- Every built-in command fact, scenario node, diagnosis reason, and locale message MUST have at least one Evidence Reference.
- `missing` and unresolved `conflicted` built-in fields MUST stop publication.
- A stale guide explanation MAY remain visible only when labelled stale, linked to the latest source, and excluded from decisive recommendation logic.
- A content hash change MUST create a changed observation even when the path is unchanged.
- A parser version change MUST be visible and MUST trigger re-evaluation of normalized output.
- Removal MUST generate a tombstone with previous ID, last known source, prior revision, removal revision, and reason/status.
- The same status vocabulary MUST appear on all consuming surfaces.
- Snapshot comparison MUST detect unexplained deletion, coverage decrease, translation drift, variant loss, and built-in scenario compatibility regression.

## Evidence

- `maestro-flow/chains/*.json` is the strongest source for known topology.
- `maestro-flow/.codex/skills/*/SKILL.md`, `.claude/commands/*.md`, and `.claude/skills/*/SKILL.md` are the strongest platform-specific behavior sources.
- `maestro-flow/workflows/harvest.md` and `maestro-flow/guide/harvest-guide.md` illustrate operational-detail versus explanatory-source roles.
- `maestro-flow/.codex/skills/team-coordinate/SKILL.md` and `maestro-flow/.claude/skills/team-coordinate/SKILL.md` demonstrate same-name semantic conflict risk.
- `maestro-flow/spec/inventory.json` is demonstrably older than the pinned revision and therefore supports a stale secondary-source fixture.

## Dependencies And Risks

F-005 depends on F-001 observations and is a dependency for every user-facing feature. The main product risk is excessive trust UI overwhelming novices. Summary status SHOULD remain compact, with complete observations available on demand, but release gates MUST remain strict regardless of display density.

## Done

F-005 is Done when real and synthetic conflict, stale, missing, parser-change, and deletion fixtures produce deterministic statuses, block or degrade publication according to policy, and remain inspectable from every related product surface.
