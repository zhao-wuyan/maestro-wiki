# F-008 Conditional Knowledge Closure

[Back to product analysis](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-004](analysis-F-004-bounded-scenario-graph-explorer.md)

## Product Outcome

Close a scenario with the right durable action only when the terminal evidence supports it, avoiding a generic mandatory tail.

## MVP Boundary

MUST implement the four outcomes in guidance section 9.3: `manage-learn` for one reusable active-work insight, `spec-add` for a stable constraint or convention, `manage-harvest` for completed multi-artifact extraction/routing, or no recommendation when evidence is insufficient. Each recommendation MUST explain its terminal signal and link to an evidence-backed command variant. The distinct source contracts live in `maestro-flow/workflows/learn.md`, `maestro-flow/workflows/harvest.md`, and the corresponding skill files cited by guidance.

## Decisions and Metrics

- P1, after core selection works.
- Success: all four rule families pass positive and negative fixtures; zero universal forced-tail results; users can dismiss or defer without blocking completion.
- Stable-state confirmation SHOULD precede `spec-add`.

## Dependencies and Risks

Depends on F-002 command identity and appears as terminals in F-004; diagnosis context MAY inform it but task-end signals decide. Risk: upselling process after every task. Mitigate with conservative defaults: uncertainty produces no closure recommendation.

