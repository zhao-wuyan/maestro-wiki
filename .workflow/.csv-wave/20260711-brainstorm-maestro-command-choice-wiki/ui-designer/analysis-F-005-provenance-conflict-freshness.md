# F-005 Provenance, Conflict & Freshness

[Back to UI analysis](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-006](analysis-F-006-chinese-first-localization-pipeline.md)

## UI Decision

Use one trust vocabulary and one field-level evidence drawer everywhere. Trust state MUST sit next to the fact or recommendation it qualifies; the full source graph stays one disclosure layer deeper. Built-in missing/conflicted blockers MUST NOT be disguised as neutral metadata, and community validation MUST NOT borrow the built-in verified treatment.

## Status Vocabulary

| Data state | Chinese label | Icon / shape | Color role | Default behavior |
|---|---|---|---|---|
| `verified` | `已验证` | Circle check | Teal | Compact label; opens source summary when interactive. |
| `conflicted` | `有冲突` | Triangle alert | Amber | Shows selected value plus conflict count; evidence drawer highlights resolution. |
| `stale` | `已过期` | Clock/refresh | Amber | Shows source and translation/revision drift; current source fallback is available. |
| `missing` | `缺失` | Dashed circle/minus | Red | Built-in publication blocker; affected value is not shown as verified. |
| `community-unverified` | `社区未验证` | Shield question | Neutral/blue | Excluded from authoritative recommendations by default. |
| Tombstone | `已移除` | Archive/route | Neutral + warning | Stable URL remains, with last valid snapshot and replacement link when known. |

Each badge combines icon, Chinese text, and optional count. Tooltip text MAY summarize on hover/focus, but tap/click MUST open the same summary or evidence surface. Compact badges have a 44px surrounding hit target on touch without visually inflating row height.

## Evidence Drawer

The desktop drawer is 400-440px wide and preserves catalog, diagnosis, or graph context. Mobile uses a full-height sheet/page. Content order:

1. **Qualified field:** label, displayed/selected value, trust state, and affected feature.
2. **Why this value won:** resolution rule in plain Chinese and selected source tier.
3. **Current source:** repository-relative path, revision, line range, content/excerpt hash, parser version, extraction time, and copy/open-source actions.
4. **All observations:** source type, observed value, status, and reason selected/overridden. Conflicting values use a comparison table on desktop and labelled accordion sections on mobile.
5. **Freshness:** last verified revision, changed source hash, translation state when relevant, and whether publication is blocked or degraded.
6. **History:** tombstone/replacement or prior snapshot diff when available.

Technical values use monospace only where useful. Hashes are shortened visually but copy in full. Source paths are repository-relative and MUST NOT expose machine-local roots. External/open-source actions use an icon, accessible name, and explicit destination label.

## Contextual Presentation

- **Diagnosis:** Primary recommendation shows one trust label beside confidence. Conflicts that affect ranking produce comparison state, not a small passive badge.
- **Catalog/detail:** Trust appears in the result row/header; field-level labels appear only for affected values so the page does not become badge noise.
- **Graph:** Node shows aggregate status; detail drawer lists affected fields. A conflicted edge condition MUST be explicit because it changes topology interpretation.
- **Localization:** Stale translation appears beside the translated block and links directly to source-hash evidence.
- **Community:** Validation state, compatible revision, and evidence coverage remain separate labels. `validated` does not equal built-in `verified`.
- **Snapshot/build:** Release blockers appear in a persistent maintainer banner with counts and links, not as transient toast messages.

## States and Interaction

| State | UI behavior |
|---|---|
| Evidence loading | Preserve the inline badge; drawer uses section skeletons and names the requested field. |
| Evidence unavailable | Keep trust state visible, explain whether the snapshot shard or source link failed, and offer retry/copy identifiers. |
| Conflict resolved | Show selected value first, but never hide overridden observations or the resolution rule. |
| Conflict blocks recommendation | Replace decisive result with `需要比较` or no-match and name the blocked fact. |
| Stale explanation only | Product MAY degrade with a labelled current-source fallback if the authoritative structural field remains verified. |
| Missing essential fact | Built-in item MUST not appear as authoritative; maintainer view shows publication blocker. |
| Tombstone URL | Explain removal, last supported revision, and replacement/related command; preserve back navigation. |

Drawer focus moves to its heading, remains trapped while open, closes with Escape, and restores the trigger. Status changes announced after a user action use a polite live region; background snapshot refresh MUST NOT continuously interrupt screen-reader work.

## Acceptance Cues

- The same state has the same Chinese label, icon, color role, and evidence behavior in every feature.
- Users can answer “which source, revision, and rule support this value?” without leaving their work context.
- Conflict, stale, missing, and community trust remain distinguishable without color.
- Mobile can inspect competing observations without a wide table or clipped hash/path.
- No built-in field lacking evidence is visually presented as verified.

## Evidence

- [Session guidance sections 5, 6, 7.2-7.3, 9.2, and F-005](../guidance-specification.md) defines field-level observations, status vocabulary, provenance, and publication gates.
- [Design research: Reliability findings](../design-research.md) documents stale inventory, source conflicts, and docs-site drift.
- [DESIGN.md: Semantic colors, Drawers and Dialogs, Focus, and Do/Don't](../../../impeccable/DESIGN.md) requires progressive evidence, non-color state, and preserved context.
- [Product Manager F-005](../product-manager/analysis-F-005-provenance-conflict-freshness.md) makes trust inspectable at the point of choice.

