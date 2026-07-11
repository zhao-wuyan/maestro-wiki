# F-007 Community Scenario Packages

[Back to UI analysis](analysis.md) | Related: [F-004](analysis-F-004-bounded-scenario-graph-explorer.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## UI Decision

Design the sharing plaza as a compatibility-first catalog of versioned scenario packages. Task fit, supported CLI/revision, validation, author, license, and lineage MUST outrank likes/downloads. Import MUST preview privacy and dependencies before any package graph, link, or asset is activated, and community content MUST remain visually distinct from built-in scenarios.

## Plaza Information Architecture

| Region | Content / behavior |
|---|---|
| Search and filters | Task intent, project state, CLI, complexity, compatible Maestro revision, validation status, license, author, updated time. |
| Trust boundary | Tabs or explicit sections `内置场景` and `分享广场`; community packages never receive the built-in verified badge. |
| Listing | Scenario title, one-goal summary, author, license, CLI support, revision range, package version, validation state/revision, dependency count, updated time. |
| Sorting | Default: compatibility + validation + task match. Popularity MAY be a secondary selectable sort, never the default authority signal. |
| Actions | Preview, import, export/fork where applicable, copy package ID; actions remain visible through a trailing menu on touch. |

Desktop uses a dense list/table with optional compact scenario thumbnail generated from validated graph data. Mobile uses full-width rows; decorative previews are omitted before trust/compatibility metadata. Empty states distinguish no matching package, no compatible package, offline community index, and no local imports.

## Package Preview

Preview order MUST be:

1. **Compatibility:** Supported Maestro revision range, current snapshot, CLI availability, schema/package version, and incompatible dependencies.
2. **Validation and trust:** `unverified`, `validated`, `current`, `outdated`, or `rejected`, with validation revision/time and reason summary.
3. **Privacy and safety:** Absolute paths, repository identifiers, environment/session fields, undeclared assets, unsafe links, scripts, or other blocked fields.
4. **Scenario content:** Goal, node/branch counts, linear outline, terminal meaning, and bounded graph preview only after safe parsing.
5. **Authorship:** Author, license, source, package digest, parent lineage, and change summary.

The preview MUST NOT fetch or render remote assets/active links before validation. Unknown or unsafe URLs display as inert text. Rejected packages keep machine-readable reason codes and copyable details without entering active search or graph rendering.

## Import, Export, and Fork Flow

Import uses four explicit stages: `选择文件 -> 隐私与依赖预览 -> 隔离验证 -> 导入结果`. The stage indicator uses text + icon and exposes a semantic ordered list. Validation errors are grouped by schema, compatibility, CLI, privacy, license, graph bounds, and source evidence. Users MAY return to the previous stage without losing the selected file, but cannot bypass validation.

Export names package version/schema, supported revision range, CLI support, evidence refs, license, and graph summary. A checked exclusion list states that absolute paths, environment values, repository identifiers, session content, and undeclared assets are removed by default. Export completion provides a download/save action and digest; it does not auto-publish.

Fork preserves parent scenario ID/version, author/license requirements, and a structured diff summary. The UI SHOULD make lineage more prominent than popularity. Promotion to built-in is a separate maintainer workflow and MUST NOT be represented as a normal community status toggle.

## States and Accessibility

- Drag-and-drop is optional; a standard file picker with 44px target is primary on touch and keyboard.
- Hover previews MAY strengthen a row or show a short summary, but all actions and metadata are visible through tap/focus controls.
- Validation progress uses stage text and fixed-layout skeletons; reduced motion disables progress-bar interpolation and graph preview animation.
- The import dialog/sheet traps focus, restores it to the import trigger, and announces only stage completion or blocking errors.
- Offline/unavailable public service disables submit/live status actions while cached built-in and imported validated packages remain browsable.
- Community state is encoded with icon, label, compatibility text, and validation revision; color alone is insufficient.

## Responsive Acceptance

- Desktop can compare compatibility and validation across rows without opening every package.
- Mobile package preview becomes a single-column sheet with sticky close/import actions that do not cover content.
- Long author names, licenses, revisions, and package IDs wrap or truncate with accessible full values; no page-level horizontal scrolling.
- Graph preview is secondary to the linear outline on mobile and is never shown before validation.
- Invalid fixture details remain readable and copyable without rendering unsafe content.

## Evidence

- [Session guidance sections 1.2, 3, 5-6, 8.2, and F-007](../guidance-specification.md) requires versioning, privacy, validation, isolation, lineage, and authority separation.
- [Design research: ComfyUI sharing, Node-RED Library, and n8n Marketplace](../design-research.md) supports structured packages and compatibility/task-based discovery.
- [DESIGN.md: Application Shell, Cards, Drawers/Dialogs, and Do/Don't](../../../impeccable/DESIGN.md) requires task-focused hierarchy, restrained repeated items, and explicit state.
- [Product Manager F-007](../product-manager/analysis-F-007-community-scenario-packages.md) defers open sharing until trust and isolation controls are proven.

