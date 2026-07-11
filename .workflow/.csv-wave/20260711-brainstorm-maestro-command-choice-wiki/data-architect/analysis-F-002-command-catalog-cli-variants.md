# F-002 Command Catalog & CLI Variants - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-003](analysis-F-003-initial-command-diagnosis.md)

## Data Outcome

Create a stable command catalog that separates shared user intent from platform-specific invocation and behavior. A `CommandEntity` MUST contain only defensible common semantics. Each Codex skill, Claude command, and Claude skill MUST remain an independently evidenced `CliVariant`; the catalog MUST NOT imply parity from a shared filename.

## Identity Model

`command_id` is an immutable registry allocation, not a slug hash. `canonical_name` is mutable and URLs SHOULD use the ID with a readable slug alias. `identity-map.yaml` records:

```yaml
bindings:
  - command_id: cmd_<id>
    canonical_name: maestro-next
    source_bindings:
      - { surface: codex_skill, path: .codex/skills/maestro-next/SKILL.md }
      - { surface: claude_command, path: .claude/commands/maestro-next.md }
    decision:
      status: accepted
      rationale: common single-command recommendation outcome; invocation is variant-scoped
      evidence: [ev_<id>, ev_<id>]
```

Auto-matching SHOULD score exact aliases, chain command refs, declared purpose, inputs, outputs, side effects, and semantic similarity. The following cases require review:

- Exact name but incompatible outcomes or destructive effects.
- Name changed but source history and semantics imply continuity.
- One source name maps to multiple candidates.
- Multiple platform definitions disagree on what appears to be a common field.

A merge MUST NOT be decided only by path basename. A rejected merge preserves separate IDs even if display names collide. A later rename retains the old name as an alias; a split creates new IDs and makes the old ID an ambiguous tombstone.

## Variant Boundary

The current source demonstrates why `platform_surface` needs three values:

| Variant | Invocation evidence | Behavioral evidence |
|---|---|---|
| `codex_skill` | `.codex/skills/maestro-next/SKILL.md:11-19` documents `$maestro-next` and Codex skill discovery | Direct in-context `$skill` execution and no agent spawning (`:42-47`). |
| `claude_command` | `.claude/commands/maestro-next.md:1-16` represents `/maestro-next` command surface | Executes selected target through `Skill()` and scans `.claude/commands/`. |
| `claude_skill` | `.claude/skills/team-coordinate/SKILL.md:81` documents `Skill(skill="team-coordinate", args=...)` | Uses TeamCreate/Agent/SendMessage tools instead of Codex CSV waves (`:1-4`, `:110-113`). |

Every variant MUST contain `platform_surface`, invocation, `argument_hint`, allowed tools, constraints, prerequisites, effects, availability, source path, source revision, content hash, parser version, evidence, and conflicts. The key `argument_hint` MUST exist even when the value is null. Because all 45 Claude skills lack frontmatter `argument-hint`, the parser SHOULD look for an explicit body invocation contract; absent evidence produces `status: missing`, never a filename-derived argument string.

Catalog availability has two layers:

```yaml
availability:
  source_presence: present | missing | shadowed
  invocation_status: verified | reference-only | unavailable | unknown
  source_scope: repository | project | global | unknown
  verified_at_revision: <git-revision>
```

Static source presence is not runtime installation. Codex `maestro-next` explicitly discovers project/global skills with `maestro ralph skills --platform codex` (`.codex/skills/maestro-next/SKILL.md:223-229`). The static wiki MUST label its result as source-level availability; a future local companion MAY overlay runtime availability without mutating the snapshot.

## Common Versus Variant Fields

| Common entity field | Variant field |
|---|---|
| Stable identity, common user outcome, broad intent/lifecycle tags, reviewed aliases | Invocation syntax, argument hints, tool surface, platform constraints, source scope, platform prerequisites/effects |
| Scenario membership by command ID | Whether a particular scenario node is callable on this surface |
| Shared conceptual relationships | Candidate pool rules, execution mechanism, session/state behavior |

Cross-platform differences SHOULD emit `variant_delta` records for comparison. They become conflicts only when two observations claim the same platform-scoped field for the same revision and disagree. For example, Codex and Claude `team-coordinate` tool sets are expected deltas; two Codex sources claiming different argument syntax would be an invocation conflict.

## Search and Projection

Search documents are derived per command plus child variants:

```yaml
search_document:
  command_id: cmd_<id>
  canonical_name: maestro-next
  aliases: [<source-and-reviewed-aliases>]
  invocations: ["$maestro-next", "/maestro-next"]
  locales:
    zh-CN: { title: <text>, summary: <text>, pinyin_initials: <derived> }
  facets:
    intent: [selection]
    lifecycle: [any]
    platform_surface: [codex_skill, claude_command]
    availability: [verified]
    evidence_status: verified
    complexity: atomic
```

Chinese title/aliases, English canonical names, and exact invocation syntax MUST be indexed. Pinyin initials MAY be a low-weight auxiliary token and MUST NOT influence identity or recommendation authority. Detail and compare pages consume the same command/variant shards, so there is no hand-authored comparison catalog.

## Reference and Publication Gates

- Every published command MUST have at least one published variant and at least one evidence ref for its common purpose.
- A variant with missing invocation MAY appear as `reference-only`; diagnosis MUST NOT recommend it as directly callable.
- Unresolved chain refs such as `quality-business-test`, `quality-integration-test`, and `quality-test-gen` MUST remain unresolved relations; the catalog MUST NOT fabricate variants to satisfy graphs.
- Same-name ambiguity MUST block automatic deep-link resolution until identity review.
- Redirects and tombstones MUST remain in the alias index for supported community-package versions.
- Inventory rows and docs-site command arrays MAY be compared to the catalog for drift, but MUST NOT publish a command.

## Acceptance Contract

- Fixture coverage MUST include same-name/same-semantics, same-name/different-semantics, rename, split, merge, missing argument hint, and platform-only commands.
- The pinned census SHOULD reconcile 78 Codex skills, 45 Claude skills, 65 Claude commands, and eight Codex/Claude skill-name overlaps without assuming eight complete equivalences.
- A `maestro-next` comparison MUST show `$maestro-next` versus `/maestro-next`/`Skill()` behavior with separate evidence.
- A `team-coordinate` comparison MUST show CSV-wave versus Team/Agent tool constraints without marking expected platform divergence as a conflict.
- Stable command URLs MUST survive canonical-name changes through ID-based routing and redirects.

## Open Decisions

- Choose ID allocation format and governance for the initial identity review.
- Define the semantic threshold that can auto-propose, but never auto-accept, a merge.
- Decide whether `claude_command` and `claude_skill` variants with identical names can both be callable or one shadows the other in a given runtime.
- Define how a future local availability overlay is signed and kept outside immutable snapshots.

