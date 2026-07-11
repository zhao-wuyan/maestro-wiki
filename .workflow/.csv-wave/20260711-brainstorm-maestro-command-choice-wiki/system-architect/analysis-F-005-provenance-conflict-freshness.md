# F-005 Provenance, Conflict & Freshness

## Architectural Decision

Provenance is part of every normalized field and recommendation reason, not a side log. The reconciler MUST retain all observations, the selected value/source, the resolution rule, and status. Essential `missing` or unresolved `conflicted` built-in fields MUST block promotion; degradable stale explanatory text MAY publish only with an explicit warning.

Trust is orthogonal to popularity and is evaluated for a specific snapshot/revision and policy version.

## Evidence and Resolution Contract

An `EvidenceRef` identifies repository-relative path, pinned revision, source blob hash, line span, and excerpt hash. `ObservedField<T>` links a parsed value to evidence, adapter/parser version, and source tier. `ResolvedField<T>` contains `selected_value`, `selected_source`, `all_observations[]`, `resolution_rule`, and one of `verified`, `conflicted`, `stale`, `missing`, or `community-unverified`.

Reconciliation applies field-level precedence:

1. Valid chain JSON controls known topology, entry/edge/terminal/loop facts.
2. Platform command/skill definitions control platform name, invocation, arguments, tools, constraints, and effects.
3. Workflows supplement detailed stages/storage/errors.
4. Guides supplement explanations, aliases, and examples.
5. Inventory/docs-site data is secondary drift evidence only.

A higher tier MUST NOT erase lower-tier observations. Semantic incompatibility creates a conflict even when precedence selects a display value.

## Trust Tiers and Release Gates

| Tier | Meaning | Recommendation/search treatment |
|---|---|---|
| `builtin-verified` | Built from pinned sources; all essential fields verified; release gates passed | Eligible by default and may support high confidence. |
| `builtin-degraded` | Essential facts verified, but allowed explanatory/translation fields are stale | Eligible with visible degradation; confidence may be capped. |
| `community-validated` | Package passed schema/security/compatibility policy for a named revision and has service/local attestation | Searchable in community scope; not equivalent to built-in. |
| `community-unverified` | Imported/submitted but not fully validated | Preview only; excluded from default diagnosis. |
| `community-outdated` | Previously validated but outside current revision/compatibility policy | Visible with migration warning; excluded from default diagnosis. |
| `rejected-quarantined` | Security, license, privacy, integrity, or semantic gate failed | Not indexed or rendered as an active graph. |

Built-in promotion MUST fail for missing command identity, invocation/availability, graph references, recommendation evidence, unresolved critical conflicts, or nondeterministic output. Stale reviewed explanation MAY degrade. Built-in promotion from community requires a source-controlled record, complete evidence, new built-in ID or explicit lineage, tests, and normal release review; it MUST NOT be a database status flip.

## Freshness, Tombstones, and Updates

Freshness is computed from source revision/blob hash, parser version, resolution policy, and translation source hash. A candidate snapshot is diffed against stable. Removed commands, variants, graphs, and locale messages generate `Tombstone` records with last-known evidence, reason, and replacement/lineage when known.

The provenance UI SHOULD show status and selected source immediately, then allow expansion to all observations, exact revision/path/hash/line, parser version, resolution rule, conflict summary, and snapshot diff. All surfaces MUST use the same status vocabulary.

## Errors and Observability

- `EVIDENCE_MISSING`: block essential built-in field.
- `SOURCE_CONFLICT`: preserve values and apply severity policy.
- `STALE_SECONDARY`: warn/degrade, never mark current.
- `SILENT_DELETION`: fail diff gate until tombstone is produced.
- `ATTESTATION_MISMATCH`: quarantine community record.

Build reports expose evidence coverage, conflicts by entity/field/source pair, stale counts/age, tombstones, suppressed records, and trust-tier counts. Client telemetry MAY record status-panel opens but MUST NOT transmit source excerpts or local paths.

## Verification

- Fixture the `full-lifecycle` versus `Maestro` harvest discrepancy and assert topology remains chain-derived while closure is separate/conflicted.
- Fixture same-name platform variants and assert independent selected sources.
- Change a source blob without changing path and verify freshness/diff behavior.
- Delete/rename records and assert tombstones preserve stable URLs.
- Attempt publication with missing evidence and unresolved critical conflict; both MUST fail.
- Validate that community status never changes built-in styling, ranking, or namespace.

## Evidence

- Guidance defines source precedence and status vocabulary: `guidance-specification.md:174-203`.
- `full-lifecycle` terminates at `done`: `maestro-flow/chains/full-lifecycle.json:83-92`.
- Codex `Maestro` catalog appends harvest to lifecycle chains: `maestro-flow/.codex/skills/Maestro/SKILL.md:475-487`.
- Existing inventory freshness risk is visible at `maestro-flow/spec/inventory.json:363-367`.
- Platform coordination differences are concrete in `.codex/skills/team-coordinate/SKILL.md:2-10` and `.claude/skills/team-coordinate/SKILL.md:2-9`.

