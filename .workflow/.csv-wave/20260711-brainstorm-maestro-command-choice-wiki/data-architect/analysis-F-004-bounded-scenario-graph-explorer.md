# F-004 Bounded Scenario Graph Explorer - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-002](analysis-F-002-command-catalog-cli-variants.md), [F-007](analysis-F-007-community-scenario-packages.md)

## Data Outcome

Normalize Maestro chain JSON into a finite, read-oriented `ScenarioGraph` that drives both graph and linear views. The graph MUST preserve source topology and evidence, MUST bridge command/delegate references through stable IDs, and MUST quarantine structural defects instead of repairing them silently.

## Upstream Shape and Normalization

`chains/full-lifecycle.json:2-14` shows the common top-level shape. Nodes are a JSON object keyed by source node name, not an array. Current node types across 52 graph files are 91 command nodes, 18 decision nodes, and 64 terminal nodes. Actual fields include:

- Command: `cmd`, `description`, `args`, `auto_flag`, `next`, `max_visits`, `extract`, `analyze`, and one `cwd`.
- Decision: `eval`, `strategy`, `description`, `edges[]` with `value`, `match`, `default`, `target`, and optional description.
- Terminal: `status`, `summary`, `delegate_graph`, and `delegate_inputs`.

The normalizer assigns immutable graph/node/edge IDs while retaining `source_key` and JSON pointers. It derives:

- one edge from command `next`;
- one edge per decision `edges[]` item;
- a cross-scenario delegate edge from terminal `delegate_graph`;
- conditions from `value`, `match`, `default`, or plain `next`;
- node visit bounds from local `max_visits`, then graph defaults.

Source `description` is an observation, not the localized display label. Chinese labels and edge explanations use stable message keys. `eval`/`match` expressions are displayed as evidence-backed technical conditions and MUST NOT be executed by the browser.

## Ref Bridge

Command nodes resolve `cmd` through the command alias/identity index and produce `command_ref` plus supported variant selectors. Router terminals such as `_router.json:89-145` resolve `delegate_graph` to `scenario_ref`. Intent-map routes resolve through the same scenario index.

Resolution statuses are `exact`, `alias`, `redirect`, `ambiguous`, `unresolved`, and `incompatible`. The source token, candidates, chosen ID, method, and evidence MUST be retained. Filename coincidence alone MUST NOT resolve a command.

Pinned blocking examples:

- `full-lifecycle` decision edges target missing `fix_plan` at lines 41 and 80.
- Its `debug.next` targets missing `fix_execute` at line 66.
- `quality-loop.json:19` and single-command graphs reference `quality-business-test`, `quality-integration-test`, and `quality-test-gen`, which are mentioned by `quality-auto-test.md:39-41` as separate skills but have no current CLI definition.

These graphs MAY remain visible in a maintainer diagnostics view, but MUST NOT be labeled valid built-in scenarios until resolved or explicitly replaced by a reviewed authored graph.

## Graph Validation

Validation runs after reference bridging:

1. Schema version and unique graph/node/edge IDs.
2. Exactly one entry and entry existence.
3. Every local edge target exists.
4. Every command node resolves to a command with at least one compatible variant.
5. Every decision edge has a distinguishable condition or default, with no more than one default.
6. All published nodes are reachable from entry.
7. At least one terminal is reachable from every non-terminal path.
8. Cycles have a finite effective `max_visits`; `quality-loop.json:69` and `:85` provide concrete bounded-loop evidence.
9. Built-in UX budgets: command-node count, maximum path depth, and decision fan-out comply with guidance; over-budget graphs MUST be split or grouped.
10. Closure policy references are valid and remain optional.
11. CLI support is the intersection of node-compatible variants for each traversable path, not a graph-level guess.

Validation emits `valid`, `quarantined`, or `invalid`. `quarantined` means parseable evidence exists but a release blocker remains. The publisher MUST NOT coerce it to valid.

## Linear Projection

The linear view is a deterministic projection of the same graph payload:

```yaml
linear_projection:
  scenario_id: scenario_<id>
  entry: node_<id>
  sections:
    - path_context: [<edge-condition-key>, ...]
      steps: [node_<id>, ...]
      branch_options: [{ edge_id: <id>, target: <id>, label_key: <key> }]
  loop_annotations: [{ node_id: <id>, max_visits: 2 }]
  terminal_options: [{ node_id: <id>, status: success, closure_policy_id: <id-or-null> }]
```

The projection MUST preserve branch conditions and loop bounds. It MUST NOT choose a branch on the user's behalf. Both desktop graph and mobile linear views deep-link to the same command IDs and provenance refs.

## Authored and Community Compatibility

Curated built-in overlays and community graphs use the normalized schema directly. They reference `command_id` and optional `variant_surfaces`; they MUST NOT embed copied command descriptions as authoritative facts. Community namespace, compatibility range, and dependency lock remain outside graph topology.

A community graph can be viewed only after all built-in command refs resolve against the selected snapshot. A tombstone redirect MAY preserve compatibility after rename/merge; a command split requires author review. Built-in promotion creates a reviewed built-in ID and regression fixtures while retaining lineage to the community package.

## Acceptance Contract

- Golden normalization MUST cover command `next`, decision `value/match/default`, terminal delegation, extraction metadata, `cwd`, and local/default `max_visits`.
- Invalid fixtures MUST cover missing entry, dangling target, unresolved command, unreachable terminal, unbounded cycle, duplicate default edge, excessive fan-out, and incompatible CLI path.
- Graph and linear projections MUST reference the same node and edge IDs.
- The pinned `full-lifecycle` graph MUST be reported as quarantined with three dangling-target diagnostics.
- Valid community graphs MUST round-trip without topology or stable-ref loss.

## Open Decisions

- Decide whether delegated graphs render inline, as sub-scenarios, or as navigation links; the data model supports a typed cross-scenario edge.
- Define exact graph budgets per viewport and whether decision-only nodes count toward the 12-node guidance budget.
- Decide whether source `eval` expressions need a safe user-facing paraphrase authored in `zh-CN` before publication.
- Determine whether unresolved historical command refs should create explicit unavailable dependency nodes in diagnostics only.

