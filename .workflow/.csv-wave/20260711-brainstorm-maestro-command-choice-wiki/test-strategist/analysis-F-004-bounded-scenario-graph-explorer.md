# F-004 Test Strategy: Bounded Scenario Graph Explorer

## 1 Quality Objective

F-004 MUST publish only finite, explainable graphs for one user goal and MUST render the same semantics in graph and linear views. The validator MUST go beyond JSON parse and direct-reference checks: entry, reachability, terminal reachability, bounded cycles, node/fan-out/depth budgets, CLI support and closure policy all belong to the release contract.

## 2 Pinned Fixtures

| Fixture | Classification | Expected assertion |
|---|---|---|
| `chains/quality-loop.json` | Positive bounded cycle | Entry is reachable; `done` is reachable; `debug.max_visits=2` and `re_execute.max_visits=3` bound revisits. |
| `chains/full-lifecycle.json` | Negative dangling references | Report all three missing targets (`fix_plan` twice, `fix_execute` once) and reject built-in publication. |
| `chains/_router.json` | Decision/delegate graph | Validate decision edges and delegate graph existence/inputs without treating delegate terminals as completed user tasks. |
| `chains/singles/*.json` | Small atomic graphs | Validate stable IDs, one command route and terminal semantics. |
| Generated graph corpus | Boundary/property cases | Exactly-at-limit graphs pass; limit+1, unreachable islands, terminal-less SCCs and unbounded cycles fail. |

## 3 Structural and Model Tests

For each graph, assert:

1. Unique stable `scenario_id`, supported schema/revision/CLI declarations and exactly one entry.
2. Every direct `next`, failure/gate target, decision edge, branch/join and delegate graph resolves.
3. Every reachable node has a path to an allowed terminal or a finite loop exit; unreachable nodes are errors for built-in scenarios.
4. Every cycle contains a policy-recognized finite bound; `max_visits` is positive, finite and enforced in linearization.
5. Built-in command nodes `<=12`, maximum path depth `<=6`, and decision fan-out `<=3`; generated boundary fixtures test equal/greater cases.
6. Each command node resolves to an evidenced CLI Variant for every declared supported CLI.
7. Every decision edge has a user-readable label; every terminal has completion/blocked/optional-closure meaning.
8. Closure recommendation is a policy reference/overlay and MUST NOT alter source topology.

Property-based generators SHOULD create typed graphs with controlled invalid mutations: missing entry, dangling target, duplicate ID, unreachable terminal, terminal-less SCC, unbounded self-loop, excessive depth/fan-out, invalid max visits and incompatible CLI. Counterexamples MUST be seed-replayable.

## 4 Graph and Linear View Equivalence

Serialize both rendered models into a semantic projection of node IDs, ordered reachable paths, conditions, loop limits, terminal meanings and selected node. The projections MUST match. Layout coordinates, collapsed visual groups and viewport state MAY differ.

E2E tests MUST verify:

- Diagnosis focuses the exact primary command node and marks alternative entry points.
- Selecting a node in either view opens the same command/evidence data and back navigation restores selection.
- Mobile defaults to linear view; switching to graph preserves position and selection.
- Invalid graphs show a validation report or exclusion state and MUST NOT appear as a normal scenario.
- Graph controls never expose node creation, arbitrary handles or execution actions.
- Edge labels and loop limits remain available without hover.

## 5 Accessibility and Layout

- Linear view is the canonical accessible alternative and MUST expose headings/lists with the same decisions and terminals.
- Graph nodes MUST have accessible names including command, CLI, state and trust; arrow-key traversal SHOULD follow a documented graph order, while Tab reaches actionable controls.
- Focus MUST remain visible, drawers must restore focus, and screen readers MUST announce selected node and outgoing conditions.
- At 200% text zoom, 400% page zoom and longest Chinese/command fixtures, labels MUST NOT overlap or change node geometry unpredictably.
- `prefers-reduced-motion` MUST disable animated path travel, viewport transitions and pulsing edges.
- Color MUST NOT be the only distinction for command/decision/terminal, CLI, confidence or validation state.

React Flow MAY provide viewport and custom-node primitives, but tests MUST enforce read-only bounded product rules rather than accepting library defaults.

## 6 Release Gates

| Gate | Target |
|---|---|
| Direct references, entry and IDs | 100% valid |
| Reachable nodes and terminal path condition | 100% |
| Unbounded cycles | 0 |
| Built-in graph budget violations | 0 |
| Graph/linear semantic projection mismatch | 0 |
| Critical/serious accessibility findings on scenario views | 0 |
| Mobile linear-view critical journey completion | 100% |

Repository evidence: `chains/full-lifecycle.json`, `chains/quality-loop.json`, `chains/_router.json`, `src/coordinator/graph-loader.ts` and its existing direct-reference tests. External pattern: React Flow/xyflow supplies graph rendering mechanics; ComfyUI demonstrates serializable graph data, but this product MUST reject unrestricted-canvas behavior.
