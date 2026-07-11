# F-001 Product Contract: Source Registry & Snapshot Builder

## Decision

F-001 is the first release dependency and the authority boundary for the independent wiki. The application MUST consume a published normalized snapshot and MUST NOT ingest `maestro-flow/docs-site` output, browser-fetched Markdown, or `spec/inventory.json` as canonical runtime data.

## User Outcome

A user, maintainer, or reviewer can identify exactly which Maestro revision the wiki represents, reproduce the data set, inspect coverage and parser warnings, and distinguish a missing source from a missing product feature.

## MVP Scope

The MVP MUST:

1. Pin a source revision and record repository identity, revision, extraction time, schema version, parser versions, coverage, warnings, and semantic digest.
2. Discover `chains/*.json`, `chains/_intent-map.json`, `chains/_router.json`, `.codex/skills/*/SKILL.md`, `.claude/commands/*.md`, `.claude/skills/*/SKILL.md`, `workflows/*.md`, and `guide/*.md` directly.
3. Isolate adapters by source type and emit one evidence envelope per observation, including path, revision, locator, content hash, parser version, and parse status.
4. Run `discover -> parse -> normalize -> reconcile -> validate -> publish` with machine-readable diagnostics at every stage.
5. Publish immutable versioned output containing command entities, CLI variants, scenarios, intent/lifecycle evidence, locale records, provenance/conflicts, tombstones, coverage, and warnings.
6. Compute a semantic digest from normalized content and stable metadata. Volatile values such as `built_at` MUST NOT change that digest.
7. Preserve rejected and overridden observations for F-005 rather than discarding them.

The MVP MUST NOT include continuous upstream polling, multi-repository tenancy, a hosted ingestion service, live browser parsing, or silent replacement of an already published snapshot. A maintainer MAY run the builder manually or in CI.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F001-A Registry | Source-kind registry, pinned revision input, discovery diagnostics | All required source kinds report discovered, empty, or failed explicitly. |
| F001-B Parsers | Per-kind parsers with real, malformed, encoding, and missing-frontmatter fixtures | A parser failure identifies source path and parser version without aborting unrelated adapters. |
| F001-C Normalization | Stable raw observation and normalized entity contracts | Golden fixtures produce stable normalized JSON. |
| F001-D Reconcile/validate | Field precedence hooks, ID checks, reference checks, coverage gates | Missing and conflicting facts reach F-005 states instead of being silently selected. |
| F001-E Publish | Immutable manifest, semantic digest, snapshot directory/package, rebuild command | Two builds from identical inputs yield identical semantic digests and normalized payloads. |

## Acceptance Criteria

- The pinned revision MUST equal `125c61e8fbc4415a4d96342b0903d55a3ce8428b` for the baseline fixture.
- Discovery MUST account for the observed 78 Codex skill directories, 45 Claude skill directories, 65 Claude command files, 13 named graphs, 38 single-command graphs, and 50 intent patterns, while tolerating future count changes through manifest diff rather than hard-coded production counts.
- The builder MUST refuse an unresolvable revision and MUST NOT label a partial source checkout as complete.
- Published snapshots MUST be append-only by version or digest; rebuilding MUST create or verify an artifact, never mutate a released artifact in place.
- A secondary source such as inventory or docs-site MAY contribute a drift warning but MUST NOT override a primary chain or per-CLI definition.
- The manifest MUST expose source coverage, parser warnings, conflicts, tombstones, and content summary hash before the front end can accept the snapshot.

## Evidence

- `maestro-flow/chains/_intent-map.json` and `maestro-flow/chains/_router.json` provide structured routing observations.
- `maestro-flow/chains/full-lifecycle.json` and `maestro-flow/chains/quality-loop.json` show typed nodes, decisions, terminals, and loop limits.
- `maestro-flow/docs-site/prebuild.js` copies Claude commands/skills and guides but does not discover the complete Codex surface.
- `maestro-flow/spec/inventory.json` reports `generated_at: 2026-03-15`, older than the pinned 2026-06-26 commit.
- `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx` embeds hand-authored `COMMANDS` and `SCENARIOS`, demonstrating duplicate-data drift risk.

## Dependencies And Risks

F-001 has no feature dependency, but its schema decisions constrain every later feature. The highest risk is accidental non-determinism from timestamps, iteration order, path normalization, or parser upgrades. Parser version changes MUST create a distinguishable snapshot even when the source revision is unchanged.

## Done

F-001 is Done when a clean checkout at the pinned revision can build twice, produce identical normalized payloads and semantic digests, emit complete diagnostics, and provide a snapshot accepted by the F-002/F-004/F-005/F-006 contract fixtures.
