# F-008 Product Contract: Conditional Knowledge Closure

## Decision

Knowledge closure is an optional recommendation evaluated only at a meaningful scenario terminal. It MUST distinguish a stable project rule, one reusable active-work insight, multiple completed artifacts needing extraction, and the absence of reusable knowledge. Chain completion and knowledge completion are separate facts.

## User Outcome

At the end of relevant work, a user sees whether knowledge capture is worthwhile, which command fits the output, why it fits, and what prerequisites or side effects apply. The user can skip the recommendation without the product treating the scenario as incomplete.

## MVP Scope

The MVP MUST:

1. Accept terminal signals for task completion, artifact count and types, content stability, reuse scope, active/completed work state, and evidence sufficiency.
2. Recommend `spec-add` for stable constraints, conventions, decisions, patterns, or quality rules when category confirmation is possible.
3. Recommend `manage-learn` for one reusable insight captured during active work and explain its append-only learning-store behavior.
4. Recommend `manage-harvest` for multiple completed artifacts that require extraction, deduplication, confidence, provenance, and routing.
5. Return no recommendation when work is incomplete, no reusable knowledge exists, or evidence is insufficient.
6. Show the reason, prerequisites, expected persistence behavior, supported CLI Variant, and evidence for the recommendation.
7. Allow a comparison of mutually exclusive closure choices when signals are genuinely ambiguous.
8. Keep the recommendation optional and separate from graph topology and terminal success.

The MVP MUST NOT execute a closure command, append one universal tail to all scenarios, infer completion solely from reaching a chain terminal, or recommend `manage-harvest` for every completed phase. History, reminders, and personalized closure habits MAY follow later.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F008-A Terminal signals | Versioned input contract from F-004 | Missing evidence can produce no recommendation without an error. |
| F008-B Rule policy | Typed deterministic rules and reason codes | Equal terminal signals and snapshot produce equal outcomes. |
| F008-C Command facts | Variant availability, prerequisites, effects, evidence | A recommendation is suppressed when no verified CLI Variant exists. |
| F008-D Presentation | Optional card, reason, skip, compare state | Skipping does not alter terminal success or create a task failure. |
| F008-E Fixtures | Four canonical classes plus ambiguous and unavailable-CLI cases | No fixture generates a mandatory universal tail. |

## Acceptance Criteria

- A stable architecture constraint or quality rule fixture MUST recommend `spec-add` and require stability/category confirmation.
- A single reusable insight during active work MUST recommend `manage-learn` and identify append-only persistence.
- Multiple completed artifacts requiring extraction and deduplication MUST recommend `manage-harvest` and identify provenance, confidence, dedup, and routing behavior.
- Incomplete work, no reusable knowledge, or insufficient evidence MUST produce no closure recommendation.
- A recommendation MUST resolve to a verified CLI Variant for the selected platform; unknown platform MUST show comparison or no recommendation.
- The product MUST display why the other closure commands were excluded when a user expands the explanation.
- Closure cards MUST be skippable, and terminal success MUST remain unchanged after skip.
- No built-in scenario graph MAY encode one closure command as an unconditional terminal successor.

## Evidence

- `maestro-flow/.codex/skills/spec-add/SKILL.md` appends a category-specific stable `<spec-entry>`.
- `maestro-flow/.codex/skills/manage-learn/SKILL.md` captures one timeless insight during active work in an append-only learning store.
- `maestro-flow/.codex/skills/manage-harvest/SKILL.md` extracts from multiple artifacts, deduplicates, tracks provenance/confidence, and routes to wiki/spec/issues.
- `maestro-flow/chains/full-lifecycle.json` terminates at `done` without making knowledge capture a topology fact.
- `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx` contains a hand-authored universal-sounding harvest recommendation, demonstrating the product risk this feature corrects.

## Dependencies And Risks

F-008 depends on F-004 terminal signals, F-002 variant availability, and F-005 evidence. The principal risk is turning a helpful optional suggestion into workflow pressure. The UI SHOULD use neutral language and MUST NOT imply failure when no closure is recommended or the user skips it.

## Done

F-008 is Done when the four canonical fixtures and ambiguous/unavailable cases produce reproducible, explained, optional outcomes; exclusions are inspectable; and graph topology remains unchanged by closure policy.
