# F-004 Bounded Scenario Graph Explorer

## Architectural Decision

Scenario graphs are immutable, curated read models for one user goal. The system MUST validate them before publication/import, MUST derive graph and linear views from the same record, and MUST NOT provide a blank canvas or runtime execution. The renderer is a presentation component, not a workflow engine.

React Flow/xyflow MAY be used, but layout SHOULD be precomputed during snapshot/package validation. The client receives fixed node dimensions and coordinates, avoiding physics/layout shifts and keeping mobile behavior predictable.

## Normalized Graph Contract

The product graph supports `command`, `decision`, and `terminal` nodes in the primary view, with optional `gate`, `fork`, `join`, and `eval` source nodes normalized into readable decision/group constructs. Command nodes reference stable command/variant IDs rather than duplicating command facts. Decision edges carry short labels plus source conditions. Terminal nodes distinguish success, failure, blocked/delegated continuation, and optional closure policy.

Delegated graphs such as `_router` terminals SHOULD become links to subscenarios. They MUST NOT be recursively inlined when doing so would violate graph bounds.

## Build/Import Validation

Default built-in limits are:

| Rule | Default |
|---|---|
| Command nodes | Maximum 12 |
| Path depth | Maximum 6 command steps |
| Decision fan-out | Maximum 3 |
| Total rendered nodes | Maximum 24, pending UX/test confirmation |
| Cycles | Every cycle contains a command with explicit `max_visits`; effective maximum 3 by default |
| Entry | Exactly one and reachable |
| Terminals | At least one; every terminal and command node reachable from entry |
| References | Every command/variant/subscenario ID resolves in the same compatible snapshot |

Validation also detects dead ends, unreachable branches, unlabelled decisions, missing default branches where required, recursive delegate cycles, incompatible CLI nodes, and closure policies attached to non-terminal nodes. Oversized graphs MUST be split into subscenarios or collections; viewport zoom is not a substitute.

## Rendering and Navigation

Desktop defaults to the bounded graph with keyboard navigation, a linear-view tab, fit-to-content controls, and detail drawer. Mobile defaults to the linear projection and MAY expose the graph as an opt-in zoomed view. Both views preserve branch conditions, loop limits, terminal meaning, CLI support, trust state, and evidence links.

Diagnosis focus is represented as a view state containing profile/trace ID, primary node, and alternative entry nodes. It does not mutate graph data. Long descriptions remain in detail panels so node dimensions stay stable.

## Failures and Observability

- `GRAPH_SCHEMA_INVALID`, `GRAPH_REFERENCE_MISSING`, `GRAPH_UNREACHABLE`, `GRAPH_UNBOUNDED_CYCLE`, `GRAPH_LIMIT_EXCEEDED`, and `GRAPH_CLI_INCOMPATIBLE` reject a built-in graph or quarantine a package.
- Client renderer errors fall back to the linear projection generated at build time.
- Metrics cover graph size/depth/fan-out distributions, split frequency, validation codes, renderer-to-linear fallback, and mobile/keyboard completion. Raw scenario/user text is unnecessary.

## Verification

- Golden graphs cover linear paths, decisions, bounded loops, delegate links, failures, and optional closure terminals.
- Property tests generate invalid references, unreachable nodes, cycles, and fan-out/size overages.
- Graph and linear projections MUST expose identical reachable commands, conditions, loop limits, and terminal meanings.
- Screenshot/accessibility tests cover desktop/mobile, long Chinese labels, longest command names, keyboard focus, zoom, and reduced motion.
- A renderer failure fixture MUST still show the complete linear view.

## Evidence

- Chain schema defines command, decision, gate, fork, join, eval, and terminal node types: `maestro-flow/src/coordinator/chain-graph.schema.json:78-87,89-112,136-179,248-267`.
- `quality-loop` contains decisions and bounded `debug`/`re_execute` loops: `maestro-flow/chains/quality-loop.json:24-30,55-69,71-90`.
- `_router` uses delegate terminals to other graphs: `maestro-flow/chains/_router.json:86-146`.
- Current loader checks references but not reachability/depth/fan-out: `maestro-flow/src/coordinator/graph-loader.ts:58-74,125-167`.
- Guidance establishes 12 command nodes, depth 6, fan-out 3, and mobile linear fallback: `guidance-specification.md:112-120`.
