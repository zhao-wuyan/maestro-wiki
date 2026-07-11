# F-004 Bounded Scenario Graph Explorer

[Back to UI analysis](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-008](analysis-F-008-conditional-knowledge-closure.md)

## UI Decision

Provide a read-first, pre-laid-out scenario graph with a semantically equivalent linear view. The graph MUST explain one bounded goal; it MUST NOT expose node creation, arbitrary connections, execution controls, or an empty canvas. Mobile defaults to linear steps, and graph view remains an optional inspection mode.

## Layout and Toolbar

The desktop graph uses a left-to-right layout with fixed nodes, orthogonal or gently curved routed edges, and enough whitespace to distinguish branches without requiring constant zoom. The toolbar includes:

- `图 / 步骤` segmented control.
- Fit-to-view, zoom in, and zoom out icon buttons with tooltips and accessible names.
- Current CLI segmented control or labelled selector.
- Scenario summary: goal, version, compatibility, trust, node/depth/branch counts.
- Optional `聚焦首选` action when entered from diagnosis.

No minimap is shown by default because graphs are bounded; it MAY appear only when validated scenario dimensions prove it useful. Panning and pinch zoom are enhancements, not required paths.

## Node and Edge Language

| Type | Stable size | Visible content | Non-color identity |
|---|---|---|---|
| Command | `240 x 104px` | Command name, CLI, complexity, trust; one short output/intent label | Terminal/command icon, rectangular shape, type label for screen readers |
| Decision | `200 x 88px` | Plain Chinese question and branch count | Diamond icon, `判断` label, distinct border pattern |
| Terminal | `200 x 80px` | `完成`, `阻断`, or `可选闭环` plus meaning | Flag/check/stop icon and explicit terminal type |

Command names wrap to two lines; descriptions and provenance stay in the detail drawer. Branch edges carry persistent short labels such as `已有计划` / `尚无计划`. Loop edges are dashed, use a return arrow, and say `最多 N 次`. Arrowheads, stroke pattern, and text preserve meaning without color.

The diagnosis-selected node uses an orange keyline, `首选` label, and current-node icon. The primary path uses a solid teal stroke; alternatives use dashed/dotted patterns plus labels. Focus adds a 2px teal ring outside the state keyline so focus and selection remain distinguishable.

## Linear Parity

The linear view is generated from the same graph record and MUST show:

1. Scenario goal, entry, compatibility, and trust.
2. Numbered command steps with CLI, prerequisites, expected output, and detail link.
3. Decision groups with labelled alternatives; the selected branch is explicit.
4. Loop blocks with `重复条件` and `最多 N 次`.
5. Terminal meaning and optional F-008 closure recommendation.

Switching views preserves focused node/step, selected branch, diagnosis context, and open detail identity. The linear view is the default below 768px and is also the primary screen-reader representation.

## Interaction and Accessibility

- Keyboard enters at the scenario entry or diagnosis-focused node. Arrow keys follow semantic predecessor/successor order; Enter opens detail; Escape closes it; Home returns to entry; End moves to the selected reachable terminal.
- Node hover MAY preview outgoing edges on fine pointers. Tap/focus selects the node, and a visible details icon provides the same action; edge labels MUST never depend on hover.
- The canvas itself does not capture page scroll until explicitly focused. Visible zoom controls and the linear view provide alternatives to wheel/pinch gestures.
- Evidence details open in a drawer without resizing the graph viewport; closing restores focus and viewport position.
- Reduced motion changes animated pan/edge emphasis to instant state changes. No travelling dots, pulsing nodes, auto tours, or animated layout.
- Invalid, over-budget, or unbounded graphs render a clear unavailable state with a linear diagnostic summary for maintainers; they MUST NOT partially render as trustworthy.

## Legibility and Responsive Rules

- Built-in scenarios SHOULD stay within 12 command nodes, depth 6, and 3 outgoing edges per decision; overages require split/subscenario treatment [guidance section 4.6](../guidance-specification.md).
- Edge labels use compact 13px UI text on an opaque surface; they cannot overlap nodes or other labels at default fit.
- Node dimensions remain constant across desktop/tablet. The viewport changes; node typography does not shrink with width.
- At 768-1023px the graph may use a larger initial zoom-out but must keep fit/zoom controls reachable. At <=767px, linear view is default and graph view opens full-screen.
- At 200% zoom, users can switch to linear view without losing semantic position; no essential node text is clipped.

## Acceptance Cues

- Graph and linear views expose identical nodes, conditions, loop bounds, and terminals.
- Every node type, trust state, branch, and selected path has non-color encoding.
- Touch, keyboard, and screen-reader users can reach command details and complete the scenario interpretation.
- No graph control implies editing or execution.
- The selected node, edge labels, focus ring, and command names remain legible at all target viewports.

## Evidence

- [Session guidance sections 1.2, 4.6-4.7, 6, 9.2, and F-004](../guidance-specification.md) sets finite graph, linear parity, node content, and mobile requirements.
- [Design research: ComfyUI and React Flow adaptations](../design-research.md) supports graph-as-data while rejecting unrestricted visual programming.
- [DESIGN.md: Graph Nodes, Drawers, Animation, and Do/Don't](../../../impeccable/DESIGN.md) fixes stable node dimensions, progressive details, and restrained motion.
- [Product Manager F-004](../product-manager/analysis-F-004-bounded-scenario-graph-explorer.md) makes graph explanation subordinate to the user decision.

