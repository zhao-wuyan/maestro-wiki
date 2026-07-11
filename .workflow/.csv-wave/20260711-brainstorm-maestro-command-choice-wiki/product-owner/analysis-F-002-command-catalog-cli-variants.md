# F-002 Product Contract: Command Catalog & CLI Variants

## Decision

The catalog is a generated decision surface, not a manually maintained documentation index. A Command Entity MUST contain only shared semantics; each Codex skill, Claude command, and Claude skill implementation MUST be represented as an independent CLI Variant with its own invocation, arguments, availability, constraints, and evidence.

## User Outcome

A novice can find a command by intent and understand where it is available. A frequent user can search exact syntax, filter by lifecycle and prerequisites, compare variants, and open a stable detail URL without being misled by same-name platform differences.

## MVP Scope

The MVP MUST provide:

1. Stable `command_id` detail routes and explicit aliases without using display names as identifiers.
2. Search over Chinese title/aliases, English canonical name, descriptions, and exact invocation syntax.
3. Filters for intent, lifecycle, CLI, complexity, prerequisite, source status, and built-in/community relationship.
4. A detail layout separating common semantics from variant-specific invocation, argument hint, constraints, availability, effects, and evidence.
5. Comparison for a small set of selected commands or variants, preserving platform absence and conflicts rather than filling gaps.
6. Reverse links from a command to built-in scenarios, community scenarios, and diagnosis results that reference its stable ID.
7. Explicit states for unavailable, missing, stale, conflicted, and community-unverified variants.

The MVP MUST NOT execute commands, infer platform parity from a shared name, merge semantically different commands solely by slug, or use a hand-authored list as its source. Popularity ranking and personalized recommendations are outside this feature.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F002-A Entity model | Command Entity, aliases, tags, prerequisites, effects, complexity, evidence refs | IDs remain stable across display translation changes. |
| F002-B Variant model | Codex skill, Claude command, and Claude skill variants | Each variant exposes exact invocation and independent availability. |
| F002-C Discovery | Search index and required filters | Exact syntax and Chinese intent terms both find the correct entity. |
| F002-D Detail | Stable URL, common semantics, variant sections, provenance entry | A user can reach source revision and path from every visible factual field. |
| F002-E Compare | Side-by-side facts and missing-platform treatment | Same-name divergent implementations remain visibly different. |

## Acceptance Criteria

- Every published Command Entity MUST contain at least one evidenced CLI Variant.
- A variant MUST include platform, invocation, argument hint, availability, source path, source revision, content hash, and parser version.
- Platform absence MUST render as unavailable or absent and MUST NOT be shown as an empty equivalent implementation.
- Same-name records MAY merge only when stable-ID rules and semantic evidence support common meaning; all overridden observations MUST remain available through F-005.
- Filters MUST compose without changing the stable detail URL or losing the previous result state when navigating back.
- Technical names, paths, arguments, and invocations MUST preserve source spelling and case.
- A catalog entry with unresolved identity conflict or no evidence MUST fail the built-in publication gate.

## Evidence

- The pinned tree contains 78 Codex skill directories, 45 Claude skill directories, and 65 Claude command files, with limited name overlap.
- `maestro-flow/.codex/skills/maestro-next/SKILL.md` discovers the Codex skill pool through `maestro ralph skills --platform codex` and forbids orchestration commands from its candidate pool.
- `maestro-flow/.claude/commands/maestro-next.md` defines the Claude command surface separately.
- `maestro-flow/.codex/skills/team-coordinate/SKILL.md` and `maestro-flow/.claude/skills/team-coordinate/SKILL.md` demonstrate that a shared name does not guarantee identical coordination or tool semantics.
- `maestro-flow/docs-site/prebuild.js` and `QuickStartPage.tsx` demonstrate incomplete source coverage and manually duplicated catalog data.

## Dependencies And Risks

F-002 depends on F-001 for normalized entities, F-005 for fact status, and F-006 for locale fields. The primary risk is over-normalization that erases real platform behavior. The catalog SHOULD prefer an explicit split over a false merge when semantic evidence is insufficient.

## Done

F-002 is Done when generated catalog fixtures support exact search, all required filters, stable navigation, variant-aware details, comparison, platform-missing states, and evidence drill-down without a hand-maintained command record.
