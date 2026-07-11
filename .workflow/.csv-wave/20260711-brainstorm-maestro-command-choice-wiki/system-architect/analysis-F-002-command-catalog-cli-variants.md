# F-002 Command Catalog & CLI Variants

## Architectural Decision

The catalog MUST separate a stable cross-platform `CommandEntity` from one or more independently evidenced `CliVariant` records. Shared names are candidate links, not proof of shared semantics. A missing platform variant MUST remain visible as absence rather than being synthesized from another platform.

Catalog pages, compare views, filters, and search run from static snapshot shards. Hand-authored UI lists MAY curate collections by stable ID but MUST NOT duplicate command facts.

## Data and Identity Contract

`CommandEntity` owns stable `command_id`, canonical name, aliases, common purpose, intent/lifecycle tags, prerequisites/effects shared across verified variants, and variant references. `CliVariant` owns platform (`codex` or `claude`), surface (`skill`, `command`, or platform skill), invocation syntax, argument hint, allowed tools, availability, platform constraints/effects, and resolved evidence.

Identity SHOULD use a persisted registry that maps source identities and semantic fingerprints to stable command IDs. Automatic filename/name matches MAY propose merges, but ambiguous same-name records require an explicit merge/split decision. Renames preserve the old URL through aliases or tombstones.

## Static Catalog and Search

The publisher SHOULD emit:

- a compact command summary shard for browsing;
- detail shards by command ID;
- variant and evidence shards loaded on demand;
- a prebuilt search index containing Chinese labels/aliases, English canonical names, exact invocation syntax, intent/lifecycle tags, and platform availability;
- reverse indexes from command to built-in/community scenarios.

Stable routes use `/commands/{command_id}` and MAY include a readable slug that is not identity-bearing. Filters MUST be computed from normalized fields, not UI-authored arrays. Search ranking SHOULD prefer exact invocation/name, then reviewed locale aliases, then tags/descriptions; trust and compatibility are filters/boosts, never hidden substitutions.

## Platform Boundary

Codex `maestro-next` discovers installed skills using `maestro ralph skills --platform codex`, records scope/path, and invokes `$skill`; Claude `maestro-next` uses its command surface and `Skill()`. The catalog therefore stores discovery and invocation rules per variant. `team-coordinate` also differs materially: Codex uses `spawn_agents_on_csv`, while Claude uses a coordinator/team-worker model. These records MUST NOT overwrite one another.

The catalog MAY compute a common summary only when selected values are semantically compatible. Otherwise it shows variant-specific summaries or a conflict badge and comparison.

## Failures and Observability

- `IDENTITY_COLLISION`: keep records split and require review.
- `VARIANT_NO_EVIDENCE`: exclude from built-in catalog.
- `PLATFORM_MISSING`: publish absence with evidence coverage, not an error.
- `SEARCH_INDEX_DRIFT`: fail build if index IDs/digests do not match snapshot entities.
- `UNSUPPORTED_SCHEMA`: client rejects the snapshot major and retains the last supported one.

Metrics include commands by trust status, variants by platform/surface, missing-platform counts, merge/split decisions, search-index size, and orphan scenario references.

## Verification

- Golden fixtures cover same-name/same-semantic, same-name/different-semantic, renamed source, and one-platform-only commands.
- Compare Codex and Claude `maestro-next` and `team-coordinate` without losing invocation/tool differences.
- Assert every command has at least one evidence-backed variant and every variant resolves to a command.
- Assert search finds Chinese label, English name, alias, and exact invocation while preserving stable URLs.
- Regenerate all catalog UI data from snapshot IDs; no command metadata is manually embedded in components.

## Evidence

- Only 8 skill names overlap between 78 Codex and 45 Claude skill directories: `design-research.md:13-17`.
- Codex discovery/invocation contract: `maestro-flow/.codex/skills/maestro-next/SKILL.md:17-20,41-49,221-245`.
- Claude invocation contract: `maestro-flow/.claude/commands/maestro-next.md:14-17,40-50,227-233`.
- Codex `team-coordinate` is CSV-wave based: `maestro-flow/.codex/skills/team-coordinate/SKILL.md:2-10,118-161`.
- Claude `team-coordinate` uses dynamically generated team-worker roles: `maestro-flow/.claude/skills/team-coordinate/SKILL.md:2-9,41-61,108-139`.
- Existing Quick Start metadata is hand-authored in `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx:410-532`.

