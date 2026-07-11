# F-004 UX Analysis: Bounded Scenario Graph Explorer

[Back to UX index](analysis.md)

## UX Decision

A scenario is a curated, finite answer space for one goal. Users MUST enter through a built-in scenario list, a diagnosis result, a command reverse-link, or a validated community package. They MUST NOT begin on an empty or editable canvas.

## Entry and Orientation

Every scenario opens with:

- Goal and authority label: Built-in or Community.
- Supported CLI variants and source revision.
- Estimated command count, maximum path depth, unresolved decisions, and loop presence.
- A Graph / Steps view selector.
- The current entry node and, when available, a diagnosis-derived suggested route.

The guidance limit of 12 command nodes, depth 6, and three outgoing choices per decision SHOULD be enforced before publication. Oversized content MUST be split into a scenario collection or linked sub-scenario.

Diagnosis entry focuses the primary command and marks alternatives as secondary entry points. Direct scenario entry starts at the unique entry node and shows the first unresolved decision. Command reverse-entry focuses the selected command while still explaining how the scenario normally begins.

## Progressive Branching

Decision expressions such as ctx.result.review_verdict MUST be translated into short user questions, for example “审查是否阻断后续工作？” Choices MUST state both condition and consequence:

- “已阻断 -> 进入缺口计划”
- “通过或仅警告 -> 继续测试”

Only the active decision needs full emphasis. Future alternatives remain visible as a compact outline so the user understands the bounded space without reading every branch. Changing an earlier choice MUST recompute the downstream path, name cleared choices, and SHOULD offer Undo.

Loops MUST show their visit bound and current simulated visit, for example “最多 2 次调试回路.” The quality-loop source uses max_visits 2 for debug and 3 for re-execute; the UI MUST NOT render these as open-ended cycles.

## Graph-to-Detail

Desktop uses a stable graph viewport plus a right detail drawer. Selecting a node:

1. Focuses and pans to the node.
2. Opens purpose, prerequisites, invocation, expected output, CLI variants, and evidence.
3. Updates a shareable node parameter without losing the graph viewport.

“Open full command” navigates to the canonical detail route. Back restores scenario, node, viewport, Graph/Steps mode, branch choices, and scroll. From command detail, “View in scenario” returns to the same node rather than the scenario entry.

Edges SHOULD be focusable only when they carry meaningful decision content. Pure continuity edges MAY remain non-interactive while retaining accessible labels. The graph is read-oriented; node dragging, arbitrary edge creation, and execution controls MUST remain disabled.

## Mobile Linear View

Mobile MUST default to Steps. The linear projection includes the same entry, nodes, branch questions, loop limits, terminal status, prerequisites, and closure policy as the graph. Each step is a stable list item, not a nested card.

An opt-in Graph view MAY provide pan and zoom. Node details open in a full-screen sheet. A sticky “Current decision” control MAY appear when the active branch is below the fold, but it MUST not cover focused content.

## Accessibility

The graph SHOULD use the keyboard and ARIA capabilities described by [React Flow accessibility](https://reactflow.dev/learn/advanced-use/accessibility/), including focusable nodes and automatic pan. The product MUST still supply the complete linear equivalent because canvas relationships alone are not sufficient.

A screen-reader summary announces goal, current node, selected path length, unresolved decisions, loops, and terminal status. Native controls MUST represent branch choices. Color, line style, icon, and text labels SHOULD jointly encode selected, alternative, blocked, stale, and terminal states.

## Evidence and Handoff

- chains/quality-loop.json provides decision nodes, labeled outcomes, a success terminal, and bounded cycles.
- chains/analyze-plan-execute.json provides a short linear fast track.
- chains/full-lifecycle.json provides lifecycle decisions and terminal behavior.
- [React Flow learning resources](https://reactflow.dev/learn) support custom nodes, edges, layout, and viewport controls, while product rules retain bounded read-only behavior.
- Acceptance MUST test entry from diagnosis/search/scenario list, branch revision, loop labels, deep-link restoration, mobile Steps default, keyboard traversal, and no-edit guarantees.
