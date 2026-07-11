# Design Research: Maestro Command Choice Wiki

Research date: 2026-07-11

## Product Boundary

This repository defines an independent Chinese-first wiki and decision-support product. The existing `maestro-flow/docs-site` is evidence about current content and source extraction only. Its information architecture, code, and generated data MUST NOT be treated as the implementation baseline for this product.

## Repository Evidence

### Source inventory at pinned revision

- Submodule revision: `125c61e8fbc4415a4d96342b0903d55a3ce8428b` (2026-06-26).
- `.codex/skills/`: 78 skill directories, and all 78 sampled `SKILL.md` frontmatters include `name`, `description`, and `argument-hint`.
- `.claude/skills/`: 45 skill directories.
- Cross-CLI overlap is low: 8 names occur in both sets, while 70 are Codex-only and 37 are Claude-only.
- `.claude/commands/`: 65 Markdown command files.
- `chains/`: 13 named scenario/lifecycle graphs plus `_router.json`, `_intent-map.json`, and 38 single-command graph files.
- `_intent-map.json`: 50 intent patterns and an explicit fallback to `singles/quick`.
- `workflows/`: 122 Markdown files among 167 files.
- `guide/`: 79 Markdown files among 80 files.

### Reliability findings

1. `chains/*.json` is the strongest structured source for known command sequences, entry nodes, decision nodes, and route edges.
2. Per-CLI `SKILL.md` files are the strongest source for actual semantics, constraints, arguments, and platform-specific behavior.
3. `_intent-map.json` is useful evidence for initial-command intent classification, but it is an implementation router rather than a sufficient user-facing decision model.
4. Guides and workflows provide explanatory context but are less structurally reliable and can disagree with skill definitions.
5. `spec/inventory.json` is stale: it reports `generated_at: 2026-03-15` while the pinned source is from 2026-06-26. It MUST NOT be accepted as canonical without freshness validation.
6. The existing docs-site `prebuild.js` copies `.claude` commands and skills plus guides, but does not scan the full `.codex/skills` surface. This explains incomplete or asymmetric command coverage.
7. The existing `QuickStartPage.tsx` contains a hand-authored command and scenario catalog. Hand-authored duplicated metadata is a drift risk and MUST NOT become the new wiki's source of truth.

### Knowledge-closing commands

- `manage-harvest` extracts completed artifacts and routes fragments to wiki, spec, or issue stores with provenance, confidence, and deduplication.
- `manage-learn` captures one durable insight during active work into an append-only learning store.
- `spec-add` records a stable project convention, decision, pattern, or quality rule in a category-specific spec file.
- These are distinct closure intents and SHOULD be presented as conditional terminal recommendations instead of a mandatory universal tail.

## External Product Evidence

### ComfyUI

Sources:

- https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx
- https://raw.githubusercontent.com/Comfy-Org/docs/main/interface/features/template.mdx
- https://raw.githubusercontent.com/Comfy-Org/docs/main/cloud/share-workflow.mdx
- https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx

Relevant patterns:

- A workflow is a node graph that is serializable as small, human-readable JSON and can be versioned and shared independently.
- Templates are a separate managed dependency, not hard-coded into the core application.
- Loading a template checks required dependencies and surfaces missing items before execution.
- Shared links expose the graph and its referenced assets, so privacy and provenance need explicit treatment.
- The Chinese translation carries source and block hashes (`translationSourceHash`, `translationBlockHashes`), providing a concrete model for detecting stale translations.

Adaptation for this product:

- Reuse the graph-as-data principle, not ComfyUI's unrestricted visual programming model.
- A scenario graph SHOULD be curated, finite, read-oriented by default, and bounded to one user goal.
- Each command node SHOULD declare prerequisites, supported CLI variants, evidence refs, and possible next-decision edges.
- Translation records SHOULD retain the source content hash and source revision so stale Chinese content is visible.

### Node-RED Library

Source: https://flows.nodered.org/

Relevant patterns:

- The library distinguishes nodes, flows, and collections.
- It supports search and community sharing rather than forcing users to begin in the editor.

Adaptation:

- The wiki SHOULD distinguish atomic commands, scenario chains, and curated collections.
- Search and browse SHOULD remain first-class alternatives to the visual flow view.

### n8n Workflow Marketplace

Source: https://n8n.io/workflows/

Relevant patterns:

- The marketplace exposes more than 10,000 community workflows.
- Discovery is organized around search, roles, use cases, categories, creators, and technology facets.

Adaptation:

- The sharing plaza SHOULD prioritize task intent, project state, CLI support, complexity, and author trust over generic popularity.
- Community scenarios SHOULD be versioned against a Maestro Flow revision and validated before being labeled current.

### React Flow

Sources:

- https://reactflow.dev/learn
- https://github.com/xyflow/xyflow

Relevant patterns:

- React Flow provides custom nodes, custom edges, handles, viewport controls, layouting, and sub-flow support.
- It is suitable for a bounded interactive graph, but product rules must prevent graph sprawl and mobile unusability.

## Preliminary Product Thesis

The primary experience SHOULD be a scenario diagnosis followed by a curated command-chain map. The user SHOULD NOT face an empty node canvas. The diagnosis determines an initial command from intent, project state, desired rigor, available time, and CLI environment. The graph then explains bounded alternatives and terminal knowledge-capture choices. Command cards and search provide a direct reference path, while the sharing plaza distributes versioned scenario graphs.

## Open Design Questions for Role Analysis

- The canonical normalized schema and source precedence rules across chains, Codex skills, Claude commands/skills, workflows, and guides.
- The minimum question set that selects the first command without recreating the full Maestro router.
- The boundary between an authoritative built-in scenario and a community-submitted scenario.
- How public sharing, moderation, authorship, and update compatibility affect MVP scope.
- How to represent translated text, untranslated fallbacks, review status, and source-hash drift.
- How many branch decisions remain comprehensible in desktop and mobile views.
