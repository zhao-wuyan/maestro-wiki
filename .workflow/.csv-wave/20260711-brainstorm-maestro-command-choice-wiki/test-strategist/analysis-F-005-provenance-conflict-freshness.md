# F-005 Test Strategy: Provenance, Conflict & Freshness

## 1 Quality Objective

F-005 MUST make every visible factual value traceable to source observations and MUST preserve disagreement instead of hiding it behind precedence. Tests MUST verify `selected_value`, `selected_source`, `all_observations[]`, `resolution_rule`, status, freshness and tombstones as one contract. A release MUST NOT label an essential field verified when evidence is missing, stale beyond policy or critically conflicted.

## 2 Evidence and Conflict Fixtures

| Fixture | Sources | Expected state |
|---|---|---|
| Stale inventory | `spec/inventory.json` versus pinned directory discovery | Inventory observation is `stale`/secondary; current discovery wins; machine-local paths are sanitized. |
| Topology versus closure | `chains/full-lifecycle.json` terminal versus coordinator/guide harvest guidance | Graph topology remains selected topology; knowledge tail is a separate conflicted/conditional closure observation. |
| CLI same-name difference | Codex/Claude `team-coordinate` and `maestro-next` | Common intent MAY verify, but tools, invocation and execution model remain separate variant fields. |
| Historical guide drift | `guide/maestro-workflow-diagnosis.md` versus current `_intent-map.json` | Outdated explanatory clause becomes `stale`; it MUST NOT drive current recommendation. |
| docs-site coverage | `docs-site/prebuild.js` and `QuickStartPage.tsx` versus source registry | docs-site values are secondary/manual observations and cannot create canonical entities. |
| Source removal | Previous snapshot entity absent from candidate revision | Explicit tombstone with last evidence and reason/replacement; no silent disappearance. |

## 3 Provenance Contract Tests

For every published `ResolvedField<T>`:

- `all_observations` MUST contain the selected observation and every retained competing observation.
- Each observation MUST resolve to repository-relative path, pinned revision, git blob hash, parser version and source span/excerpt hash.
- `selected_source` MUST point to one observation unless status is `missing`.
- `resolution_rule` MUST identify the versioned field policy and reason; a generic “priority” string is insufficient.
- Evidence line/span MUST still verify against source bytes; span drift after parser changes MUST produce a reviewable diff.
- UI-visible derived claims, including recommendation reasons and trust labels, MUST link to their input fields and policy version.

Property tests SHOULD permute observation order. The selected result and conflict set MUST remain invariant. Removing the highest-priority observation MUST select the next eligible source or change to missing/conflicted; it MUST NOT reuse a cached winner.

## 4 Freshness and Staleness Tests

1. **Revision freshness:** A source observation from another revision MUST carry its revision and compatibility result; it cannot appear current merely because its path still exists.
2. **Generated timestamp:** `spec/inventory.json` with `generated_at: 2026-03-15` against a 2026-06-26 revision MUST be marked stale even if JSON is valid.
3. **Content mutation:** Change a skill clause without updating a guide/translation. Dependent explanatory records MUST become stale on the next candidate build.
4. **Parser mutation:** Parser-version change MUST rerun observations. Unchanged semantic output MAY remain verified, but provenance records and parser bundle hash update.
5. **Tombstone:** Remove/rename a source command. Existing stable URL resolves to tombstone or alias; search and scenarios do not silently point to a new same-name command.
6. **Clock independence:** Future or malformed file timestamps MUST NOT override revision/blob evidence. Build clock skew MUST NOT change semantic freshness.

## 5 Conflict Resolution and Release Gates

Test every field policy with same-value corroboration, lower-priority disagreement, equal-authority disagreement, missing winner and stale winner. Critical fields include command identity, variant invocation/availability, graph topology, prerequisites, revision compatibility and trust state.

| State | Built-in publication behavior |
|---|---|
| `verified` | Publish with evidence. |
| `conflicted` essential field | Block entity/graph or candidate snapshot according to policy. |
| `conflicted` explanatory field | MAY publish degraded only with visible conflict and no authoritative recommendation dependency. |
| `stale` behavioral field | Block current claim. |
| `stale` translation/explanation | MAY fall back to labelled source text. |
| `missing` required field/evidence | Block. |
| `community-unverified` | Separate namespace; excluded from authoritative recommendation. |

Every candidate snapshot MUST produce a semantic diff covering additions, removals/tombstones, selected-value changes, conflict changes, stale changes, evidence moves and coverage. A critical conflict hidden by a policy code mutation SHOULD be caught through mutation tests.

## 6 UI and User Tests

- The same status vocabulary (`verified`, `conflicted`, `stale`, `missing`, `community-unverified`) MUST appear consistently in catalog, diagnosis, graph, locale and community views.
- Each affected fact opens the evidence drawer at the exact resolved field; keyboard focus enters the heading and returns to the trigger on close.
- The drawer MUST expose selected value, resolution rule, source revision/path/hash and competing observations without requiring color perception.
- User tasks SHOULD verify that participants can identify which source won, why another source was rejected and whether a stale fact is safe to rely on.

Release target: 100% visible facts have resolvable evidence; zero critical conflicts/missing fields pass as verified; zero unexplained deletions; stale-source mutations are detected in the first build.

Repository evidence: `spec/inventory.json`, `docs-site/prebuild.js`, `docs-site/src/client/pages/QuickStartPage.tsx`, `chains/full-lifecycle.json`, CLI skill/command definitions and the field-priority rules in session guidance section 7.

