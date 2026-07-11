# F-003 Initial Command Diagnosis

## Architectural Decision

Diagnosis is a deterministic policy engine over the normalized snapshot, not a remote LLM and not a thin wrapper around `_intent-map.json`. It MUST explicitly model task goal, project state, rigor, time budget, and CLI environment; it MUST return one primary command, zero to two alternatives, reasons, prerequisites, exclusions, evidence state, and confidence state.

The authoritative engine SHOULD run locally in the browser. An edge function MAY run the same versioned library for server-rendered previews, but results MUST be replayable from `snapshot_hash + policy_version + DiagnosisProfile`.

## Recommendation State Machine

| State | Action | Exit condition |
|---|---|---|
| `PROFILE_PARTIAL` | Collect/derive the five dimensions; retain explicit unknowns and unmatched task text locally. | Minimum profile is complete. |
| `CANDIDATES_GENERATED` | Union intent-pattern routes, catalog tags/aliases, lifecycle routes, and scenario entries. | Candidate set exists. |
| `ELIGIBLE_FILTERED` | Remove unsupported CLI variants, unmet prerequisites, incompatible revisions, blocked trust tiers, and essential conflicts. | Every removal has an exclusion code. |
| `SCORED` | Apply versioned signal weights for intent, lifecycle, rigor, time/chain cost, evidence health, and scenario fit. | Ordered candidates and score components exist. |
| `RECOMMENDED` | Emit top pick plus up to two alternatives. | Top candidate clears evidence and separation thresholds. |
| `COMPARISON` | Present up to three candidates and missing-information prompts. | Scores are close, signals conflict, or evidence is degraded. |
| `NO_MATCH` | Explain why no eligible command remains and link to filtered catalog. | No safe candidate exists. |

The engine MUST record candidate origins, each hard filter, each score component, policy rule IDs, and evidence refs in `RecommendationTrace`. Confidence SHOULD be categorical (`high`, `qualified`, `compare`, `no-match`) rather than an unexplained percentage.

## Candidate and Fallback Policy

`_intent-map.json` provides useful bilingual patterns and graph candidates, while `_router.json` provides project-state branches. Both are inputs. First-regex-match and global `singles/quick` fallback are insufficient for a user-facing answer, so fallback MUST be labelled low confidence and SHOULD route to comparison/catalog unless the profile independently supports a quick task.

Pipeline orchestrators and atomic commands require distinct candidate classes. The engine SHOULD prefer an orchestrated scenario for cross-stage/high-rigor work and an atomic command for a bounded single action. CLI availability is a hard filter, not a scoring suggestion. Unknown CLI enters comparison and shows verified platform differences.

## Static Operation, Privacy, and Updates

No server is needed for recommendation. The profile and trace MAY be encoded into session storage or a shareable URL using enumerated values and an opaque local text handle. Raw intent text SHOULD NOT leave the browser by default. A snapshot/policy update invalidates the cached trace and replays it with a visible version-change note.

## Errors and Observability

- `PROFILE_INCOMPLETE`: remain in progressive diagnosis and identify missing dimension.
- `NO_ELIGIBLE_VARIANT`: enter `NO_MATCH` with CLI/prerequisite exclusions.
- `LOW_SEPARATION`: enter `COMPARISON`; never auto-assert success.
- `EVIDENCE_DEGRADED`: cap confidence and expose conflict/stale reasons.
- `POLICY_VERSION_MISMATCH`: reload/replay against the selected snapshot.

Privacy-preserving metrics include enumerated profile dimensions, candidate count, exclusion reasons, confidence state, alternative selection, and snapshot/policy versions. They MUST NOT include raw task descriptions or repository paths by default.

## Verification

- Curated fixtures cover every lifecycle state, both CLIs, unknown CLI, time/rigor tradeoffs, unmet prerequisites, conflicts, and one-platform-only commands.
- Counterfactual tests change one profile dimension and assert the trace explains the ranking change.
- Tie fixtures MUST enter comparison; no-match fixtures MUST not silently return `quick`.
- Replay tests MUST byte-match recommendation traces for the same snapshot/profile/policy.
- Mutation tests remove a required variant/evidence record and verify filtering/confidence degradation.

## Evidence

- The ordered regex map falls back to quick: `maestro-flow/chains/_intent-map.json:4-9,300-306`.
- The current router returns the first regex match or fallback: `maestro-flow/src/coordinator/intent-router.ts:21-51`.
- Project-state routing branches through initialization, artifacts, review, UAT, and milestone state: `maestro-flow/chains/_router.json:14-84`.
- Codex `maestro-next` already distinguishes lifecycle inference, ranking, validation, presentation, and execution states: `maestro-flow/.codex/skills/maestro-next/SKILL.md:52-104`.
- Claude scoring makes unmet prerequisites a hard removal: `maestro-flow/.claude/commands/maestro-next.md:126-155`.

