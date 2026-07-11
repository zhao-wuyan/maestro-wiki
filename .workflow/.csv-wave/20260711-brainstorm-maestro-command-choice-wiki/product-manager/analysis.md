# Product Manager Analysis: Maestro Command-Choice Wiki

## 1 Role Mandate

Define the product shape, value sequence, and release gates for an independent Chinese-first decision-support tool. This analysis treats `../guidance-specification.md` as the normative source, especially sections 7-11 and decisions D5-D13; it does not restate those decisions as new requirements. Product scope MUST optimize the core success moment in D9: an evidence-backed first command plus a bounded continuation path. It MUST serve novice diagnosis and frequent-user lookup as two speeds (D8), MUST NOT inherit `maestro-flow/docs-site` architecture (D5), SHOULD remain quieter than the work, and MAY add community breadth only after trust controls are operational.

Repository evidence supports this order: `design-research.md` counts 78 Codex skills, 45 Claude skills, only 8 overlapping names, 65 Claude command files, 13 named chain graphs, 38 single-command graphs, 50 intent patterns, 122 workflow Markdown files, and 79 guide Markdown files at revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b`. That asymmetry makes provenance a product capability, not back-office plumbing.

## 2 Decision Digest

### Decisions

| Feature | Product decision | Priority / gate | Guidance reference |
|---|---|---|---|
| F-001 | Ship a reproducible snapshot before any recommendation UI claims authority. | P0; release blocker | Sections 7.1-7.3, 10 |
| F-002 | Make catalog/search the fast path and expose common semantics separately from CLI variants. | P0; depends on F-001 | Sections 9.2, 10; D8 |
| F-003 | Make diagnosis the novice default, returning one primary and at most two alternatives. | P0 product moment; depends on F-001/F-002/F-005 | Sections 9.1, 10; D9 |
| F-004 | Use curated finite graphs as explanation, never an empty or unrestricted canvas. | P1; depends on F-001/F-002 | Sections 9.2, 10; D11-D12 |
| F-005 | Put evidence state on every recommendation and use conflicts/missing facts as publication gates. | P0 trust gate; paired with F-001 | Sections 7.2-7.3, 10 |
| F-006 | Treat `zh-CN` as authored product content with hash-based freshness, not a cosmetic translation layer. | P0 infrastructure / P1 coverage | Sections 8.1, 10 |
| F-007 | Defer public sharing until import isolation, compatibility, lineage, and moderation states are proven. | P2 | Sections 8.2, 10 |
| F-008 | Offer knowledge closure only when terminal signals justify one of three distinct commands. | P1 | Sections 9.3, 10 |

### Interfaces

> **Cross-Role Resolution (S-001)**: F-001 publishes one immutable snapshot; F-002, F-003, and F-004 consume only that hash; F-005 explains its evidence health; failed promotion retains the last verified snapshot. Task-success measurement MUST record the exact snapshot and policy IDs used.

| Producer | Consumer | Stable contract | Product consequence |
|---|---|---|---|
| F-001 snapshot | F-002/F-003/F-004/F-005/F-006 | Manifest, normalized entities, revision, parser version, hashes | All user-facing facts derive from one pinned build. |
| F-005 evidence state | F-002/F-003/F-004 | `verified/conflicted/stale/missing/community-unverified` | Confidence and disclosure stay consistent across surfaces. |
| F-002 command entity | F-003/F-004/F-008 | Stable command ID plus CLI variants | Recommendations and graphs deep-link to one canonical detail URL. |
| F-006 messages | All UI features | Stable message keys plus source hashes | Chinese copy can evolve without mutating command facts. |
| F-007 package | F-004/F-005 | Versioned graph, compatibility range, evidence refs, validation status | Community content cannot masquerade as built-in authority. |

### Cross-Cutting Positions

> **Cross-Role Resolution (C-001)**: Diagnosis is the default root workspace, while Diagnosis, Scenarios, Commands, and Plaza remain peer top-level destinations. The first viewport MUST expose compact command search and built-in scenario entry, and frequent-user lookup MUST retain separate cohort metrics and a direct bypass around diagnosis.

| Position | Product rule | Measure |
|---|---|---|
| Trust before breadth | Built-in content MUST be reproducible and evidence-addressable. | 100% built-in fields pass publication gate. |
| Two speeds | Diagnosis and direct catalog access SHOULD be peers, not a funnel. | Task success tracked separately by novice/frequent cohort. |
| Bounded complexity | Graphs MUST have scenario-specific node/branch budgets and a linear fallback. | No fixture exceeds validated limits; mobile completion parity. |
| Accessible confidence | State MUST NOT rely on color; keyboard and reduced motion are baseline per D12. | WCAG 2.2 AA acceptance suite passes. |
| Honest uncertainty | Low-confidence or conflicting candidates SHOULD NOT be auto-converged. | 100% ambiguous fixtures enter compare state. |

### Findings Summary

| Finding | Evidence | Product implication |
|---|---|---|
| CLI parity is low. | 78 Codex skills, 45 Claude skills, 8 overlaps in `design-research.md`. | Variant availability is a first-class field and filter. |
| Existing inventory can be stale. | `maestro-flow/spec/inventory.json` reports 2026-03-15 versus pinned source 2026-06-26. | Freshness gates precede publishing. |
| Existing site coverage is asymmetric. | `maestro-flow/docs-site/prebuild.js` omits the full Codex skill surface. | New registry scans sources directly; no copied catalog. |
| External graph products separate data and templates. | ComfyUI workflow/template evidence linked in `design-research.md`. | Scenario graph and package schemas remain portable and versioned. |
| Marketplace scale rewards structured discovery. | n8n advertises 10,000+ workflows; Node-RED separates nodes, flows, collections. | Community ranking prioritizes compatibility and task fit over popularity. |

## 3 Product Strategy

### Personas

| Persona | Job | Primary path | Failure to avoid |
|---|---|---|---|
| First-time chooser | Select a safe first Maestro command for current state. | F-003 diagnosis -> F-004 bounded path | Unexplained recommendation or premature orchestration. |
| Frequent operator | Find, compare, and invoke a known command quickly. | F-002 search/detail/compare | Forced questionnaire or documentation-tree browsing. |
| Scenario maintainer | Keep built-in guidance current and reviewable. | F-001/F-005/F-006 | Silent drift, duplicated metadata, stale Chinese text. |
| Community author/reviewer | Share a reusable path with explicit compatibility. | F-007 package lifecycle | Private data leakage or unverified authority. |

### Success Metrics

| Outcome | Initial target |
|---|---|
| Evidence coverage | 100% of published built-in selected fields have source refs; zero unresolved `missing` fields. |
| Reproducibility | Same revision/parser build hash matches in 100% of CI reruns. |
| Diagnosis quality | >=90% expected top-choice agreement on curated fixtures; 100% low-confidence fixtures compare rather than assert. |
| Time to useful answer | Median <=60 seconds novice diagnosis; <=15 seconds frequent-user lookup in moderated usability tests. |
| Accessibility | WCAG 2.2 AA automated/manual gates; full core flow keyboard completion. |
| Localization freshness | 100% changed source hashes mark affected translations stale in the next build. |
| Community safety | 100% malicious/incompatible fixtures rejected; zero absolute paths or secrets in default exports. |

### Roadmap Shape

| Phase | Features | Exit criterion |
|---|---|---|
| 0 Trust substrate | F-001, F-005, F-006 schema/freshness core | Deterministic fixture build and publication gate pass. |
| 1 Core product | F-002, F-003 | Both personas complete primary jobs against pinned snapshot. |
| 2 Explain and close | F-004, F-008, F-006 coverage | Bounded graph/linear parity and terminal-rule fixtures pass. |
| 3 Ecosystem | F-007 | Isolated import, round-trip, privacy, compatibility, moderation gates pass. |

### Prioritization Rationale

F-001 and F-005 are not invisible technical preliminaries: they create the reason to trust F-003. F-002 ships in the same core release because frequent users SHOULD NOT be forced through diagnosis. F-004 follows once command identity is stable; otherwise graph nodes become duplicated metadata. F-006 starts in Phase 0 because message keys and source hashes are architectural, while content coverage can grow through Phase 2. F-008 is valuable but terminal, so it follows the primary selection moment. F-007 has the largest moderation and supply-chain surface and MUST wait until built-in provenance works end to end.

## 4 File Index

| File | Headings |
|---|---|
| [analysis.md](analysis.md) | 1 Role Mandate; 2 Decision Digest; 3 Product Strategy; 4 File Index; 5 Outstanding TODOs |
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | Product Outcome; MVP Boundary; Decisions and Metrics; Dependencies and Risks |

## 5 Outstanding TODOs

- Define and user-test the smallest five-dimension diagnosis questionnaire; owner: Product/UX.
- Set numeric node, branch, and loop budgets for desktop/mobile fixtures; owner: UX/System Architecture.
- Establish benchmark labels and reviewer process for diagnosis expected outcomes; owner: SME/Product.
- Decide moderation ownership, licensing defaults, and abuse response before F-007 beta; owner: Product/Legal/Maintainers.
- Baseline current parser coverage against the repository counts in `design-research.md`; owner: Data Architecture.
