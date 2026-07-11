# F-005 Provenance, Conflict & Freshness - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-006](analysis-F-006-chinese-first-localization-pipeline.md)

## Data Outcome

Make trust state a first-class, queryable part of every command, variant, scenario, diagnosis reason, and translation. Each normalized field MUST retain its selected value, selected observation, all observations, resolution rule, status, and conflicts. The reconciler MUST NOT discard losing values or hide removals.

## Provenance Ledger

The ledger has four layers:

1. `SourceDocument`: exact repository, revision, path, Git blob OID, raw SHA-256, parser fingerprint, extraction time, and parse diagnostics.
2. `EvidenceRef`: source document plus JSON pointer/frontmatter key/Markdown span and excerpt hash.
3. `Observation`: typed value asserted for one subject field by one evidence ref, with authority and freshness.
4. `ResolvedField`: selected typed value plus the complete observation set and resolution rule.

This separation allows a source file to be reparsed without changing identity, permits multiple fields to cite one document, and makes conflict review independent of display text.

```yaml
resolved_field:
  value: <typed-value-or-null>
  status: verified | conflicted | stale | missing | community-unverified
  selected_observation_id: obs_<id-or-null>
  observation_ids: [obs_<id>, ...]
  resolution_rule: rule_<id>
  conflict_ids: [conflict_<id>, ...]
```

The `missing` state requires an explicit null observation result or reconciliation finding; absence of a key in generated output is a schema defect. `community-unverified` MUST be reserved for community facts and MUST NOT be used to downgrade an unresolved built-in conflict.

## Conflict Semantics

Conflicts are field- and scope-specific:

| Class | Example | Default severity | Selection rule |
|---|---|---|---|
| `variant-delta` | Codex `$maestro-next` versus Claude `Skill()` execution | info, not conflict | Keep on separate variants. |
| `semantic` | Two same-platform definitions claim incompatible outcomes | blocking | No automatic winner unless explicit precedence is authoritative for that field. |
| `invocation` / `argument` | Same variant has different syntax or flags | blocking for diagnosis | Select platform definition over workflow, preserve workflow observation. |
| `topology` | Chain JSON and prose describe different terminal path | blocking graph / warning prose | Valid chain topology wins; prose remains conflicted explanatory evidence. |
| `reference` | Node target or command cannot resolve | blocking affected node/scenario | No synthetic target or command. |
| `schema-drift` | `$schema` path missing or schema rejects real fields | warning source contract, possibly blocking parse | Adapter parses known source shape and records drift. |
| `freshness` | Inventory generated before pinned revision and coverage differs | warning/secondary exclusion | Stale source cannot win canonical selection. |

Cross-platform differences MUST be normalized before conflict comparison; otherwise the system would incorrectly report intentional platform asymmetry as disagreement. Comparisons occur within a field ownership scope such as `variant:<id>.invocation` or `scenario:<id>.nodes.<id>.next`.

## Pinned Findings as Required Fixtures

The following MUST be represented in the first validation corpus:

- All 52 chain `$schema` refs are unresolved relative to their files; the surviving schema is at `src/coordinator/chain-graph.schema.json`.
- The schema's `CommandNode` properties (`:89-112`) omit `description` used throughout the real graphs and `cwd` used by `milestone-fork-merge.json:25`.
- `full-lifecycle.json:41`, `:66`, and `:80` contain three dangling node refs.
- `quality-business-test`, `quality-integration-test`, and `quality-test-gen` are graph command refs with no current variant definition.
- `spec/inventory.json:358-369` is stale and contains machine-local source paths.
- `docs-site/prebuild.js:9-44` omits Codex skills, while `QuickStartPage.tsx:38` and `:406` duplicate command/scenario facts by hand.

These findings SHOULD remain visible even if an overlay quarantines or excludes the affected object. An overlay changes publication disposition, not source history.

## Freshness Rules

Freshness is computed per observation, then summarized per field/entity:

- Git-native source at the manifest revision is `current` unless its own metadata declares an older generated source.
- Generated inventory/docs data MUST carry a source revision or generated timestamp and coverage signature. A timestamp earlier than the pinned commit plus a coverage mismatch yields `stale`.
- A selected field is `stale` if its winning observation is stale. An entity is `mixed` when selected fields differ.
- Translation freshness is independent and uses `translation_source_hash`, not file modification time.
- Community currentness compares its revision range and locked dependencies with the validating snapshot.
- Stale explanatory text MAY publish with a label and source fallback. Stale invocation, prerequisites, effects, topology, compatibility, or diagnosis eligibility MUST block confident use.

## Tombstones and Deletions

A source disappearance first emits `source-removed`. Reconciliation checks remaining bindings:

- If another authoritative source still supports the variant/entity, update provenance and coverage only.
- If a platform source disappears, tombstone the variant and recompute command availability.
- If the last variant disappears, tombstone the command.
- If a scenario disappears, tombstone it and update reverse refs.
- Rename/merge MAY provide a replacement redirect; split provides multiple candidates and requires review.

```yaml
tombstone:
  tombstone_id: tombstone_<id>
  entity_ref: command:cmd_<id>
  reason: removed | renamed | merged | split | unsupported
  first_absent_revision: <git-revision>
  last_present_revision: <git-revision>
  replacement_refs: [cmd_<id>, ...]
  evidence_refs: [ev_<id>, ...]
```

Tombstones MUST remain in alias/ref indexes for the supported community compatibility window. Silent deletion is forbidden.

## Publication Gates

| Surface | Blocking states | Degraded-but-visible states |
|---|---|---|
| Command catalog | missing identity, no evidenced common purpose, no surviving variant | reference-only variant, stale guide copy |
| Diagnosis | missing/conflicted invocation, prerequisite, effect, CLI availability, or identity | stale explanation with current source fallback; low confidence compare mode |
| Built-in graph | dangling refs, unresolved commands, unreachable terminals, unbounded cycles | stale labels if topology remains current |
| Locale | invalid placeholders/protected tokens | stale reviewed text with explicit badge and source fallback |
| Community | schema/privacy/license/ref incompatibility | validated but outdated package in separate state |

The manifest MUST list blockers and warnings by stable diagnostic ID. Partial publication MAY exclude a quarantined scenario while publishing unaffected entities, but it MUST NOT omit the exclusion from coverage and diagnostics.

## Acceptance Contract

- Every published selected field MUST have a selected evidence ref and complete observation list.
- Losing observations MUST remain queryable from the snapshot.
- Conflict resolution MUST be deterministic for identical observations and precedence rules.
- Incremental and clean builds MUST produce identical conflict/tombstone sets.
- Snapshot diff MUST report added, changed, conflicted, stale, removed, redirected, split, and restored entities/fields.
- Provenance payloads MUST support UI summary plus deep link without rereading repository source at runtime.

## Open Decisions

- Define severity overrides for fields that are nonessential to catalog display but essential to diagnosis.
- Decide whether a maintainer overlay can select a value or only quarantine/suppress publication; the safer default is quarantine unless it cites replacement evidence.
- Define retention/privacy rules for excerpts, especially if future source registries include private repositories.
- Choose the comparison algorithm for semantic conflicts without making LLM output canonical.

