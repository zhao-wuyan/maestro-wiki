# F-002 Command Catalog & CLI Variants

[Back to UI analysis](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## UI Decision

Use a dense catalog table/list for repeated lookup, a stable detail route for each command entity, and an explicit up-to-three-command comparison mode. Cards are reserved for selected/recommended commands and MUST NOT replace the catalog with a decorative grid. Common semantics and CLI-specific variants MUST be separate visual sections.

## Catalog Layout

| Region | Desktop | Mobile |
|---|---|---|
| Search | 40px search field with Chinese/English/alias/invocation matching and `Ctrl/Cmd+K` affordance in the shell. | Full-width search below the app bar; shortcut hint omitted. |
| CLI | Segmented control: `全部`, `Codex`, `Claude 命令`, `Claude Skill`. | Horizontally scrollable segmented control with 44px targets. |
| Filters | Left rail or popover: intent, lifecycle, complexity, prerequisites, scenario, trust/freshness. | Filter button opens full-height sheet; active count is text + numeral. |
| Results | 40-44px rows: selection, command, Chinese purpose, CLI availability, lifecycle, complexity, freshness. | Labelled rows with command/purpose first and a visible trailing menu. |
| Compare | Sticky tray above page footer, max three selections. | Compact selection bar opens attribute-first comparison. |

Rows MUST preserve column positions while data loads or selection changes. CLI absence is rendered as `Codex 不可用` / `Claude 未发现`, not a blank cell. Same-name semantic conflicts use a warning label and link to separate entities or observations.

## Command Card and Compare

A command card has a white surface, 1px border, 8px radius, 16px padding, and stable minimum height. It shows command name, one-line Chinese purpose, CLI support, lifecycle/complexity, and trust. Long names wrap to two lines; descriptions clamp to three lines and link to detail. No card contains another card.

Compare supports two or three commands. Desktop uses equal columns and attribute rows: purpose, invocation by CLI, prerequisites, expected output/effects, complexity, scenario membership, freshness, conflicts, and source revision. `仅看差异` is a toggle with text state. Mobile does not squeeze three cards side by side; it uses an attribute-first list and a candidate selector while preserving the same comparison data.

## Detail Information Architecture

1. **Header:** Command name, Chinese summary, CLI availability, trust badge, `加入比较`, and copy invocation when an active variant is known.
2. **Overview:** Common intent, lifecycle, prerequisites, effects, complexity, aliases, and related scenarios.
3. **CLI variants:** One section per Codex skill, Claude command, or Claude skill. Each shows exact invocation, arguments, constraints, availability, source revision, and copy action.
4. **Scenarios:** Built-in and community memberships remain separated; selecting a scenario preserves catalog filters in navigation state.
5. **Evidence:** Concise status summary with the shared evidence drawer for field-level observations.

Tabs MAY be used at narrow widths, but all sections require stable anchors/URLs so copied links can open the correct command and section. Invocation text MUST remain untranslated and copyable; long commands use a scrollable code row, not viewport-level horizontal overflow.

## States and Accessibility

- Empty search: `未找到符合条件的命令` plus actions to clear filters or return to diagnosis. It MUST NOT recommend `quick` as a confident default.
- Loading: fixed row/card skeletons; result count is announced only after completion.
- Error: distinguish snapshot load, search-index, and filter errors; retain the last verified result when possible.
- Keyboard: `/` or shell search shortcut focuses search; Arrow Up/Down traverse results; Space selects for compare; Enter opens detail; Escape closes menus/drawers.
- Hover: row actions MAY appear on fine pointers but are always available in the trailing menu on touch and keyboard focus.
- Focus: the entire row may be a link only if nested controls are avoided; otherwise use explicit title link plus separate selection/menu controls.
- Density: desktop MAY offer comfortable/compact; mobile stays comfortable with 44px targets.

## Acceptance Cues

- Users can filter by actual CLI surface and understand platform absence without opening details.
- Comparison exposes semantic and invocation differences for up to three commands on both desktop and mobile.
- The longest command name, Chinese description, and invocation do not resize controls or overlap status badges.
- Back navigation restores search text, filters, result position, comparison selection, and density preference.
- All trust and CLI states use text/icon semantics rather than color alone.

## Evidence

- [Session guidance sections 1.2, 4.2, 4.7, 9.2, and F-002](../guidance-specification.md) requires search, filtering, stable detail, comparison, and separate variants.
- [Design research: CLI inventory and reliability](../design-research.md) documents low cross-CLI overlap and incomplete docs-site coverage.
- [DESIGN.md: Command Cards, Inputs, Application Shell, and Typography](../../../impeccable/DESIGN.md) defines restrained cards, exact command typography, and stable controls.
- [Product Manager F-002](../product-manager/analysis-F-002-command-catalog-cli-variants.md) establishes the catalog as the frequent-user fast path.

