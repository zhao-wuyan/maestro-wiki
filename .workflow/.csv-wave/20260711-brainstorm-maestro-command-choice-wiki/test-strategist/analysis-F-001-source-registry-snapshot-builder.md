# F-001 Test Strategy: Source Registry & Snapshot Builder

## 1 Quality Objective

F-001 MUST prove that the published snapshot is a deterministic, complete and explainable transformation of one pinned Maestro Flow revision. Discovery, parsing and normalization failures MUST remain visible as diagnostics; the builder MUST NOT silently substitute `docs-site`, `spec/inventory.json` or a previous cache when a required source family is missing.

## 2 Contract Under Test

The registry SHOULD enumerate six independent adapters plus special chain routers:

| Adapter | Real pinned fixture | Required normalized evidence |
|---|---|---|
| Chain graph JSON | `chains/quality-loop.json`, negative `chains/full-lifecycle.json` | graph ID/version, entry, typed nodes, direct references, source path/revision/blob hash/span |
| Intent map/router JSON | `chains/_intent-map.json`, `chains/_router.json` | ordered patterns, fallback/strategy, state predicates and delegate graph refs |
| Codex skill Markdown | `.codex/skills/maestro-next/SKILL.md` | frontmatter, purpose, arguments, tools, constraints, platform invocation |
| Claude command Markdown | `.claude/commands/maestro-next.md` | sequence-form tools, command invocation and Claude-specific behavior |
| Claude skill Markdown | `.claude/skills/team-coordinate/SKILL.md` | skill metadata, nested referenced files and execution model |
| Workflow/guide Markdown | `workflows/harvest.md`, `guide/harvest-guide.md` | explanatory observations with lower authority and exact source spans |

`spec/inventory.json` and `docs-site/**` MUST be registered as secondary drift observations only. The builder SHOULD hash git blobs for source identity and canonical normalized records for semantic snapshot identity, so CRLF checkout conversion cannot make the same revision publish different semantics.

## 3 Fixture Matrix

| Class | Fixtures | Assertions |
|---|---|---|
| Real | All sources above plus `findings-pinned-source-fixtures.md` IDs | Parsed fields and diagnostics match reviewed golden; evidence refs resolve to the exact source blob. |
| Missing metadata | frontmatter without `name`, `description`, `argument-hint`; missing graph `entry`; empty `cmd` | Item isolated; required coverage gate fails; no guessed value becomes verified. |
| Shape variants | scalar/list `allowed-tools`, quoted/unquoted descriptions, nested Markdown references, object-keyed graph nodes | Parser accepts supported forms and produces one canonical representation. |
| Malformed | invalid JSON, invalid YAML, duplicate keys, invalid regex, truncated Markdown fence | Deterministic error code and location; no partial verified entity. |
| Encoding | CRLF, LF, UTF-8 BOM, invalid UTF-8, NFC/NFD Chinese, very long line | Valid variants normalize semantically; invalid bytes fail explicitly without replacement-character corruption. |
| Discovery safety | symlink/junction escape, `../`, absolute Windows/UNC path, case-only duplicate, ignored generated tree | Registry remains inside pinned root; repository-relative `/` paths are emitted; duplicates are diagnosed. |
| Staleness | `spec/inventory.json` dated 2026-03-15 and machine-local `D:/maestro2/...` paths | Source is marked stale/secondary; absolute paths are never published. |

## 4 Test Cases and Properties

1. **Discovery completeness:** At the pinned revision, assert 78 Codex skill directories, 45 Claude skill directories, 65 Claude command files, 13 named graphs, 38 single graphs and 50 intent patterns. A count change MUST produce an entity-level diff, not just a changed total.
2. **Adapter golden:** For each adapter, compare typed observations, warnings and source spans to reviewed canonical JSON. Golden comparison MUST exclude volatile timestamps.
3. **Pinned replay:** Build three times on Windows and Linux with clean caches. `semantic_digest`, artifact digests and coverage MUST match; `created_at` MAY differ and MUST NOT affect the digest.
4. **Cache poisoning:** Corrupt or swap one cached parse record. The builder MUST detect blob/parser-key mismatch and reparse; it MUST NOT publish mixed revisions.
5. **Parser upgrade:** Increment one parser version without source changes. Raw source identity stays stable; parser bundle hash changes; semantic diff shows only real normalized changes.
6. **Missing source family:** Remove the Codex source root from a candidate fixture. Discovery MUST emit `SRC_REQUIRED_MISSING`, coverage MUST decrease visibly and publication MUST fail.
7. **Unexplained deletion:** Delete an existing source file. The reconcile stage MUST create a tombstone or explicit removal candidate; absence MUST NOT silently erase a public ID.
8. **Schema reference failure:** All 53 pinned chain files reference missing schemas. Parsing MAY continue, but `schema_verified` MUST be false and the validator MUST use the product-owned schema.
9. **Working-tree independence:** Test with `core.autocrlf`-like line ending changes. Git-blob identity and semantic snapshot digest MUST remain stable for the same revision.
10. **Manifest integrity:** Recompute every digest, verify no unlisted artifact exists, and verify every published evidence ref belongs to the manifest revision.

Property tests SHOULD generate frontmatter key orders, YAML scalar/list variants and graph object-key orders. Invariants are: no duplicate `source_id`, no path escape, no verified field without evidence, and identical canonical output for semantically equivalent inputs.

## 5 Release Gates and Diagnostics

- Required source-family discovery: 100%.
- Registered adapter real/invalid/golden coverage: 100%.
- Pinned replay mismatch: zero tolerance.
- Parser errors MAY exclude an optional guide, but existing command/variant/graph coverage loss MUST block until an explicit disposition exists.
- Stage diagnostics MUST include `stage`, `code`, `severity`, `source_id`, `path`, `revision`, `blob_hash`, `parser_version`, location and remediation.
- The release artifact SHOULD include coverage and semantic diff against the previous promoted snapshot.

## 6 Evidence and External Pattern

Repository evidence: `maestro-flow/chains/**`, `.codex/skills/**`, `.claude/commands/**`, `.claude/skills/**`, `workflows/**`, `guide/**`, `spec/inventory.json`, and `docs-site/prebuild.js`. ComfyUI's small serializable workflow files support treating graph data as versionable input, while this product adds stricter provenance and deterministic publication.

