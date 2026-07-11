# F-007 UX Analysis: Community Scenario Packages

[Back to UX index](analysis.md)

## UX Decision

The Plaza is a compatibility and trust discovery surface, not an unreviewed marketplace. Built-in and Community scenarios MUST remain visibly separate. Community ranking SHOULD prioritize compatibility, validation status, task fit, CLI support, revision currency, and author trust before popularity.

## Plaza Discovery

The Plaza opens with populated verified collections and search, never an empty graph editor. Filters SHOULD include:

- Task intent and project state.
- Codex, Claude command, and Claude skill support.
- Complexity, command count, depth, branches, and loops.
- Current, outdated, validated, or unverified status.
- Compatible Maestro revision.
- Author and license.

Each scenario row shows authority, validation state, compatible revision, supported CLI, bounded graph size, author, license, and last validation date. Built-in scenarios MUST NOT be mixed into community ranking without an authority label.

The [Node-RED Library](https://flows.nodered.org/) supports separation of nodes, flows, and collections. The [n8n workflow catalog](https://n8n.io/workflows/) supports task, role, category, creator, and technology facets. This product adapts those discovery patterns while replacing popularity-first ranking with compatibility and evidence.

## Import Journey

Import MUST use four explicit stages:

1. **Select** a file or paste a package URL.
2. **Preview** author, license, lineage, graph size, dependencies, requested assets, privacy findings, and revision range.
3. **Validate** schema, command IDs, CLI variants, graph reachability, loop bounds, links, private fields, license, and compatibility in quarantine.
4. **Confirm import** only after a final summary identifies warnings and blockers.

The user MUST be able to inspect the graph in read-only preview before import. Missing dependencies SHOULD link to the affected nodes and explain whether import is blocked or degraded. An invalid package MUST remain outside normal search and scenarios.

[ComfyUI workflow documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx) supports serializable graph data; its [template documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/interface/features/template.mdx) supports dependency checks before use; its [sharing documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/cloud/share-workflow.mdx) demonstrates the need to treat referenced assets and privacy explicitly.

## Validation and Trust

Validation MAY stream independent checks, but the import action MUST remain disabled until the final state is known. Diagnostics use:

- Blocking: cannot import.
- Warning: imports into isolated unverified state.
- Information: compatible and validated.

The UI MUST identify the exact package field, node, dependency, or source reference behind each diagnostic. “Validated” MUST include the validator version and Maestro revision. “Current” MUST NOT be inferred from validation alone.

## Fork and Versioning

Forking starts from an imported or built-in scenario detail, never a blank canvas in MVP. The fork editor MAY permit metadata edits and bounded branch changes, but MUST retain parent scenario ID, parent version, and a change summary. A diff preview SHOULD show nodes added, removed, replaced, and conditions changed before export or publication.

Promotion to Built-in is a separate maintainer workflow. It MUST NOT rewrite community authority or erase lineage.

## Interrupt and Mobile

Validation MUST be cancellable without partial import. Refresh or Back SHOULD restore the preview when the selected local file can safely remain in memory; otherwise the UI MUST clearly state that the file must be selected again.

On mobile, discovery rows remain full width, filters use a sheet, graph preview defaults to linear mode, and validation diagnostics group by stage. Confirmation actions MUST remain visible without covering the final diagnostic.

## Evidence and Handoff

- Guidance section 8.4 defines package fields, privacy exclusions, isolated validation, status labels, lineage, and ranking.
- F-001 supplies snapshot compatibility; F-004 supplies graph preview; F-005 supplies source trust; F-006 supplies locale packaging.
- Acceptance MUST cover valid round-trip, incompatible revision, unknown command, unsupported variant, private absolute path, undeclared asset, malicious link, missing license, cancelled validation, fork lineage, and mobile preview.
