# F-003 Product Contract: Initial Command Diagnosis

## Decision

Diagnosis is a short, explainable choice flow over a normalized catalog. It MUST use five explicit dimensions: task goal, project state, desired rigor, time budget, and CLI environment. `chains/_intent-map.json` MAY generate candidates, but it MUST NOT serve as the complete product diagnosis model.

## User Outcome

A user can describe the work at hand and receive one evidence-backed first command, at most two alternatives, a clear explanation of included and excluded candidates, and a bounded scenario entry. When evidence is weak or signals disagree, the user receives a comparison state instead of false certainty.

## MVP Scope

The MVP MUST:

1. Capture all five profile dimensions, preserve unmatched task text, and allow unknown project state or CLI where appropriate.
2. Generate candidates from intent and lifecycle evidence, then filter by prerequisites and verified CLI Variant availability before ranking.
3. Distinguish complex multi-stage/high-risk work from bounded atomic work, including the semantic difference between `maestro` orchestration and `maestro-next` single-command selection.
4. Return a fixed result shape: primary choice, zero to two alternatives, reasons, prerequisites, expected effects, complexity, CLI, confidence state, evidence status, exclusions, and next scenario entry.
5. Explain confidence through signal coverage, candidate separation, missing information, conflicts, freshness, and CLI certainty.
6. Enter comparison mode when top candidates are close, material evidence conflicts, or CLI is unknown.
7. Provide a low-confidence fallback to catalog browsing or a low-risk entry while explicitly labelling the fallback.

The MVP MUST NOT execute the recommendation, mutate project state, hide excluded candidates, equate `singles/quick` fallback with universal best choice, or depend on an opaque model-only score. Natural-language assistance MAY help classify intent later, but the released reason trace MUST remain reproducible.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F003-A Profile | Versioned five-dimensional Diagnosis Profile | Saved fixture input reproduces the same profile and candidate constraints. |
| F003-B Candidate generation | Intent and lifecycle candidate observations | Each candidate records which source rule introduced it. |
| F003-C Eligibility | Prerequisite, state, freshness, conflict, and CLI filters | Every removed candidate has a user-readable exclusion reason. |
| F003-D Ranking/confidence | Deterministic reason trace and confidence state | Equal inputs and snapshot produce equal ordered results. |
| F003-E Result/navigation | Primary, alternatives, comparison, evidence, scenario entry | User can compare and open a scenario without losing diagnosis context. |

## Acceptance Criteria

- A result MUST contain exactly one primary recommendation unless no eligible candidate exists; it MUST contain no more than two alternatives.
- Every recommendation MUST point to a currently available variant for the selected CLI. Unknown CLI MUST show platform comparison rather than silently choosing one.
- Every candidate excluded by prerequisite, platform, stale/conflicted evidence, or lifecycle mismatch MUST retain an exclusion code and explanation.
- Complex or cross-phase fixtures SHOULD select an orchestration entry when evidence supports it; bounded single-action fixtures SHOULD favor an atomic command.
- Low-confidence fixtures MUST display missing-information prompts or comparison and MUST NOT use definitive success language.
- The scenario test corpus MUST cover Chinese and English intent, empty/continue intent, missing project state, unsupported CLI, close scores, stale evidence, conflicts, and unmet milestone prerequisites.
- The product MUST record which intent, state, rigor, time, and CLI signals contributed to the final order.

## Evidence

- `maestro-flow/chains/_intent-map.json` contains 50 patterns and an explicit `singles/quick` fallback.
- `maestro-flow/chains/_router.json` represents project-state routing and lifecycle evidence.
- `maestro-flow/.codex/skills/maestro-next/SKILL.md` ranks a single atomic candidate, validates Codex availability, excludes orchestration commands, and uses lifecycle state.
- `maestro-flow/.claude/commands/maestro-next.md` has a distinct Claude command surface.
- `maestro-flow/.codex/skills/maestro/SKILL.md` represents multi-step orchestration and therefore MUST NOT be presented as equivalent to `maestro-next`.

## Dependencies And Risks

F-003 depends on F-002 catalog facts and F-005 evidence states. Its main risk is recommendation overconfidence. Confidence SHOULD be a small set of explainable product states such as high, comparison-needed, and insufficient-evidence; it SHOULD NOT be presented as a statistically calibrated probability without a validated model.

## Done

F-003 is Done when the approved scenario corpus produces reproducible recommendations, alternatives, exclusions, confidence states, CLI handling, evidence traces, and scenario links, including a graceful no-eligible-candidate state.
