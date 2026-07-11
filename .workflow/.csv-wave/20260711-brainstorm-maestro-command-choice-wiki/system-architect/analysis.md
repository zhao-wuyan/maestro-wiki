# System Architect Analysis: Maestro Command-Choice Wiki

## 1 Role Mandate

Define a trustworthy, reproducible, independently deployable boundary between pinned evidence, normalized data, deterministic diagnosis, bounded graphs, localization, and untrusted packages. It does not execute Maestro commands or reproduce a Maestro runtime.

The core product MUST work from immutable static snapshots. Mutable services MAY be added for public package submission, moderation, and accounts, but those services MUST NOT become a dependency for built-in catalog, diagnosis, graph, provenance, or localization use.

## 2 Decision Digest

### Decisions

> **Cross-Role Resolution (G-003)**: F-007 MUST define a versioned import-policy contract covering compressed and uncompressed bytes, expansion ratio, file count, nesting and graph depth, parse time and memory ceilings, allowed URL schemes, external-asset prohibition, path normalization, and license decision states.

| Feature | System decision | Runtime shape | Primary gate |
|---|---|---|---|
| F-001 Source Registry & Snapshot Builder | Implement a build-time `discover -> parse -> normalize -> reconcile -> validate -> publish` pipeline with isolated source adapters and canonical serialization. | CI/build CLI; no browser parsing | Same source revision, parser bundle, policy, and schema MUST reproduce the same semantic hash. |
| F-002 Command Catalog & CLI Variants | Publish common command concepts and platform-specific variants as separate records, backed by a prebuilt search index and stable IDs. | Static snapshot shards in browser/CDN | Every command MUST have an evidenced variant; same-name semantic collisions MUST remain split or conflicted. |
| F-003 Initial Command Diagnosis | Use a deterministic, explainable state machine over the snapshot. Generate candidates, apply hard eligibility filters, score signals, then recommend or enter comparison. | Pure client function; optional edge execution only for performance | Every result MUST expose reasons, exclusions, evidence health, CLI availability, and confidence state. |
| F-004 Bounded Scenario Graph Explorer | Validate graph bounds at build/import time, precompute layout, and derive graph and linear views from one graph record. | Static data plus read-only renderer | Entry/terminal reachability, loop bounds, command-node count, depth, and decision fan-out MUST pass. |
| F-005 Provenance, Conflict & Freshness | Resolve every field through an evidence envelope, publish explicit trust tiers, and fail closed on essential missing/conflicted built-in facts. | Shared snapshot contract across all surfaces | No built-in factual field MAY be published without evidence and a resolution status. |
| F-006 Chinese-first Localization Pipeline | Store translatable messages separately from structural facts and bind each translation to the exact source-field hash. | Versioned static locale bundles and search fields | Source hash changes MUST stale only affected translations before promotion. |
| F-007 Community Scenario Packages | MVP uses validated file exchange in an isolated local namespace. Public sharing later uses a thin write/control plane and materializes immutable read indexes to CDN. | Static local import now; API, queue, object store, metadata DB later | Community data MUST never acquire built-in trust through import or popularity. |
| F-008 Conditional Knowledge Closure | Model closure as a pure terminal policy over artifact/stability signals, independent of source chain topology. | Static rule evaluation; no command execution | Rules MUST distinguish `spec-add`, `manage-learn`, `manage-harvest`, and no recommendation. |

### Interfaces

> **Cross-Role Resolution (G-004, S-004)**: Client bootstrap MUST verify channel pointer, manifest schema, shard digests, and completeness before activation; failure MUST retain the last locally verified snapshot and MUST NOT mix shards across snapshot hashes. Validated community packages MAY materialize into the built-in typed `ScenarioGraph` and `TerminalPolicy` interfaces while retaining separate namespace, authority tier, and immutable lineage.

| Producer | Consumer | Stable contract | Architectural constraint |
|---|---|---|---|
| Source adapter | Reconciler | `SourceRecord`, `EvidenceRef`, typed observations, adapter diagnostics | Adapters MUST preserve source path, revision, hash, parser version, and source position. |
| Reconciler/validator | Publisher | Resolved entities, conflicts, tombstones, validation report | Publisher MUST reject an unsupported schema major or failed release gate. |
| Snapshot publisher | Static web app | `SnapshotManifest` plus content-addressed shards and search indexes | The browser MUST NOT fetch or parse repository Markdown. |
| Command catalog | Diagnosis engine | Commands, variants, prerequisites, effects, tags, trust state | Diagnosis MUST filter unavailable CLI variants before ranking. |
| Diagnosis engine | Scenario explorer | Profile reference, primary/alternative command IDs, trace, confidence, scenario IDs | Graph focus MUST preserve the exact recommendation trace and snapshot hash. |
| Provenance layer | Catalog/diagnosis/graph/localization | `ResolvedField` and `TrustAssessment` | Status vocabulary MUST be identical on every surface. |
| Package validator | Community namespace | Parsed package, dependency report, compatibility result, attestation | Untrusted bytes MUST NOT enter the built-in namespace or active search index. |
| Community control plane | Static reader | Immutable package blobs and materialized community index | Public write availability MAY fail without breaking built-in read paths. |
| Release promoter | CDN | Signed channel pointer to an immutable snapshot hash | Promotion MUST be atomic and rollback MUST only move the pointer. |

### Cross-Cutting Positions

> **Cross-Role Resolution (G-002, S-001)**: Evidence status, authority tier, and release severity MUST remain separate versioned dimensions, with illegal combinations rejected by the publisher and unknown enum majors rejected by clients. Immutable build, atomic promotion, local deterministic diagnosis, and last-known-good fallback form one trusted read loop whose snapshot hash propagates through links, telemetry, evidence, and tests.

| Position | Normative stance | Consequence |
|---|---|---|
| Static generation versus services | Built-in data, search, diagnosis, provenance, graphs, and locales MUST be static-first. Services SHOULD be limited to mutable community/account workflows. | Core deployment works on any static host and remains available when APIs are down. |
| Determinism | Canonical JSON, stable ordering, normalized line endings/paths, and versioned policies MUST define the semantic digest. Volatile build time MUST NOT enter it. | A pinned revision can be replayed and independently verified. |
| Trust tiers | Built-in verified, built-in degraded, community validated, community unverified/outdated, and rejected/quarantined MUST remain visibly distinct. | Recommendation defaults exclude community-unverified and rejected records. |
| Source updates | Upstream changes MUST arrive through an explicit submodule bump, candidate snapshot, semantic diff, gates, and promotion. | No branch-following or silent overwrite; deletions become tombstones. |
| Schema evolution | Breaking contracts MUST increment schema major. Parsers, diagnosis policy, graph policy, and trust policy MUST be independently versioned. | Static clients reject unknown majors and MAY accept compatible minors. |
| Privacy | Diagnosis SHOULD run locally. Telemetry SHOULD NOT collect raw task text, paths, repository identifiers, or package secrets; deployments MUST NOT enable that collection by default. | Product analytics use enumerated states and coarse counters. |
| Deployment | Immutable artifacts SHOULD be cached forever; only small channel pointers are mutable. | Rollback is immediate and does not rebuild data. |

### Findings Summary

| Finding | Concrete evidence | Architecture consequence |
|---|---|---|
| The evidence baseline is pinned and reproducible. | Submodule HEAD is `125c61e8fbc4415a4d96342b0903d55a3ce8428b`; guidance lines 3-5 require explicit revisions. | Snapshot identity includes source revision and never follows upstream implicitly. |
| CLI surfaces are asymmetric. | Current counts are 78 Codex skills, 45 Claude skills, 65 Claude commands, with only 8 skill-name overlaps; `design-research.md:13-21`. | CLI Variant is a data boundary, not a display flag. |
| Same-name CLI definitions can differ. | Codex `maestro-next` validates Codex skills and invokes `$skill` (`.codex/skills/maestro-next/SKILL.md:17-20,41-49`); Claude invokes `Skill()` (`.claude/commands/maestro-next.md:14-17,40-50`). | Reconciliation MUST select behavior per platform and MUST NOT overwrite variants. |
| Existing docs extraction is incomplete for this product. | `docs-site/prebuild.js:9-44` copies Claude commands/skills and guides but no Codex skill tree. | Source discovery reads the submodule directories directly. |
| Existing inventory is stale and machine-local. | `spec/inventory.json:363-367` reports `2026-03-15` and `D:/maestro2/...` paths. | Inventory is secondary drift evidence only and absolute source paths are sanitized. |
| Intent routing is useful but insufficient. | `_intent-map.json:4-306` has 50 ordered regex patterns and falls back to `singles/quick`; `intent-router.ts:31-51` returns first match/fallback. | Diagnosis treats routes as candidate evidence, adds profile/state filters, and marks fallback low confidence. |
| Chain graphs already encode typed decisions and bounded loops. | `quality-loop.json:24-30,55-69,79-90` contains decisions, terminal state, and `max_visits`; the schema defines typed nodes at `chain-graph.schema.json:78-87`. | Build validation can preserve topology while imposing stricter product bounds. |
| Current graph loading does not enforce all product invariants. | `graph-loader.ts:34-74,125-167` checks required fields and references, but not reachability, depth, fan-out, or cycle boundedness. | The wiki needs its own graph validator and golden fixtures. |
| Topology and closure guidance conflict. | `full-lifecycle.json:83-92` terminates after milestone completion, while `.codex/skills/Maestro/SKILL.md:475-487` appends `manage-harvest` to several cataloged chains. | Chain topology remains authoritative; harvest is represented as conditional closure policy with a conflict record. |
| Closure commands have distinct persistence semantics. | `spec-add/SKILL.md:8-20`, `manage-learn/SKILL.md:8-17,44-56`, and `manage-harvest/SKILL.md:8-13,53-68`. | F-008 uses typed rules and never a universal tail. |

## 3 Architecture Detail

### 3.0 System Shape: Static Core, Optional Control Plane

The build produces immutable artifacts under `/data/snapshots/{content_hash}/`: manifest, entity/graph shards, locales, search indexes, diagnostics, and diff. The web bundle loads a signed channel pointer, verifies the manifest, and reads only that snapshot.

Diagnosis and closure evaluation SHOULD run in the browser as pure functions over versioned policy and snapshot data. Graph layout SHOULD be precomputed at build time. This removes service latency, avoids sending user intent to a server, and lets catalog/diagnosis/graph use continue offline after assets are cached.

Public sharing is a separate control plane: submission API, immutable object storage, metadata database, validation/moderation queue, and static-index materializer. The app MUST work when it is unavailable.

### 3.1 Data Model

| Record | Required fields | Ownership/invariant |
|---|---|---|
| `SnapshotManifest` | `schema_version`, `source_revision`, `parser_bundle_hash`, `policy_hashes`, `content_hash`, `artifact_digests`, `coverage`, `warnings`, `created_at` | `created_at` is metadata and MUST NOT affect `content_hash`; all referenced artifacts are immutable. |
| `SourceRecord` | `source_id`, `kind`, `path`, `revision`, `blob_hash`, `adapter_id`, `parser_version`, `discovered_at` | Path is repository-relative and normalized with `/`. |
| `EvidenceRef` | `source_id`, `path`, `revision`, `blob_hash`, `start_line`, `end_line`, `excerpt_hash` | Every selected factual value MUST resolve to at least one evidence ref. |
| `ObservedField<T>` | `value`, `evidence_ref`, `source_tier`, `parser_version`, `observed_hash` | Observations are append-only within a candidate build. |
| `ResolvedField<T>` | `selected_value`, `selected_source`, `all_observations`, `resolution_rule`, `status` | Status includes `verified`, `conflicted`, `stale`, `missing`, `community-unverified`. |
| `CommandEntity` | `command_id`, `canonical_name`, aliases, intent/lifecycle tags, prerequisites, effects, `variant_ids`, resolved descriptive fields | Common semantics only; identity MUST NOT depend solely on filename. |
| `CliVariant` | `variant_id`, `command_id`, `platform`, `surface`, invocation, argument hint, availability, constraints, effects, evidence | Codex skill, Claude command, and Claude skill remain independent variants. |
| `ScenarioGraph` | `scenario_id`, version, trust tier, entry, typed nodes, edges, terminal meanings, supported revisions/CLIs, closure policy | One goal per graph; graph and linear views consume this exact record. |
| `DiagnosisProfile` | task goal, project state, rigor, time budget, CLI environment, optional raw-text-local handle | Raw text SHOULD remain local and MUST NOT be required for persisted analytics. |
| `RecommendationTrace` | snapshot/policy versions, candidates, hard exclusions, score components, primary, alternatives, confidence state, evidence refs | Result is replayable from profile plus snapshot and policy versions. |
| `LocaleMessage` | `message_key`, locale, value, source field/hash/revision, status, reviewer, reviewed_at | Structural IDs, invocations, paths, and schema keys are never translated. |
| `CommunityPackage` | schema/package/version IDs, author, license, description messages, graph, dependencies, CLI support, revision range, evidence, lineage, digest | Bytes are immutable per version; imported records use a separate namespace. |
| `TrustAssessment` | tier, validation revision, policy version, reasons, attestation digest, assessed_at | Trust is explicit and cannot be inferred from popularity. |
| `Tombstone` | entity ID/type, last snapshot, removal evidence, replacement ID if any, reason | Source disappearance MUST NOT silently erase public identity. |

Stable IDs SHOULD use a persisted identity registry. Fingerprints MAY propose identities, but renames/merges require aliases or tombstones so URLs survive moves.

### 3.2 State Machine

Recommendation is a deterministic state machine:

`EMPTY -> PROFILE_PARTIAL -> PROFILE_READY -> CANDIDATES_GENERATED -> ELIGIBLE_FILTERED -> SCORED -> {RECOMMENDED | COMPARISON | NO_MATCH} -> SCENARIO_FOCUSED`

1. `PROFILE_READY` requires the five dimensions, allowing explicit `unknown` values.
2. Candidate generation combines intent-pattern routes, command tags/aliases, lifecycle evidence, and built-in scenario entry points. `_intent-map.json` MAY seed candidates but MUST NOT finalize a choice.
3. Hard filtering removes unsupported CLI variants, unmet prerequisites, blocked trust states, incompatible revisions, and essential unresolved conflicts. Every removal is recorded.
4. Scoring uses versioned weights for intent match, lifecycle fit, rigor, time/chain cost, evidence health, and scenario availability. It MUST NOT use an opaque remote model for the authoritative result.
5. Confidence is a state, not a cosmetic probability: `high`, `qualified`, `compare`, or `no-match`. Close top scores, missing signals, or conflicted evidence force `COMPARISON` with at most three candidates.
6. `RECOMMENDED` emits one primary and zero to two alternatives. The result can focus a scenario node but MUST NOT execute the command.
7. Snapshot or policy changes invalidate cached traces and trigger replay, never silent reuse.

### 3.3 Error Handling

| Code | Stage | Default action | User/release behavior |
|---|---|---|---|
| `SRC_REQUIRED_MISSING` | discover | Fail candidate build | No promotion; report missing source family and coverage delta. |
| `PARSE_INVALID` | parse | Isolate item, retain raw evidence, continue diagnostics | Built-in release blocks if required coverage or an existing entity is lost. |
| `NORMALIZE_UNMAPPED` | normalize | Emit missing/conflicted field | The item MAY remain in diagnostics but MUST NOT appear as verified. |
| `RECONCILE_CRITICAL_CONFLICT` | reconcile | Preserve all observations and fail essential field gate | UI never receives an apparently verified winner. |
| `GRAPH_INVALID` | validate | Reject graph | Other snapshot entities MAY publish if the manifest records exclusion and coverage. |
| `NONDETERMINISTIC_BUILD` | publish | Compare canonical artifacts and fail | Promotion is blocked until the unstable field is removed from the digest. |
| `SNAPSHOT_INTEGRITY` | client load | Refuse corrupted artifact and try last verified snapshot | Show explicit degraded/offline state; never mix snapshot hashes. |
| `RECOMMEND_NO_ELIGIBLE` | diagnosis | Enter `NO_MATCH` | Link to filtered catalog and explain exclusions; do not label `quick` as a confident default. |
| `PACKAGE_SECURITY` | import/submission | Reject or quarantine immutable bytes | Return machine-readable reasons without rendering active links/assets. |
| `COMMUNITY_SERVICE_UNAVAILABLE` | public control plane | Disable submit/live-status actions | Built-in and cached community read paths continue. |

### 3.4 Observability

Each stage MUST emit structured diagnostics with build/revision/version IDs, severity, evidence, duration, and outcome. The manifest SHOULD summarize coverage, failures, conflicts, stale translations, tombstones, excluded graphs, and validation reasons.

CI metrics SHOULD include deterministic replay success, adapter coverage, reconciliation conflicts by field, graph bound/reachability failures, stale translation ratio, snapshot size, search-index size, and promotion/rollback history. Candidate-to-stable diffs MUST be retained as review artifacts.

Client telemetry, if enabled, SHOULD record only snapshot hash, enumerated profile dimensions, confidence state, alternative selection, evidence-panel use, and error code. Raw task text, file paths, package contents, and repository names MUST NOT be collected by default. Community services add queue latency, validation outcomes, moderation age, and materialization freshness without changing built-in telemetry.

### 3.5 Configuration

| Versioned configuration | Purpose |
|---|---|
| `source-registry.json` | Source families, roots, adapter IDs, required/optional status, parser versions, discovery globs. |
| `reconciliation-policy.json` | Field-level source precedence, semantic identity rules, conflict severity, required evidence. |
| `diagnosis-policy.json` | Candidate sources, hard filters, score components, thresholds, confidence transitions, fallback behavior. |
| `graph-policy.json` | Command-node, total-node, depth, decision fan-out, cycle/max-visits, package-size limits. |
| `trust-policy.json` | Tier definitions, release gates, community license/URL/privacy rules, promotion requirements. |
| `locale-policy.json` | Default locale, fallback order, message granularity, review statuses, search aliases. |
| `deployment.json` | Channel names, artifact base URLs, signing keys by ID, supported schema majors, rollback retention. |

All semantic configuration MUST be included in the relevant policy hash and manifest. Runtime feature flags MAY change presentation, but MUST NOT change authoritative recommendation or trust behavior without a new policy version and snapshot/channel promotion.

### 3.6 Boundary Scenarios

| Scenario | Required behavior |
|---|---|
| Same filename, different platform semantics | Keep separate variants or separate command entities; display conflict/absence explicitly. |
| Chain says `done`, command catalog adds harvest | Preserve chain terminal topology; attach optional closure policy and conflict evidence. |
| Source file is renamed or removed | Identity registry maps rename; otherwise publish tombstone and preserve old URL/replacement link. |
| Same source revision, parser changes | Produce a new candidate keyed by parser bundle hash and show parser-caused diff. |
| Cycle lacks `max_visits` or exceeds policy | Reject built-in graph/package; offer no graph view until fixed. |
| Graph exceeds 12 command nodes, depth 6, or 3 decision edges | Split into subscenario/collection; do not rely on viewport zoom to hide complexity. |
| Unknown CLI | Show platform comparison and only verified variants; never invent invocation syntax. |
| Translation source hash changes | Mark only linked messages stale and show labelled source fallback. |
| Static site is offline after first load | Cached snapshot, diagnosis, search, graph, and provenance remain usable. |
| Public service is down | Disable submission/moderation freshness; built-in static experience remains intact. |
| Community package targets an older revision | Validate against range; label outdated or require explicit compatibility migration. |
| Package contains absolute paths, secrets, scripts, or unsafe URLs | Reject/quarantine before graph rendering or indexing. |
| New snapshot is corrupt or regresses coverage | Promotion fails; client channel pointer stays on the prior snapshot. |

### 3.7 Source Updates and Deployment

Updates bump the pinned submodule in review, build a candidate, run replay/fixtures/diff/cross-feature tests, review conflicts/tombstones, sign artifacts, and atomically promote the channel pointer. A scheduler MAY propose updates but MUST NOT promote or move the pin.

Static deployment consists of the web bundle, immutable snapshot directory, immutable built-in asset/package directory, and small signed channel pointers on a CDN. Immutable responses SHOULD use long-lived cache headers; channel pointers use short caching and ETag. The client MUST verify artifact digests and MUST NOT combine shards from different manifests.

The optional public-sharing control plane SHOULD use a relational metadata store, immutable object storage, asynchronous validator/moderation workers, and a CDN materializer. Package versions are append-only. Built-in promotion occurs through the source repository and release pipeline, never by flipping a community database flag.

## 4 File Index

| File | Headings/purpose |
|---|---|
| [analysis.md](analysis.md) | Role Mandate; Decision Digest; Data Model; State Machine; Error Handling; Observability; Configuration; Boundary Scenarios; updates/deployment; TODOs |
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | Adapter pipeline, determinism, source updates, snapshot publication |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | Command/variant identity, static search, stable URLs |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | Explainable recommendation state machine and trace |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | Graph validation, layout, linear fallback, renderer bounds |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | Evidence resolution, trust tiers, release gates, tombstones |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | Message/hash lifecycle, fallback, multilingual indexes |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | Local package MVP and optional public control plane |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | Terminal signal model and typed closure rules |

## 5 Outstanding TODOs

| TODO | Owners | Needed before |
|---|---|---|
| Approve stable command/scenario identity registry, rename detection, and tombstone migration algorithm. | Data Architect + System Architect | F-001/F-002 implementation |
| Define which fields are essential release blockers versus degradable explanatory fields. | Data Architect + Product Owner + Test Strategist | F-005 fixtures |
| Calibrate diagnosis score weights, confidence transitions, and Chinese/English benchmark corpus. | Subject Matter Expert + Test Strategist + System Architect | F-003 release |
| Confirm graph total-node and maximum `max_visits` defaults in addition to the agreed 12/6/3 limits. | UX Expert + Test Strategist + System Architect | F-004 release |
| Select static framework/host, search implementation, browser matrix, bundle budget, and signing mechanism. | System Architect + UI Designer + Test Strategist | Integrated implementation |
| Approve community package byte/graph limits, license allowlist, safe URL schemes, privacy patterns, and attestation format. | Product Owner + Security/Test owners + System Architect | F-007 implementation |
| Decide whether public hosting is post-MVP only or receives a read-only pilot; keep its API outside the core snapshot contract. | Product Manager + Product Owner | Roadmap commitment |
| Define retention for snapshots, build diagnostics, community versions, and moderation/audit records. | System Architect + Operations owner | Production deployment |
