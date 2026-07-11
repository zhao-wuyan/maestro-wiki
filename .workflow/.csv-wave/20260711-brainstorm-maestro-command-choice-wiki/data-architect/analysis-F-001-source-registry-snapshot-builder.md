# F-001 Source Registry & Snapshot Builder - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-005](analysis-F-005-provenance-conflict-freshness.md), [F-006](analysis-F-006-chinese-first-localization-pipeline.md)

## Data Outcome

Produce a deterministic, immutable snapshot from a pinned Maestro Flow Git tree. The builder MUST expose coverage, parser failures, unresolved references, conflicts, and freshness rather than treating successful file enumeration as correctness. It MUST NOT read `docs-site` copies or the local working tree as canonical input.

## Observed Source Contracts

| Family | Actual path and shape | Authority | Required adapter behavior |
|---|---|---|---|
| Chain graph | `chains/*.json`, `chains/singles/*.json`; top-level `$schema`, `id`, `name`, `version`, `entry`, keyed `nodes`; node types currently command/decision/terminal | Topology | Parse JSON pointers, derive edges from `next`, `edges[].target`, and `delegate_graph`, retain extension fields and validate refs. |
| Intent map | `chains/_intent-map.json`; `patterns[]` has `type`, `regex`, `flags`, `route`; `fallback.graph` is `singles/quick` | Candidate routing | Compile regex only in validation sandbox, emit candidate-rule observations, never publish it as a complete diagnosis policy. |
| State router | `chains/_router.json`; decision `eval` values reference `ctx.project.*`; terminal nodes delegate to graphs | Lifecycle evidence | Extract state fields and delegated graph refs separately from user-facing labels. |
| Codex skill | `.codex/skills/*/SKILL.md`; YAML frontmatter plus XML-like/Markdown body | Codex variant | Use YAML and CommonMark parsers; all 78 files currently expose `name`, `description`, `argument-hint`, `allowed-tools`. |
| Claude command | `.claude/commands/*.md`; YAML frontmatter can contain list-valued `allowed-tools` | Claude command variant | Preserve slash invocation and `Skill()` execution semantics where stated; all 65 currently expose argument hints. |
| Claude skill | `.claude/skills/*/SKILL.md`; YAML frontmatter plus Markdown body | Claude skill variant | Keep `argument_hint` as an explicit missing field unless evidenced in the body; all 45 lack that frontmatter key. |
| Workflow | `workflows/**/*.md`; 122 Markdown files, only four with frontmatter | Operational context | Parse headings, tables, code blocks, and typed references; never assume frontmatter. |
| Guide | `guide/**/*.md`; 79 Markdown files, mixed title-only frontmatter and plain Markdown | Explanatory context | Extract explanation/alias observations at lower precedence and retain publication freshness. |
| Secondary | `spec/inventory.json`, `docs-site/**` | Drift and history | Emit findings only. Inventory metadata says `generated_at: 2026-03-15` and local `D:/maestro2/...` paths; docs-site copies omit Codex skills. |

The chain adapter MUST diagnose upstream contract drift. Every one of the 52 chain documents points to a missing relative schema, while `src/coordinator/chain-graph.schema.json:89-112` disallows `description` used by real command nodes. This is `UPSTREAM_SCHEMA_UNRESOLVED` plus `UPSTREAM_SCHEMA_DRIFT`, not a reason to discard the parseable JSON.

## Registry and Adapter Contract

Each adapter MUST return the same envelope:

```yaml
adapter_result:
  source_document: <SourceDocument>
  observations: [<Observation>, ...]
  outbound_refs: [<UnresolvedTypedRef>, ...]
  diagnostics: [<Diagnostic>, ...]
  parser_fingerprint: "<adapter-semver>+<config-sha256>"
```

The registry MUST declare repository URL, exact revision, include/exclude globs, authority class, parser fingerprint, expected family, and optional count assertion. Discovery SHOULD use `git ls-tree -r -z` so ignored files, checkout filters, and local modifications cannot enter the build. The pinned counts in `../design-research.md:13-21` SHOULD be acceptance assertions for the first snapshot and later become explicit deltas, not permanent hard-coded totals.

## Deterministic Hashing

- `raw_content_hash`: SHA-256 of bytes returned by `git cat-file`, with algorithm prefix.
- `parsed_content_hash`: SHA-256 of RFC 8785 canonical observations and refs, excluding extraction time.
- `entity_hash`: SHA-256 of a canonical entity shard with fields and observation links sorted by stable ID.
- `semantic_digest`: SHA-256 over sorted shard hashes, schema version, source revisions, parser fingerprints, identity-map hash, precedence hash, and authored-data hashes.
- `snapshot_id`: the semantic digest. `built_at` and `extracted_at` MUST be present in the manifest and MUST NOT influence it.

The builder MUST produce the same semantic digest for clean and incremental builds from identical inputs. It SHOULD record Git blob OIDs as additional provenance, but MUST use an algorithm-explicit SHA-256 for cross-repository content contracts.

## Incremental Build DAG

```text
Git blob
  -> parsed adapter result
  -> observations / outbound refs
  -> identity bindings
  -> resolved fields / conflicts
  -> bridged command and graph refs
  -> validation result
  -> locale freshness
  -> search and reverse indexes
  -> snapshot shards and manifest
```

Cache keys MUST include raw hash and parser fingerprint. The dependency index MUST map documents to observations, subjects, field paths, outbound refs, locale message keys, and index shards. A precedence change invalidates matching field domains; an identity change invalidates bound entities and every reverse reference; a parser change invalidates only its source family unless its normalized contract version changes.

Removed source files MUST emit removal observations. The reconciler decides whether a variant/entity survives through another source binding; if not, the publisher creates an explicit tombstone. Missing files MUST NOT silently reduce catalog counts.

## Diagnostics and Gates

Required diagnostic codes include:

| Code | Severity | Pinned example | Gate |
|---|---|---|---|
| `SOURCE_COUNT_DELTA` | warning/blocking by policy | Expected 78 Codex skills but discovered fewer | Block if an authority family unexpectedly disappears. |
| `UPSTREAM_SCHEMA_UNRESOLVED` | warning | 52 chain `$schema` refs resolve to no file | Publish raw source finding; continue adapter parse. |
| `UPSTREAM_SCHEMA_DRIFT` | warning | Real node `description`/`cwd` absent from schema | Preserve extension fields; require golden fixture. |
| `DANGLING_NODE_REF` | blocking scenario | `full-lifecycle` targets `fix_plan`/`fix_execute` | Quarantine affected scenario. |
| `UNRESOLVED_COMMAND_REF` | blocking node/scenario | Three `quality-*` graph commands lack CLI definitions | Quarantine node/scenario; catalog still builds. |
| `SECONDARY_SOURCE_STALE` | warning | inventory date/count mismatch | Exclude from canonical selection. |
| `PARSE_FAILED` | blocking affected document | Invalid JSON/YAML/frontmatter | Retain raw document and error; never report it as absent. |

## Acceptance Contract

- A double clean build and clean-versus-incremental build MUST produce identical semantic digests.
- The manifest MUST state revision, parser fingerprints, schema version, counts, coverage, warnings, blockers, and shard hashes.
- Every published command/variant/scenario MUST trace to at least one evidence ref.
- A fixture for each source family MUST include real, malformed, and golden normalized output.
- The builder MUST demonstrate partial publication: graph defects MAY quarantine scenarios while leaving a validated command catalog available.
- The builder MUST NOT mark a snapshot `published` while manifest-level blockers remain.

## Open Decisions

- Select the JCS implementation and prove Windows/Linux parity.
- Decide count-delta thresholds after the baseline revision.
- Decide whether source extraction runs from a bare mirror or the pinned submodule object database; both MUST read Git objects, not checkout bytes.
- Define retention for parse cache, build diagnostics, and superseded immutable snapshots.

