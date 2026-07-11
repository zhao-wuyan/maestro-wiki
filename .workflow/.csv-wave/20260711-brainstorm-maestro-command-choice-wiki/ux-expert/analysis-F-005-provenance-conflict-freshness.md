# F-005 UX Analysis: Provenance, Conflict & Freshness

[Back to UX index](analysis.md)

## UX Decision

Trust MUST be decomposed into three user questions:

1. How certain is this recommendation for my profile?
2. How current and consistent is the underlying source fact?
3. Is the displayed translation current with that fact?

One generic confidence badge MUST NOT answer all three.

## Three Trust Dimensions

| Dimension | Labels | Meaning |
|---|---|---|
| Recommendation | 高把握, 可用但需确认, 信息不足 | Candidate fit and separation for the current Diagnosis Profile. |
| Evidence | 已验证, 有冲突, 已过期, 已移除, 缺失 | Field-level source status at the published snapshot. |
| Translation | 已审校, 草稿, 已过期, 使用源文, 缺失 | Locale record relationship to the selected source field hash. |

Color MAY reinforce these states but text and icons MUST carry the meaning. A recommendation can be high fit while its description translation is stale; both labels must remain visible.

## Evidence Drawer

Evidence disclosure SHOULD have three layers:

### Layer 1: Decision summary

- Why this command.
- Why alternatives were excluded.
- Which profile values mattered.
- Whether any missing value could change the result.

### Layer 2: Field provenance

- Selected field value.
- Source family, repository path, and revision.
- Freshness and conflict status.
- Number of supporting and disagreeing observations.
- Human-readable precedence reason.

### Layer 3: Technical record

- Content hash, parser version, extraction time, source locator, losing values, diagnostic IDs, and copyable source reference.

The default recommendation view MUST show Layer 1 before technical provenance. A user SHOULD be able to open the same drawer from diagnosis, catalog, scenario node, comparison, and community preview.

## Conflict and Stale States

A conflict row MUST state “sources disagree,” show the published value, summarize the selection rule, and retain every losing value. It MUST NOT imply that the losing source disappeared. Blocking conflicts disable built-in publication or action copy as defined by policy; non-blocking conflicts keep the action available with a warning.

Stale content MUST say what is stale:

- Source definition superseded.
- Generated inventory behind the pinned revision.
- Translation hash no longer matching source text.
- Community package outside its compatible revision range.

Tombstoned commands keep a stable explanation page with removal revision, reason, replacements or split candidates, affected scenarios, and community dependencies. Broken links MUST NOT replace this page.

## Navigation and Accessibility

Opening evidence MUST preserve the originating result, comparison, filter, node, and branch path. On desktop use a drawer; on mobile use a full-screen sheet with a sticky close control. Source paths and hashes SHOULD be selectable and copyable.

Status icons need accessible names and concise visible text. Conflict details SHOULD use lists or tables rather than color-coded diffs alone. Focus MUST return to the exact evidence trigger when the drawer closes.

## Evidence and Handoff

- Guidance sections 7 and 8 define field-level precedence, conflict preservation, immutable snapshots, stale translation, and tombstones.
- design-research.md identifies spec/inventory.json as stale and docs-site metadata as incomplete or hand-authored.
- .codex/skills/maestro-next/SKILL.md provides user-facing recommendation reasons and close-score warnings; the wiki adds source-level explanation without pretending that runtime scoring is canonical data.
- UI copy SHOULD be tested for correct differentiation among low fit, stale evidence, conflicting evidence, and stale translation.
