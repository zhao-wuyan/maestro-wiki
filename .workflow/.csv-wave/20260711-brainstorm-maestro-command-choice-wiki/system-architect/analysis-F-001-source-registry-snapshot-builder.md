# F-001 Source Registry & Snapshot Builder

## Architectural Decision

Build all authoritative product data before deployment. The builder MUST read the pinned submodule through registered adapters, MUST preserve raw observations and diagnostics, and MUST publish a content-addressed immutable snapshot. The browser MUST NOT discover or parse repository sources.

The builder is a standalone CLI/library invoked by CI and locally. It does not require a long-running service. A source-update bot MAY propose submodule bumps, but promotion remains an explicit reviewed action.

## Pipeline and Components

| Stage | Component | Output | Failure policy |
|---|---|---|---|
| Discover | `SourceRegistry` plus adapters for chains, Codex skills, Claude commands, Claude skills, workflows, guides | `source-index.json`, coverage by family | Missing required root blocks candidate release. |
| Parse | JSON Schema parser for chains; Markdown/frontmatter AST parsers for command/skill/workflow/guide sources | Typed observations plus exact source positions | Invalid item is isolated; loss of existing required coverage blocks release. |
| Normalize | Family-specific mappers into command, variant, graph, locale-source, and evidence records | Canonically shaped observations | Unknown fields remain in diagnostics, never silently discarded. |
| Reconcile | Field-level policy engine and identity registry | Resolved fields, conflicts, merge/split decisions | Essential unresolved conflicts block built-in publication. |
| Validate | Schema, identity, reference, graph, locale, release-policy, and deterministic replay validators | Machine-readable validation report | Failed gates prevent publish. |
| Publish | Canonical serializer, shard/index writer, manifest signer | `/snapshots/{hash}/...`, diff, tombstones, manifest | Artifacts are immutable and atomically promoted by channel pointer. |

Each adapter MUST return the same evidence envelope: repository-relative path, source revision, blob hash, parser ID/version, start/end position, raw field, normalized field, warnings, and observation hash. JSON is parsed structurally; Markdown is parsed with frontmatter and Markdown AST rather than regex-only extraction.

## Determinism and Snapshot Identity

Canonicalization normalizes UTF-8, line endings, Unicode normalization, path separators, object-key order, entity order, null/default treatment, and numeric/string forms. `created_at`, runner path, duration, and CI identifiers belong in non-semantic build metadata and MUST NOT affect the semantic content hash.

Snapshot identity is the tuple `(source_revision, schema_version, parser_bundle_hash, policy_hashes, content_hash)`. Two builds with the same tuple MUST byte-match for semantic artifacts. The publish step SHOULD run a clean second build in CI and compare digests before stable promotion.

## Source Updates and Deployment

1. Update the `maestro-flow` gitlink in a pull request.
2. Build a candidate and compare it with the current stable snapshot.
3. Review additions, field changes, platform changes, conflicts, coverage drops, translation staleness, graph changes, and tombstones.
4. Run adapter golden fixtures and cross-feature regression fixtures.
5. Sign and upload immutable artifacts.
6. Atomically change `stable.json` to the new manifest hash; rollback only changes this pointer.

Parser-only changes use the same flow and produce an explicit parser-caused diff even if the source revision is unchanged. The system MUST NOT auto-follow an upstream branch.

## Errors and Observability

Diagnostics MUST be emitted per stage and item with stable codes such as `SRC_REQUIRED_MISSING`, `PARSE_INVALID`, `RECONCILE_CRITICAL_CONFLICT`, `GRAPH_INVALID`, and `NONDETERMINISTIC_BUILD`. The manifest summarizes discovered/parsed/published counts by source family, warnings, conflicts, tombstones, stale locale messages, excluded graphs, and artifact digests.

## Verification

- Rebuild revision `125c61e8...` twice in clean directories and compare semantic bytes.
- Use real and malformed fixtures for every adapter.
- Assert all public evidence refs resolve to the pinned path/revision/blob hash.
- Delete and rename fixtures to verify explicit tombstones and identity migration.
- Change parser/policy versions independently and verify the manifest/diff identify the cause.
- Confirm no absolute runner paths or volatile timestamps enter semantic artifacts.

## Evidence

- The pinned baseline and explicit revision rule are in `guidance-specification.md:3-5`.
- Current source volume is recorded in `design-research.md:13-21`: 78 Codex skills, 45 Claude skills, 65 Claude commands, 13 named graphs, 38 singles, and 50 intent patterns.
- The old site copies Claude sources and guides but no Codex skill tree: `maestro-flow/docs-site/prebuild.js:9-44`.
- The secondary inventory embeds an older generation date and machine path: `maestro-flow/spec/inventory.json:363-367`.
- The current graph loader validates required fields/references but not the full product gate: `maestro-flow/src/coordinator/graph-loader.ts:34-74,125-167`.

