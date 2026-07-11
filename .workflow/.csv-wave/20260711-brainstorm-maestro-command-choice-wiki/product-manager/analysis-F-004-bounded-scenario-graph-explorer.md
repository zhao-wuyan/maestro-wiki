# F-004 Bounded Scenario Graph Explorer

[Back to product analysis](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-008](analysis-F-008-conditional-knowledge-closure.md)

## Product Outcome

Explain what follows the first command through a curated, finite scenario map that supports inspection without becoming a visual programming tool. This follows guidance D11-D12 and section 9.2.

## MVP Boundary

MUST render the same graph data as both graph and linear views, including decisions, bounded loops, terminals, prerequisites, CLI variants, evidence state, and command-detail links. The repository provides 13 named scenario/lifecycle graphs plus 38 single-command graphs in `maestro-flow/chains/`; those are topology evidence, not permission for an unrestricted canvas. Mobile MUST retain a readable linear path.

## Decisions and Metrics

- P1 after stable command identity.
- Success: 100% fixture reachability/terminal validation, no graph exceeds approved node/branch budgets, keyboard completion and mobile comprehension parity.
- React Flow MAY implement rendering, but product rules remain framework-independent.

## Dependencies and Risks

Depends on F-001/F-002/F-005 and receives initial context from F-003; F-008 supplies conditional terminals. Risk: graph spectacle overtaking decisions. Mitigate with read-first interaction, bounded viewport controls, and immediate linear fallback.

