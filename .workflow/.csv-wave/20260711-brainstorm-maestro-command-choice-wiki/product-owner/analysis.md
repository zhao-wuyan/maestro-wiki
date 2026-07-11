# Product Owner Analysis: Maestro Command Choice Wiki

Evidence baseline: `maestro-flow` revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b`. All repository facts in this package refer to that pinned revision unless explicitly stated otherwise.

## 1 Role Mandate

The Product Owner converts the guidance into a releaseable product contract: ordered slices, observable acceptance criteria, dependency gates, and explicit exclusions. The product promise is not comprehensive Maestro documentation. It is trustworthy completion of the first-command choice, followed by a bounded explanation of likely next steps.

The north-star outcome MUST be an evidence-backed choice completion: a user receives one primary command, no more than two alternatives, understands why candidates were included or excluded, and can open a finite continuation scenario without losing the original diagnosis context.

### MVP Boundary

| In the MVP | Outside the MVP |
|---|---|
| An independent Chinese-first web application and build-time data pipeline that consume a pinned `maestro-flow` revision through source adapters. | Reusing, forking, or extending `maestro-flow/docs-site` as the application, build chain, information architecture, or canonical data store. |
| Immutable normalized snapshots; command catalog; five-dimensional diagnosis; bounded built-in graphs; field-level provenance; `zh-CN` localization; validated local community packages; optional closure recommendations. | Executing Maestro commands, creating Maestro sessions, reproducing Ralph state, mutating a user's project, or acting as a CLI runtime. |
| Read-oriented graph and linear views, stable detail URLs, filters, comparison, evidence drill-down, import preview, export, validation, and fork lineage. | Blank-canvas authoring, arbitrary graph execution, hosted accounts, public publishing, likes, comments, payments, popularity ranking, or organization administration. |
| Static snapshot browsing that remains independently deployable. A small build CLI MAY produce and validate snapshots and packages. | Browser-time repository scraping, silent upstream auto-update, or a server dependency for core catalog, diagnosis, graph, and provenance use. |
| Community package exchange through files and a local isolated namespace. | A public marketplace or automatic promotion of community content to built-in authority. |

Every MVP surface MUST preserve the distinction between Command Entity and CLI Variant. Same-name implementations MUST NOT be merged solely by filename. Product copy SHOULD be Chinese-first while invocations, command names, paths, arguments, and schema keys remain technically exact. The product SHOULD NOT optimize for the largest visible catalog at the expense of freshness, traceability, or platform truth.

### Product Measures

| Measure | MVP definition |
|---|---|
| Evidence-backed choice completion | Percentage of completed diagnoses that expose a primary recommendation with valid CLI Variant, reason trace, prerequisites, exclusions, confidence, and at least one source reference. Target: 100% for released fixtures and built-in flows. |
| Recommendation correction rate | Percentage of users selecting an alternative after inspecting the comparison. This is a diagnostic quality signal, not a failure by itself. |
| Evidence availability | Percentage of published command facts, scenario nodes, and recommendation reasons that resolve to a pinned path and revision. Target: 100%. |
| Freshness debt | Count and percentage of stale translations, stale secondary observations, unresolved conflicts, and tombstones in the released manifest. |
| Community validation yield | Percentage of imported packages accepted, rejected, or marked outdated with a machine-readable reason. Every import MUST reach one explicit state. |

## 2 Decision Digest

### Decisions

> **Cross-Role Resolution (G-001)**: F-003 benchmark ownership MUST be assigned to named Product and SME reviewers. Every case MUST receive independent dual annotation, documented disagreement adjudication, versioned train/holdout partitions, and explicit approval for expected-recommendation changes.

| Feature | Product decision | MVP promise | Explicit exclusion | Release gate |
|---|---|---|---|---|
| F-001 Source Registry & Snapshot Builder | Treat the pinned normalized snapshot as the only runtime input. Discover source directories directly and retain adapter diagnostics. | A repeatable `discover -> parse -> normalize -> reconcile -> validate -> publish` build with immutable manifest, coverage, warnings, parser versions, source revision, and semantic digest. | No `docs-site` copied tree, stale inventory, live browser parsing, or automatic upstream scheduler as canonical input. | Same source revision, schema, parser versions, and normalized content MUST produce the same semantic digest. |
| F-002 Command Catalog & CLI Variants | Model common semantics in Command Entity and executable/platform facts in independent CLI Variants. | Search, filters, stable URLs, detail pages, and comparison across Codex skill, Claude command, and Claude skill surfaces. | No false cross-CLI parity, no hidden missing-platform state, and no hand-authored command list. | Every published command MUST have at least one evidenced variant; ambiguous same-name records MUST remain split or visibly conflicted. |
| F-003 Initial Command Diagnosis | Use a structured five-dimensional profile and an explainable rules/candidate layer. `_intent-map.json` is candidate evidence, not the user model. | One primary command, at most two alternatives, reasons, prerequisites, expected effects, exclusions, CLI availability, confidence, and next scenario entry. | No command execution, opaque model-only ranking, or forced certainty when signals disagree. | Auditable scenario fixtures MUST reproduce expected top picks, exclusions, and low-confidence comparison states. |
| F-004 Bounded Scenario Graph Explorer | Ship curated, read-only, single-goal graphs with one data source for graph and linear views. | Decision labels, loop bounds, terminal meanings, node details, CLI support, provenance status, and mobile linear fallback. | No infinite canvas, arbitrary authoring, runtime orchestration, or graph-only mobile experience. | All nodes and terminals MUST be reachable; graph size and visit limits MUST pass validation. |
| F-005 Provenance, Conflict & Freshness | Make evidence status a first-class product property and a release gate, not a hidden debugging field. | Field-level selected source, observations, resolution rule, revision, hash, parser version, freshness, conflict, stale state, and tombstone access. | No silent overwrite, silent deletion, anonymous built-in fact, or unlabelled stale content. | `missing` and unresolved `conflicted` built-in facts MUST block publication; allowed stale explanatory content MUST be visibly degraded. |
| F-006 Chinese-first Localization Pipeline | Separate translatable messages from structural facts and bind every translation to the source field hash. | `zh-CN` default, stable message keys, stale detection, labelled source fallback, multi-script search, and future locale compatibility. | No translation baked into command IDs, invocations, schema keys, or source records; no unmarked stale translation. | A source hash change MUST make the corresponding translation stale before it can be presented as current. |
| F-007 Community Scenario Packages | Define community MVP as validated file exchange and local discovery, not hosted social publishing. | Human-readable package export, import preview, isolated validation, versioning, license and author display, compatibility state, round-trip, and fork lineage. | No public hosting, social metrics, automatic trust promotion, remote asset execution, or popularity-only ranking. | Malicious, private, unlicensed, unknown-command, and incompatible fixtures MUST be rejected or quarantined with reasons. |
| F-008 Conditional Knowledge Closure | Treat knowledge capture as optional terminal policy based on output type and completion evidence. | Recommend `spec-add`, `manage-learn`, `manage-harvest`, or no action, with reason and prerequisites. | No universal harvest tail, no automatic execution, and no equation of chain completion with knowledge completion. | Four rule classes MUST pass fixtures and no ordinary terminal MAY receive a mandatory closure command. |

### Interfaces

> **Cross-Role Resolution (S-003)**: One shared CLI Variant eligibility contract MUST drive catalog actions, diagnosis filtering, graph-node availability, community-package compatibility, and closure recommendations, with identical exclusion reasons.

| Interface | Contract owned by Product Owner | Consumer acceptance |
|---|---|---|
| F-001 -> F-002/F-004/F-005/F-006 | Published snapshot MUST expose schema version, source revision, semantic digest, entity collections, evidence envelopes, locale records, warnings, and coverage. | Consumers MUST reject unsupported schema major versions and MUST NOT parse repository Markdown at runtime. |
| F-002 -> F-003 | Catalog MUST expose availability-filtered variants, intent and lifecycle tags, prerequisites, effects, complexity, and evidence status. | Diagnosis MUST remove unavailable variants before ranking and MUST record each exclusion. |
| F-003 -> F-004 | Diagnosis result MUST expose profile ID, primary command ID, alternative command IDs, reason trace, confidence state, and candidate scenario IDs. | Scenario view MUST focus the primary node and mark alternative entry points while retaining the diagnosis profile. |
| F-005 -> all user surfaces | Every visible factual field MUST resolve to evidence status; every recommendation reason MUST resolve to one or more source references. | Catalog, diagnosis, graph, localization, and community preview MUST expose the same status vocabulary. |
| F-006 -> catalog/diagnosis/graph/community | Locale lookup MUST use stable message keys and return translation status plus labelled fallback. | Search MUST index Chinese labels, Chinese aliases, English canonical names, and invocation syntax without changing identifiers. |
| F-007 -> validator/F-004 | Imported packages MUST stay in a community namespace and declare command IDs, revision range, CLI support, author, license, and lineage. | A validated package MAY use the graph viewer but MUST NOT acquire built-in styling or authority. |
| F-004 -> F-008 | A terminal event MUST expose completion status, artifact count and types, stability signal, reuse scope, and evidence sufficiency. | Closure policy MUST return one explainable recommendation, mutually exclusive alternatives when genuinely ambiguous, or no recommendation. |

### Cross-Cutting Positions

| Position | Normative product stance |
|---|---|
| Independent product | The wiki MUST own its application, schemas, pipeline, navigation, and release cadence. `maestro-flow/docs-site` MAY supply historical evidence only. |
| Trust before breadth | A command or scenario without adequate evidence MUST NOT be published merely to improve coverage. Coverage gaps SHOULD be explicit. |
| Read-first interaction | Diagnosis, search, comparison, graph reading, and evidence inspection are primary. Editing and execution are not MVP jobs. |
| Platform asymmetry | Codex and Claude surfaces MUST be shown as variants with independent invocation and availability. The UI SHOULD NOT imply parity from a shared name. |
| Static core | Core browsing and diagnosis MUST work from a validated static snapshot. Server features MAY be added later without changing the snapshot contract. |
| Deterministic explanation | Recommendation confidence MUST reflect traceable signal coverage, prerequisites, conflicts, and CLI availability; it MUST NOT masquerade as an unexplained probability. |
| Community trust boundary | Community content MUST remain isolated and labelled until explicit built-in promotion with new evidence and regression tests. |
| Accessibility and resilience | Keyboard access, non-color status encoding, readable long Chinese text, reduced motion, and mobile linear graphs are REQUIRED for release. |

### Findings Summary

| Finding | Evidence | Product implication |
|---|---|---|
| CLI surfaces are materially asymmetric: 78 Codex skill directories, 45 Claude skill directories, 65 Claude command files, and only limited cross-surface overlap at the pinned revision. | `maestro-flow/.codex/skills/`, `maestro-flow/.claude/skills/`, `maestro-flow/.claude/commands/`; revision `125c61e8...`. | CLI Variant is a release-critical model, not a presentation detail. |
| The strongest routing evidence is useful but incomplete: 50 intent patterns fall back to `singles/quick`. | `maestro-flow/chains/_intent-map.json` and `maestro-flow/chains/_router.json`. | Diagnosis MUST add project state, rigor, time, CLI, prerequisites, confidence, and exclusions; fallback MUST remain low-confidence. |
| Structured chain files carry decisions, terminals, and bounded loops. `quality-loop.json` uses `max_visits` and `full-lifecycle.json` terminates at `done`. | `maestro-flow/chains/quality-loop.json` and `maestro-flow/chains/full-lifecycle.json`. | Graphs can be data-driven and finite; closure recommendations MUST remain separate from chain topology. |
| Existing docs-site extraction omits the complete Codex surface and Quick Start embeds command/scenario metadata by hand. | `maestro-flow/docs-site/prebuild.js` and `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx`. | The independent wiki MUST discover repository sources directly and generate user-facing data from normalized IDs. |
| `spec/inventory.json` reports `generated_at: 2026-03-15`, older than the pinned 2026-06-26 revision. | `maestro-flow/spec/inventory.json` and submodule commit metadata. | Inventory is secondary coverage evidence only and MUST fail freshness checks before canonical use. |
| The three closure commands have different persistence semantics. | `maestro-flow/.codex/skills/spec-add/SKILL.md`, `manage-learn/SKILL.md`, and `manage-harvest/SKILL.md`. | Closure must be a typed, optional policy rather than a repeated universal tail. |
| Source-hash translation tracking is an established external pattern. | [ComfyUI Chinese template documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx). | Locale records SHOULD bind review state to the exact source field hash. |
| Community graph sharing exposes dependency, compatibility, asset, privacy, and trust concerns. | [ComfyUI workflow](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx), [Node-RED Library](https://flows.nodered.org/), and [n8n workflows](https://n8n.io/workflows/). | File packages and validation are MVP; public social hosting is a later product. |

## 3 Backlog Decomposition, Acceptance Criteria, Done Definition

### Backlog Decomposition

All rows below are part of the MVP release. Priority expresses build order, not permission to omit a feature.

| Backlog ID | Feature | Release slice | Priority | Dependencies | Demo outcome |
|---|---|---|---|---|---|
| B-001 | F-001 | Source registry, adapter contracts, deterministic snapshot build, manifest, diagnostics, coverage report | P0 | None | Rebuild the pinned revision twice and compare semantic digests. |
| B-005 | F-005 | Evidence envelope, reconciliation states, publish gates, tombstones, provenance drawer contract | P0 | B-001 | Trace a field to path and revision; demonstrate a conflicting fixture blocking release. |
| B-006 | F-006 | Stable message keys, `zh-CN` locale records, hash drift, fallback, multilingual search fields | P0 | B-001, B-005 | Change a source field and show the Chinese translation becoming stale. |
| B-002 | F-002 | Command Entity/Variant catalog, filters, stable URLs, details, comparison | P0 | B-001, B-005, B-006 | Compare a cross-CLI command and expose a missing or divergent variant. |
| B-003 | F-003 | Diagnosis profile, explainable candidate scoring, exclusions, confidence states, result contract | P0 | B-002, B-005 | Run high-confidence and low-confidence fixtures with identical auditable traces. |
| B-004 | F-004 | Built-in graph validation, graph/linear rendering contract, node details, mobile fallback | P0 | B-002, B-005, B-006 | Open a bounded loop scenario on desktop and mobile without losing terminal or visit-limit meaning. |
| B-008 | F-008 | Terminal signal schema and optional closure rules | P1 | B-002, B-004, B-005 | Produce `spec-add`, `manage-learn`, `manage-harvest`, and no-action outcomes from four fixtures. |
| B-007 | F-007 | Package schema, export, import preview, validation, isolated storage, fork lineage, local browse | P1 | B-001, B-002, B-004, B-005, B-006 | Round-trip a valid package and reject privacy, license, path traversal, link, CLI, and revision failures. |
| B-009 | Integrated release | Cross-feature navigation, accessibility, snapshot upgrade handling, product metrics, release checklist | P0 exit | B-001 through B-008 | Complete diagnosis -> scenario -> command evidence -> optional closure and import preview paths from one static deployment. |

### Acceptance Criteria

| Feature | Minimum observable acceptance |
|---|---|
| F-001 | The build MUST discover chains, Codex skills, Claude commands, Claude skills, workflows, and guides directly. Volatile fields such as build time MUST NOT influence the semantic digest. Parser failures and source coverage MUST be machine-readable. |
| F-002 | Every visible command MUST have a stable `command_id` and at least one evidenced variant. Filters MUST include intent, lifecycle, CLI, complexity, prerequisite, and source status. Platform absence and semantic conflicts MUST be visible. |
| F-003 | The five profile dimensions MUST be represented explicitly. Every result MUST include a primary choice, zero to two alternatives, reasons, exclusions, prerequisites, CLI, confidence state, evidence, and scenario entry. Low confidence MUST render as comparison. |
| F-004 | Built-in scenarios MUST have one entry, reachable terminals, labelled decision edges, typed nodes, bounded loops, and matching graph/linear semantics. The default guidance limits of 12 command nodes, depth 6, and 3 decision out-edges MUST be enforced or trigger scenario splitting. |
| F-005 | Every built-in factual field MUST have evidence. `missing` and unresolved `conflicted` facts MUST block publication. Stale allowed content and tombstones MUST remain discoverable from relevant pages. |
| F-006 | `zh-CN` MUST be default. Technical names and invocations MUST remain unchanged. Source hash drift MUST stale only affected messages, and search MUST find Chinese labels, English names, aliases, and invocation syntax. |
| F-007 | Valid packages MUST survive export/import without semantic loss. Imports MUST preview dependencies and compatibility before storage. Invalid license, private data, path traversal, malicious link, unknown command, unknown CLI, or incompatible revision MUST produce explicit rejection or quarantine. |
| F-008 | Stable constraint, single active insight, multiple completed artifacts, and no reusable knowledge fixtures MUST map respectively to `spec-add`, `manage-learn`, `manage-harvest`, and no recommendation. Recommendations MUST be optional and never execute commands. |
| Release | The static application MUST complete the primary end-to-end journey with keyboard navigation, WCAG 2.2 AA contrast, non-color states, reduced-motion support, mobile linear graphs, no runtime repository parsing, and 100% evidence resolution for built-in facts. |

### Done Definition

A backlog item is Done only when all applicable conditions below are met.

1. The schema and public interface are versioned, documented, and validated against real, abnormal, and golden fixtures.
2. The implementation MUST consume or emit normalized stable IDs and MUST NOT add hand-authored duplicate command facts.
3. Every user-visible fact and recommendation reason resolves to a source path, revision, content hash, and parser version.
4. Unit, schema, reconciliation, snapshot, diagnosis, graph, package-security, localization-drift, and UI acceptance tests pass for the slice.
5. Error, empty, stale, conflicted, missing, unavailable-CLI, outdated-package, and low-confidence states are implemented where relevant.
6. The slice works with `zh-CN` default and preserves exact command syntax.
7. Keyboard operation, screen-reader names, non-color encoding, zoom, long Chinese text, and mobile behavior are verified where relevant.
8. The release build is reproducible from the pinned revision; generated output contains no undeclared local absolute paths or secrets.
9. Breaking schema changes MUST raise the schema major version; consumers MUST reject unsupported major versions.
10. Product documentation records the explicit MVP exclusion and does not imply command execution, docs-site inheritance, or built-in authority for community content.
11. The feature demo is runnable from the independently deployable application or its build CLI and satisfies the feature file indexed below.
12. No REQUIRED acceptance criterion remains waived. A temporary warning MAY ship only when the guidance permits degraded publication and the UI labels it.

## 4 File Index

| File | Purpose |
|---|---|
| `analysis.md` | Product boundary, eight decisions, interfaces, release sequence, cross-feature acceptance, and Done Definition. |
| `analysis-F-001-source-registry-snapshot-builder.md` | Deterministic source discovery and immutable snapshot contract. |
| `analysis-F-002-command-catalog-cli-variants.md` | Command Entity, CLI Variant, search, filtering, comparison, and stable navigation contract. |
| `analysis-F-003-initial-command-diagnosis.md` | Five-dimensional diagnosis and explainable recommendation contract. |
| `analysis-F-004-bounded-scenario-graph-explorer.md` | Curated finite graph, linear fallback, bounds, and navigation contract. |
| `analysis-F-005-provenance-conflict-freshness.md` | Field-level evidence, conflict, freshness, tombstone, and publication gate contract. |
| `analysis-F-006-chinese-first-localization-pipeline.md` | `zh-CN` default, stable messages, source-hash drift, fallback, and future locale contract. |
| `analysis-F-007-community-scenario-packages.md` | Validated file exchange, privacy, compatibility, attribution, isolation, and lineage contract. |
| `analysis-F-008-conditional-knowledge-closure.md` | Optional terminal policy for `spec-add`, `manage-learn`, `manage-harvest`, or no action. |

## 5 Outstanding TODOs

No unresolved item blocks the product boundary or feature decomposition. The following implementation decisions MUST be closed before their owning backlog slice exits design.

| TODO | Owner | Due before | Required resolution |
|---|---|---|---|
| Stable `command_id` and `scenario_id` derivation and rename/tombstone policy | Data Architect + System Architect | B-001 implementation | Publish deterministic algorithms and migration fixtures. |
| Diagnosis benchmark corpus, confidence state thresholds, and tie behavior | Subject Matter Expert + Test Strategist + Product Owner | B-003 implementation | Approve representative Chinese and English fixtures, counterfactual exclusions, and low-confidence thresholds. |
| Initial built-in scenario set and any splits required by graph bounds | Product Owner + Subject Matter Expert + UX Expert | B-004 implementation | Name the single-goal scenario inventory and prove node, depth, branch, reachability, and loop limits. |
| Community license allowlist, privacy redaction fields, URL policy, and package size limits | Product Owner + Security/Test owners | B-007 implementation | Publish machine-readable validator policy and rejection codes. |
| Locale message granularity, reviewer roles, and current/stale/unreviewed workflow | Localization owner + Product Owner | B-006 implementation | Approve field-level hash binding and labelled fallback copy. |
| Static hosting target, bundle/performance budgets, and supported browser matrix | System Architect + UI Designer + Test Strategist | B-009 release | Record measurable budgets and verify desktop/mobile builds. |
| Public community hosting, moderation workflow, accounts, and organization collections | Product Manager + Product Owner | Post-MVP discovery | Keep outside MVP until validated package exchange demonstrates demand and a trust model is approved. |
