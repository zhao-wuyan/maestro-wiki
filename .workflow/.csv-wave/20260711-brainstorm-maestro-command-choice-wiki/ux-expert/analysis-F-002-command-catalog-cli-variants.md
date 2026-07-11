# F-002 UX Analysis: Command Catalog & CLI Variants

[Back to UX index](analysis.md)

## UX Decision

The catalog is a first-class direct path for users who know a command, lifecycle stage, or desired outcome. Search MUST be globally reachable, MUST search Chinese explanations and original technical tokens, and MUST lead to the same stable command detail used by diagnosis and scenario nodes.

## Search and Browse

The default /commands view SHOULD be populated with verified, common commands grouped by lifecycle and task intent. It MUST NOT begin as a blank search screen. The search field accepts:

- Chinese intent, such as “代码审查” or “沉淀洞察.”
- Canonical and alias names, such as maestro-next.
- Exact invocations, including $maestro-next and /maestro-next.
- Expected output or lifecycle terms.

Filters SHOULD include intent, lifecycle, CLI, surface type, rigor, prerequisites, freshness, and scenario membership. Active filters MUST be visible as removable chips and represented in URL-safe state. Zero results MUST explain which filters conflict, offer one-click reset, and keep a small set of verified suggestions visible.

This follows the browse-plus-flow pattern shown by the [Node-RED Library](https://flows.nodered.org/), which distinguishes nodes, flows, and collections instead of forcing users into an editor.

## Command Detail

The stable route /commands/:command_id MUST use this order:

1. Common command purpose and “use when / avoid when.”
2. CLI availability summary.
3. Variant selector for Codex skill, Claude command, and Claude skill.
4. Invocation, arguments, prerequisites, effects, and expected artifacts for the selected variant.
5. Similar commands with explicit differentiators.
6. Scenarios containing the command and the node position in each.
7. Evidence, conflicts, freshness, and translation status.

Common semantics MUST NOT overwrite variant differences. The Codex maestro-next source validates the platform skill pool and invokes with a dollar sigil, while the Claude command uses a slash command surface and a different candidate resolution mechanism. The detail page MUST make that difference scannable before copy.

## Variant Comparison

Comparison SHOULD support two or three commands or variants. Columns MUST remain aligned across:

- Purpose and scope.
- Atomic command versus orchestrator.
- Invocation and argument hints.
- CLI availability and source scope.
- Prerequisites and side effects.
- Expected outputs.
- Relevant scenarios.
- Evidence and freshness.

Unavailable cells MUST say “not available on this surface” rather than disappear. A same-name semantic conflict MUST produce separate entities or an explicit unresolved identity state, never one blended row.

## Navigation and Mobile

Opening a command from search SHOULD use a route transition that preserves query, filters, sort, result position, and comparison selection. Opening from a scenario SHOULD preserve scenario ID, node ID, branch choices, view mode, and viewport. “Back to results” and “Back to scenario” labels SHOULD reflect the actual origin.

On mobile, results use full-width compact rows. Filters open in a sheet with an applied-count label. Variant comparison becomes stacked attribute sections with a sticky command switcher; it MUST NOT require horizontal page scrolling.

## Evidence and Handoff

- maestro-flow/.codex/skills/maestro-next/SKILL.md documents Codex pool validation, project/global scope, top-N alternatives, and prerequisite removal.
- maestro-flow/.claude/commands/maestro-next.md documents the slash-command flow and excludes pipeline orchestrators from its candidate pool.
- design-research.md records only eight overlapping names across Codex and Claude skill sets, so CLI filters and missing-platform states are essential.
- F-003 consumes eligible variants; F-004 supplies reverse scenario links; F-005 supplies evidence state; F-006 supplies bilingual indexing.
