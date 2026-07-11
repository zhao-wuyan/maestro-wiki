# F-004 Product Contract: Bounded Scenario Graph Explorer

## Decision

The scenario explorer is a curated read-only map for one user goal. Graph and linear presentations MUST consume the same validated graph data. The product MUST NOT expose an empty canvas, arbitrary nodes and edges, or command execution.

## User Outcome

A user can understand the likely continuation after the first command, see why branches differ, inspect prerequisites and CLI support, recognize loop limits and terminal meanings, and use a readable linear form on mobile or by preference.

## MVP Scope

The MVP MUST:

1. Support typed command, decision, and terminal nodes with one entry, labelled edges, CLI support, prerequisites, expected effects, evidence refs, and visit limits.
2. Render a graph view and semantically equivalent linear view from one graph record.
3. Default mobile to the linear view while allowing a controlled zoomable graph view where usable.
4. Link command nodes to stable catalog details and retain prior diagnosis/filter state on return.
5. Focus the diagnosis primary command and mark alternative entry points when opened from F-003.
6. Distinguish success, blocked, and optional-closure terminal meanings.
7. Enforce the default product bounds of no more than 12 command nodes, path depth 6, and 3 outgoing edges per decision; oversized content MUST split into child scenarios or a collection.
8. Validate reachability, terminal reachability, dangling references, cycles, and `max_visits` before built-in publication.

The MVP MUST NOT provide arbitrary editing, free-form node creation, runtime workflow execution, automatic session progress tracking, or graph-only navigation. Community packages MAY be previewed through this viewer only after F-007 validation.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F004-A Graph contract | Typed nodes, entry, edges, terminal, CLI support, closure policy, visit limits | Invalid references and unbounded cycles fail schema/semantic validation. |
| F004-B Built-in validation | Bounds, reachability, unique entry, terminal reachability, split guidance | Every released scenario produces a validation report. |
| F004-C Graph view | Stable node dimensions, short edge labels, controls, evidence/status affordances | Long names and Chinese labels do not resize or overlap the graph. |
| F004-D Linear view | Branch-aware ordered representation from the same data | Mobile communicates every decision and terminal without relying on spatial layout. |
| F004-E Navigation | Diagnosis focus, alternatives, catalog links, state restoration | Round-trip navigation preserves the originating profile and filters. |

## Acceptance Criteria

- Every built-in graph MUST have exactly one entry and at least one reachable terminal.
- Every node MUST be reachable from the entry; every decision edge MUST have a condition or default label.
- Every command node MUST resolve to a Command Entity and at least one supported CLI Variant.
- Every cycle MUST carry a finite visit limit; a graph with an unbounded cycle MUST fail publication.
- Graph and linear views MUST report the same nodes, decisions, branch reasons, visit limits, and terminals.
- Mobile MUST default to linear view. Keyboard and screen-reader users MUST be able to traverse equivalent information without manipulating a canvas.
- Color MUST NOT be the only encoding for CLI, validation, terminal, or confidence state.
- Closure recommendations MUST be attached by F-008 policy and MUST NOT be inserted as unconditional chain nodes.

## Evidence

- `maestro-flow/chains/full-lifecycle.json` contains typed commands, decisions, and a success terminal.
- `maestro-flow/chains/quality-loop.json` contains bounded loops with `max_visits: 2` and `max_visits: 3`.
- The pinned revision contains 13 named scenario graphs and 38 single-command graphs, providing structured fixtures without defining the product UI.
- [React Flow documentation](https://reactflow.dev/learn) and [xyflow](https://github.com/xyflow/xyflow) support custom nodes and edges, but product bounds remain independent of the rendering library.
- [ComfyUI workflow documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx) supports graph-as-data while also illustrating why this product needs stricter read-only scope.

## Dependencies And Risks

F-004 depends on F-002 stable command IDs, F-005 status/evidence, and F-006 locale content. Its main risk is visual complexity hiding semantic complexity. The validator, not the renderer, MUST own graph bounds so every presentation receives already-safe data.

## Done

F-004 is Done when all built-in fixtures pass graph validation and users can complete the same scenario-reading tasks in desktop graph, desktop linear, and mobile linear views with intact evidence and navigation context.
