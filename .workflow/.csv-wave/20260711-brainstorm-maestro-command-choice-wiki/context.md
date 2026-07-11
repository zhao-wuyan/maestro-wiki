# Maestro Command Choice Wiki Brainstorm

This session defines an independent Chinese-first product tool, not a replacement skin for `maestro-flow/docs-site`. The pinned submodule is an evidence source for command, chain, workflow, and CLI behavior.

## Product Shape

- Diagnosis is the default workspace; Diagnosis, Scenarios, Commands, and Plaza remain peer top-level destinations.
- The first viewport exposes command search and built-in scenarios. Frequent users can bypass diagnosis.
- Diagnosis returns one primary command, at most two alternatives, exclusions, confidence, evidence, CLI availability, and a bounded continuation entry.
- Scenario graphs are finite, read-first, and share one typed model with their linear fallback.
- Command details separate common semantics from executable CLI Variants.
- Knowledge closure conditionally recommends `spec-add`, `manage-learn`, `manage-harvest`, or no action.

## Shared Contracts

- Trusted read loop: immutable snapshot, atomic promotion, local deterministic diagnosis, evidence health, and last-known-good fallback.
- `DecisionTrace`: one versioned record for recommendation explanation, comparison, graph focus, evidence inspection, state restoration, and replay.
- Trust dimensions: `evidence_status`, `authority_tier`, and `release_severity` remain independent.
- CLI Variant: the common actionable axis across catalog, diagnosis, scenarios, packages, and closure.
- Community graphs: validated packages reuse typed graph interfaces but keep separate authority, namespace, and lineage.

## Delivery Scope

The eight features are F-001 Source Registry & Snapshot Builder, F-002 Command Catalog & CLI Variants, F-003 Initial Command Diagnosis, F-004 Bounded Scenario Graph Explorer, F-005 Provenance/Conflict/Freshness, F-006 Chinese-first Localization, F-007 Community Scenario Packages, and F-008 Conditional Knowledge Closure.

All eight roles completed. Wave 3 found one conflict, four gaps, and four synergies. C-001 and every G/S finding were resolved with 19 target annotations and zero skipped patches. Confidence is 0.96 overall; the main implementation risks remain upstream schema-reference drift, dangling chain targets, diagnosis calibration, and hostile community packages.

## Design Direction

Use Flat Functional: Inter UI typography, monospace only for commands and paths, teal for navigation and verified continuity, orange for decisive actions, flat bordered surfaces, and at most 8px radius. Avoid marketing heroes, decorative card walls, gradients, glass effects, and unrestricted canvases. Target WCAG 2.2 AA, keyboard operation, reduced motion, mobile linear graphs, and non-color-only states.

## Next Step

Recommended next command: `$maestro-flow:maestro-blueprint --from brainstorm:brainstorm-maestro-command-choice-wiki` to turn the validated product, data, architecture, UX, UI, and test contracts into Product Brief, PRD, Architecture, and Epics.
