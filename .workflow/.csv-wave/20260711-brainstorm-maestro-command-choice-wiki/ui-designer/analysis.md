# UI Designer Analysis: Maestro Command-Choice Wiki

## 1 Role Mandate

Define a restrained, work-focused, Chinese-first interface system for an independent Maestro command decision product. The UI MUST help a novice reach one evidence-backed first command, while letting a frequent operator search, compare, inspect CLI variants, and open a bounded scenario without repeating diagnosis. It MUST NOT inherit the information architecture or visual assumptions of `maestro-flow/docs-site`.

The role covers diagnosis, bounded graph and linear views, command catalog/cards, comparison, command and provenance details, snapshot trust, localization states, the sharing plaza, and conditional knowledge closure. The design MUST expose uncertainty and source freshness at the point of choice, SHOULD keep full provenance one disclosure layer deeper, MAY use denser layouts for expert workflows, and SHOULD NOT turn metadata into a decorative card wall.

The visual baseline is the approved **Flat Functional / The Decision Console** direction in [DESIGN.md][E3]: teal carries navigation, continuity, and trust; orange carries decisive actions and the selected recommendation; surfaces are flat, bordered, and quiet. [PRODUCT.md][E4] fixes the audience, brand personality, anti-references, and WCAG 2.2 AA baseline. The session guidance and research remain normative for product behavior and source reliability.

### Evidence Basis

- [E1] [Session guidance](../guidance-specification.md), especially sections 4.7, 5, 7-10 and feature decomposition.
- [E2] [Design research](../design-research.md), including the pinned revision, CLI asymmetry, source reliability, graph bounds, and external sharing patterns.
- [E3] [DESIGN.md](../../../impeccable/DESIGN.md), the approved design system and visual direction.
- [E4] [PRODUCT.md](../../../impeccable/PRODUCT.md), product register, users, purpose, principles, and anti-references.
- [E5] [Product Manager analysis](../product-manager/analysis.md), feature priority, two-speed product shape, and trust-before-breadth release order.

## 2 Decision Digest

### Decisions

> **Cross-Role Resolution (G-002)**: Confidence, evidence status, freshness and translation status, authority tier, and release severity MUST be presented as distinct concepts. Components MAY be reused, but states with different remediation or release consequences MUST NOT collapse into one badge.

| Feature | UI decision | Required behavior | Primary surface |
|---|---|---|---|
| F-001 | Separate normal-user snapshot identity from maintainer build diagnostics. | Every page MUST show a compact data revision/trust control; detailed discovery, parser, coverage, and deterministic-build status MUST live on a dedicated snapshot page or drawer. | Utility bar + Snapshot details |
| F-002 | Use a dense catalog table/list as the default and reserve cards for recommendations, saved items, scenarios, and comparison. | CLI MUST be a segmented control; details MUST split common meaning from Codex/Claude variants; compare MUST support up to three commands without nested cards. | Catalog, compare, command detail |
| F-003 | Make diagnosis an adaptive five-dimension form with a fixed result shape. | Results MUST show one primary command and at most two alternatives, with reasons, prerequisites, exclusions, CLI, output, confidence, and evidence state. Low confidence MUST enter comparison. | Diagnosis workspace |
| F-004 | Render curated graphs as a read-first explanation with a linear peer view. | Nodes MUST have stable dimensions; edge conditions and loop limits MUST remain visible; mobile MUST default to the linear view and MAY opt into the graph. | Scenario explorer |
| F-005 | Standardize one trust vocabulary and one evidence drawer across all surfaces. | `verified`, `conflicted`, `stale`, `missing`, and `community-unverified` MUST use text + icon + color; affected facts MUST deep-link to field-level evidence. | Status badges + evidence drawer |
| F-006 | Author the product in `zh-CN` while preserving technical strings exactly. | Commands, invocation syntax, paths, arguments, schema keys, and hashes MUST NOT be translated; stale translations MUST fall back to clearly labelled source text. | All surfaces + locale status |
| F-007 | Make the sharing plaza a compatibility-first work surface, not a popularity marketplace. | Listings MUST prioritize task fit, CLI, validation, supported revision, author, and license; import MUST preview dependencies/privacy before isolated validation. | Plaza, package preview/import |
| F-008 | Present closure as an optional terminal recommendation, never as a required tail. | The terminal MUST preserve task-complete state whether the user selects `manage-learn`, `spec-add`, `manage-harvest`, or no action. | Scenario terminal band |

### Interfaces

> **Cross-Role Resolution (S-004)**: Validated community content SHOULD reuse graph, linear, terminal, and evidence components, while visible authority and compatibility treatment MUST remain bound to package provenance so reuse cannot imply built-in authority.

| Producer | UI consumer | Interface contract | UI consequence |
|---|---|---|---|
| F-001 snapshot manifest | Shell, catalog, diagnosis, graph, evidence | Snapshot hash, source revision, parser/policy versions, coverage, warning summary | A stable data-version control is visible globally; the UI MUST NOT mix shards or states from different snapshots. |
| F-002 command entity / CLI variants | Diagnosis, graph nodes, closure | Stable command ID, common meaning, variant availability, invocation, arguments, constraints | One canonical detail URL; platform absence is explicit rather than rendered as a broken or blank variant. |
| F-003 recommendation trace | Result, comparison, scenario focus | Primary, alternatives, exclusions, score reasons, confidence state, snapshot/policy IDs | Result cards and compare rows can explain both inclusion and exclusion without inventing certainty. |
| F-004 scenario graph | Graph and linear views | Same typed nodes, edges, conditions, terminals, max visits, CLI support | Graph and linear views MUST preserve identical semantics and selected-node state. |
| F-005 resolved field / trust assessment | Badges, inline notices, evidence drawer | Status, selected observation, all observations, resolution rule, revision/path/hash | Every trust indicator opens the same evidence model; labels remain consistent across features. |
| F-006 locale message | Labels, search, summaries, stale fallback | Message key, value, source hash/revision, review status | Translation status appears next to content only when it changes trust; search indexes Chinese, English, aliases, and invocation. |
| F-007 package validation | Plaza listing, preview, import | Trust tier, compatibility, dependency report, privacy/license findings, lineage | Unvalidated content stays visually and technically separated from built-in content. |
| F-008 closure evaluation | Terminal node and detail | Terminal signal, eligible command, explanation, alternatives, no-recommendation reason | Completion is primary; knowledge capture is secondary, dismissible, and evidence-linked. |

### Cross-Cutting Positions

> **Cross-Role Resolution (C-001)**: The desktop and mobile shell MUST select Diagnosis as the default workspace while keeping Diagnosis, Scenarios, Commands, and Plaza at the same navigation hierarchy. The diagnosis first viewport MUST include compact Search and built-in Scenario entry, with direct routes and shortcuts for frequent users.

| Position | Normative UI stance | Concrete rule |
|---|---|---|
| Chinese-first clarity | Chinese explanation is primary; technical tokens remain source-accurate. | Use Inter with Chinese system fallbacks for UI and JetBrains Mono/Cascadia Code for commands; never transliterate invocation syntax. |
| Two speeds | Diagnosis and direct search are peers. | Desktop shell exposes Diagnosis, Scenarios, Commands, and Plaza; the diagnosis page also exposes compact command search and scenario entry in its first viewport. |
| Restrained density | Information density is earned by repeated work. | Catalog and build diagnostics use 40-44px rows; recommendation and scenario cards use 16px padding; page sections remain unframed. |
| Honest trust | Status is part of content, not decoration. | Pair every state with icon + Chinese label; never use a green/orange/red dot alone. |
| Touch parity | Hover is an enhancement only. | Anything shown on hover MUST also be reachable by tap/click, keyboard focus, or a visible info/action control; coarse pointers receive 44px targets. |
| Bounded graphs | Legibility outranks canvas freedom. | Read-only layout, no node creation or handles, persistent edge labels, stable node sizes, precomputed routing, and immediate linear fallback. |
| Responsive structure | Layout changes at defined breakpoints; type does not fluidly scale. | Collapse navigation and columns; do not scale fonts with viewport width or allow fixed toolbars to cover content. |
| Accessible focus | Keyboard position is always visible and logical. | Use a 2px effective `#0F766E` focus ring with offset; drawers trap focus, restore it on close, and expose semantic headings. |
| Reduced motion | Motion communicates state and remains optional. | Under `prefers-reduced-motion`, remove graph travel, drawer slide, skeleton shimmer, and animated edge emphasis; preserve instant state changes. |

### Findings Summary

| Feature | Evidence finding | UI implication / decision |
|---|---|---|
| F-001 | The pinned snapshot spans six source families and the existing inventory is stale [E1][E2]. | Global snapshot identity MUST be inspectable, while detailed build health is kept out of the main chooser flow. |
| F-002 | Codex and Claude surfaces are highly asymmetric, with only eight shared skill names [E2]. | CLI availability MUST be a first-class filter and compare row, not a small decorative badge. |
| F-003 | Fifty intent patterns and a `singles/quick` fallback are evidence, not a complete diagnosis model [E1][E2]. | Diagnosis MUST show profile inputs, exclusions, and low-confidence comparison rather than presenting router output as certainty. |
| F-004 | Current sources include typed decisions and bounded loops, while external graph tools allow much broader canvases [E2]. | The explorer MUST remain read-first, bounded, and paired with a linear representation. |
| F-005 | Field sources can conflict and freshness may differ by observation [E1][E2]. | Status belongs beside the affected fact; complete provenance opens in one consistent drawer. |
| F-006 | Translation source/block hashes are a proven stale-detection pattern [E2]. | Stale Chinese copy MUST be labelled and replaced or accompanied by the current source text, never shown as current. |
| F-007 | Shared graph packages can reveal dependencies, assets, private paths, and incompatible revisions [E1][E2]. | Package preview MUST precede rendering/import, with privacy and compatibility findings above community metadata. |
| F-008 | `spec-add`, `manage-learn`, and `manage-harvest` persist different knowledge shapes [E1][E2]. | The terminal MUST explain the triggering signal and MAY offer no closure action; it MUST NOT append a universal harvest card. |

## 3 Design Tokens, Component States, Visual Language, Animation

### 3.1 Design Tokens

Tokens extend, but do not replace, [DESIGN.md][E3]. The approved colors `#0D9488` and `#EA580C` remain brand anchors. White text on those two base colors measures about 3.74:1 and 3.56:1 respectively, so normal-size text-bearing filled controls MUST use the darker accessible derivatives below to meet WCAG AA. The base colors MAY remain on non-text indicators, borders, large display marks, and light selected surfaces.

| Token group | Token / value | Use |
|---|---|---|
| Canvas | `--bg-app: #F8FAFC`; `--bg-surface: #FFFFFF`; `--bg-muted: #E8F1F4`; `--bg-selected: #F0FDFA` | Stable flat layers; no gradient, glass, or decorative texture. |
| Text | `--text-primary: #134E4A`; `--text-secondary: #3F5F5C`; `--text-muted: #64748B`; `--text-inverse: #FFFFFF` | Primary copy retains strong contrast; secondary text MUST still meet 4.5:1. |
| Teal | `--teal-base: #0D9488`; `--teal-action: #0F766E`; `--teal-soft: #CCFBF1` | Base for continuity/selection; action for filled controls and text links requiring AA; soft for selected rows. |
| Orange | `--orange-base: #EA580C`; `--orange-action: #C2410C`; `--orange-soft: #FFEDD5` | Base for selected recommendation keylines/icons; action for filled decisive controls; soft for recommendation background. |
| Semantic | `--error: #DC2626`; `--warning: #B45309`; `--success: #0F766E`; `--info: #0369A1` | Always paired with icon and state label. White on error is about 4.83:1; warning is normally rendered as dark text/icon on a light amber surface. |
| Border | `--border: #B8D7D3`; `--border-strong: #7FAEA8`; `--focus: #0F766E` | 1px structure; 2px effective focus ring with 2px offset. |
| Typography | UI: `Inter, "Segoe UI", "Microsoft YaHei UI", system-ui, sans-serif`; code: `"JetBrains Mono", "Cascadia Code", Consolas, monospace` | Fixed context sizes: 28px page, 20px section, 16px panel/body, 14px compact UI/code, 13px labels. Letter spacing is `0`. |
| Spacing | `4, 8, 12, 16, 24, 32px` | 8px rhythm with 12px for dense internal gaps. Do not use viewport-scaled spacing. |
| Radius | `4px` compact/badges; `6px` controls; `8px` cards, drawers, dialogs | Cards MUST NOT exceed 8px unless a future system revision explicitly changes the contract. |
| Control size | 36-40px desktop; 44px minimum coarse-pointer target | Icon controls use 36px visual buttons with a 44px hit area on touch. |
| Density | Catalog/build rows 44px comfortable, 40px compact; cards 16px padding; panel gaps 16-24px | A user preference MAY switch comfortable/compact on desktop; mobile stays comfortable. |
| Graph nodes | Command `240 x 104px`; decision `200 x 88px`; terminal `200 x 80px`; 16px ports/anchors hidden in read-only mode | Stable dimensions prevent layout shift. Long descriptions live in details; command names wrap to two lines. |
| Elevation | Resting `none`; menus `0 1px 2px rgba(15,23,42,.08)`; drawers `0 6px 18px rgba(15,23,42,.12)`; dialogs `0 12px 32px rgba(15,23,42,.16)` | Borders establish hierarchy. Shadows are reserved for transient layers. |

### 3.2 Component States

| Component | Default / hover | Focus / active / selected | Disabled / loading / error | Touch and no-hover equivalent |
|---|---|---|---|---|
| Button | Stable fill or border; pointer hover changes color only, never scale or position. | Visible focus ring; active darkens by one token step; selected uses `aria-pressed`. | Disabled keeps label legible and removes pointer action; loading preserves width and adds inline progress label; error is explained near the action. | Tap uses the active state; icon buttons have visible tooltip on focus and accessible name; no command depends on hover text. |
| Segmented control | Equal-height options, border-defined group. | Selected option has icon/check + text weight + selected surface, not color alone. | Unsupported CLI option remains visible with “不可用” and explanation rather than disappearing. | Each segment is at least 44px high and directly tappable. |
| Diagnosis field group | Label, short helper, selected value summary. | Keyboard focus enters radio/checkbox/select controls in reading order; completed group shows text summary + check icon. | Loading uses local skeleton; invalid state names the missing/contradictory input and moves focus only on submit. | Progressive sections open by tap; collapsed summaries have `aria-expanded` and a chevron. |
| Catalog row / command card | Row/card shows name, purpose, CLI, lifecycle, complexity, trust. Hover may reveal row actions without moving content. | Focus outlines the whole interactive target; selection adds checkbox/check icon and soft surface; open action remains explicit. | Missing platform shows labelled absence; stale/conflict status remains operable; skeletons retain row dimensions. | Row actions are always visible in an overflow menu or trailing button on coarse pointers. |
| Graph node | Persistent label, icon, CLI text, complexity, trust; hover may strengthen border and preview outgoing path. | Focus/selection uses 2px ring plus “当前节点”; Enter opens detail; arrow keys move by graph order. | Invalid graphs never render as normal; unavailable variants are labelled in-node; loading uses fixed node skeletons. | Tap selects; a visible details icon or second explicit tap opens the drawer. Edge conditions never appear only on hover. |
| Trust badge | Icon + short Chinese label. Hover may show a one-line summary. | Badge is a button when evidence exists; focus ring and `aria-label` include status and field. | Missing evidence uses `缺失` and blocks built-in publication; no silent neutral state. | Tap opens the same summary/drawer; minimum hit area surrounds the compact badge. |
| Evidence drawer | Right-side desktop drawer preserves page context. | Focus enters heading, then selected value, resolution, observations, source actions; Escape closes and restores trigger focus. | Load failure keeps the affected status visible and offers retry; conflicting observations remain readable. | At <=767px it becomes a full-height sheet/page with sticky close and section navigation. |
| Compare tray | Sticky but non-overlapping summary of 2-3 selected commands. | Removing/reordering is keyboard-operable; differences toggle has pressed state. | Full tray explains the three-item limit; loading preserves columns. | Mobile switches to attribute-first rows plus a candidate selector; it does not force a three-column horizontal viewport. |
| Package import | Drop zone plus file picker and privacy note. | Focus and drag-active states use border + icon + text. | Parsing/validation stages show step-specific status; rejected files never render active links or assets. | File picker is the primary touch path; drag-and-drop is optional enhancement. |

Global empty states MUST teach the next available action in one sentence and one command. Global errors MUST identify whether the problem is data, compatibility, validation, or network state. Skeletons SHOULD match final geometry; indefinite center-page spinners SHOULD NOT be used.

### 3.3 Visual Language

- **Shell:** 56px utility bar, 208px desktop navigation rail, and an unframed main work area. The four primary modes are `诊断`, `场景`, `命令`, and `分享`. The utility bar contains global search, current CLI, snapshot trust/revision, and compact settings. At <=1023px the rail collapses to icons; at <=767px navigation becomes a four-item bottom bar with a compact top app bar.
- **First viewport:** The diagnosis screen begins with the actual task-goal input, not a hero. A compact expert command search and recent/built-in scenario entry sit in the same first viewport as secondary utilities, satisfying the three direct-entry requirement without a marketing composition [E1][E3].
- **Surfaces:** Page sections are full-width bands or unframed grids. Cards are used only for repeated commands/scenarios, recommendation candidates, and packages. A card MUST NOT contain another card.
- **Commands:** Names and invocations use monospace; descriptions, labels, evidence, and Chinese explanations use the UI font. Long command names wrap to two lines in nodes/cards; full invocations remain copyable in a horizontally scrollable code row rather than being broken into misleading tokens.
- **Icons:** Use Lucide icons for search, filter, compare, copy, external source, warning, freshness, graph controls, import/export, and close. Unfamiliar icons MUST have tooltips on hover/focus and accessible names.
- **Status:** Trust is encoded with icon shape, Chinese text, and color. CLI is encoded with text (`Codex`, `Claude Command`, `Claude Skill`) and optional platform icon; color alone MUST NOT identify a CLI.
- **Decisive hierarchy:** Orange marks the selected recommendation and primary commands such as “生成建议”, “加入比较”, or confirmed import. Teal marks navigation, verified continuity, focus, and selected filters. Neither color is used as ambient decoration.
- **Sharing plaza:** Listings read like a work catalog: title, goal, compatible CLI/revision, validation state, author, license, and update time. Likes/downloads MAY appear as tertiary metadata but MUST NOT determine default ranking or visual prominence.

### 3.4 Animation

| Motion | Standard behavior | Reduced-motion behavior |
|---|---|---|
| Control feedback | 120-150ms color/border/opacity transition. | Instant state change; focus ring remains. |
| Drawer / sheet | 180-200ms translate + opacity, no background zoom. | Instant open/close with optional 80ms opacity only. |
| Diagnosis disclosure | 160ms height/opacity only when geometry is known; preserve scroll anchor. | Instant reveal; no animated height. |
| Graph focus | 180ms viewport pan to selected node; selected path changes stroke/weight. | Instant focus jump; no animated pan or travelling edge effects. |
| Loading | Static skeleton or subtle 1.2s shimmer. | Static skeleton; shimmer disabled. |
| Success/error | Inline icon and message fade, no bounce, confetti, or page choreography. | Instant message. |

Animation MUST communicate state, MUST NOT delay repeated work, and MUST NOT animate layout in a way that moves controls under the pointer. Animated dashed edges, pulsing nodes, automatic graph tours, and orchestrated page-load sequences are prohibited.

## 4 Surface Specifications

### 4.1 Diagnosis

Desktop uses a 12-column work grid: a 4-column adaptive profile panel and an 8-column result area. Before submission, the result area explains what information is still needed without showing fake recommendations. On mobile, profile groups and result are one column; the submit action may be sticky only when it does not cover content or the bottom navigation.

The five dimensions are `任务目标`, `项目状态`, `严谨度`, `时间预算`, and `CLI 环境`. Task goal is always first. The system SHOULD reveal later questions only when they can change eligibility or ranking; users MAY expand “全部条件” to inspect/edit the entire profile. Results use one orange-keylined primary recommendation and up to two equal-sized alternatives. Reasons and prerequisites appear before the evidence drawer trigger.

### 4.2 Catalog, Cards, Comparison, and Details

The desktop catalog is a dense table with sticky header, filter rail, CLI segmented control, stable URL, and selection checkboxes. The 768-1023px layout moves filters into a persistent toolbar/drawer. Mobile uses full-width rows with a trailing action menu. Recommendation cards and compare candidates retain equal dimensions; the general catalog MUST NOT become a wall of decorative cards.

Command detail uses tabs or anchored sections: `概览`, `CLI 变体`, `所属场景`, `证据`. Common semantics appear once. Each CLI variant shows exact invocation, argument hint, constraints, availability, source status, and copy action. Evidence opens in the shared drawer so navigation/filter/diagnosis context is preserved.

### 4.3 Bounded Scenario Graph

The toolbar contains a `图 / 步骤` segmented control, fit-to-view, zoom controls, and current CLI. There is no add-node control, minimap by default, draggable handle, or blank-canvas onboarding. The graph uses a precomputed left-to-right layout on desktop, with no more than 12 command nodes, depth 6, or 3 outgoing decision edges per the guidance [E1].

Command nodes show name, CLI, complexity, and trust; decision nodes use a diamond icon plus a question; terminal nodes use distinct `完成`, `阻断`, or `可选闭环` labels. Edge conditions are short persistent labels in bordered capsules placed outside node bounds. Loop edges are dashed and explicitly say `最多 N 次`. The selected recommendation uses an orange keyline and `首选` label; the primary path uses teal plus a solid stroke; alternatives use different dash patterns and text labels.

Keyboard users enter the graph at the current/entry node, move in semantic graph order with arrow keys, press Enter for details, and switch to the linear view without losing position. At <=767px, the linear view is default and renders numbered steps, branch groups, and loop limits from the same graph record. Graph view MAY remain available as an opt-in pan/zoom surface.

### 4.4 Provenance and Trust

Inline status labels remain concise: `已验证`, `有冲突`, `已过期`, `缺失`, `社区未验证`. The evidence drawer shows selected value and why it won first, then source revision, repository-relative path, line range, content hash, parser version/time, all observations, and conflict resolution. Maintainer-only release blockers use a persistent banner on snapshot/build pages; they MUST NOT look like a user action failure.

### 4.5 Sharing Plaza

The plaza opens as a searchable list/table with filters for task, project state, CLI, complexity, compatibility, validation, license, and author. Built-in scenarios and community packages are visually separated and cannot share the same verified badge. Package preview exposes dependencies, supported Maestro revision range, CLI support, lineage, license, privacy exclusions, and validation results before import.

Import follows four visible stages: `选择文件 -> 隐私与依赖预览 -> 隔离验证 -> 导入结果`. Rejection reasons are specific and copyable. Export shows exactly which local fields/assets are excluded. Fork history uses parent ID/version and a compact diff summary rather than popularity framing.

## 5 Responsive, Focus, and Legibility Contract

| Viewport | Structure | Key behavior |
|---|---|---|
| 1440px+ | 208px rail + max 1280px work area; diagnosis 4/8 columns; details drawer 440px | Comfortable or compact density; graph and linear views both available; compare up to three equal columns. |
| 1024-1439px | Collapsed 64px rail; main panels use 12-column grid; drawer 400px | Filters move to toolbar/drawer; graph node dimensions remain stable; no text scaling. |
| 768-1023px | Top app bar + compact nav; mostly 8-column/two-panel layouts | Compare becomes attribute-first; evidence may use 75vw drawer; diagnosis stacks profile above results when needed. |
| 375-767px | One column, top app bar, four-item bottom navigation | 44px targets; scenario defaults to linear; evidence/import become full-height sheets; tables become labelled rows; no hover dependency. |

- Main content MUST remain readable at 200% browser zoom and 320 CSS px effective width without overlap.
- Text MUST wrap within cards, nodes, tabs, and buttons. Technical invocation rows MAY scroll horizontally, but page-level horizontal scrolling MUST NOT occur.
- Focus order follows visual order. Sticky headers, bottom navigation, and trays MUST NOT obscure the focused element; use `scroll-padding`/`scroll-margin` equal to sticky chrome.
- Graph edges MUST maintain at least 3:1 contrast against the canvas and use arrowheads plus labels. Selected/focused nodes MUST have a non-color outline and state text.
- Touch gestures are optional accelerators only. Pinch zoom MAY work in graph view, but visible zoom/fit buttons and the linear view MUST provide complete alternatives.
- Screen-reader graph access MUST expose the scenario as a heading, entry summary, ordered node/decision structure, branch labels, loop bounds, and terminal meaning. The visual canvas MAY be hidden from virtual cursor navigation when the equivalent linear structure is present.

## 6 File Index

| File | Purpose |
|---|---|
| [analysis.md](analysis.md) | Role mandate, feature decisions, design tokens, states, visual language, animation, surface and responsive contracts |
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | Snapshot identity, build diagnostics, coverage, and trust display |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | Catalog, command cards, compare, CLI variants, and detail layout |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | Adaptive profile input, recommendation result, exclusions, and low-confidence states |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | Bounded graph, linear parity, node/edge states, and graph accessibility |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | Status vocabulary, field evidence, conflict comparison, stale and tombstone states |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | Chinese-first typography, mixed-language strings, stale fallback, and locale status |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | Compatibility-first plaza, package preview, import, export, and lineage |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | Optional terminal recommendations and four closure outcomes |

## 7 Outstanding TODOs

| TODO | Owner(s) | Needed before |
|---|---|---|
| Confirm the production Chinese glyph fallback and test whether Inter is self-hosted or system-resolved. | UI Designer + System Architect | Typography implementation |
| Validate the darker `#0F766E` teal and `#C2410C` orange action tokens against all control sizes and states; update DESIGN.md through its owning workflow if approved. | UI Designer + Visual Accessibility | Token implementation |
| Calibrate compact/comfortable row density using real command names, the longest Chinese labels, and three-platform variant rows. | UI Designer + UX Expert | F-002 implementation |
| Confirm total graph-node budget, permitted `max_visits`, edge-label collision threshold, and precomputed layout strategy beyond the agreed 12/6/3 limits. | UX Expert + System Architect + Test Strategist | F-004 implementation |
| Define the exact icon-to-status mapping and Chinese status copy in a shared component contract. | UI Designer + Localization owner | F-005/F-006 implementation |
| Decide whether mobile graph view ships in MVP or remains an opt-in experimental view; linear parity is mandatory either way. | Product Owner + UX Expert + UI Designer | F-004 scope lock |
| Specify package size, dependency count, safe URL, asset preview, and privacy finding limits so import states can be finalized. | System Architect + Security/Test owners + UI Designer | F-007 implementation |
| Run rendered acceptance at 375, 768, 1024, and 1440px, 200% zoom, keyboard-only, touch emulation, and reduced motion using the longest command/Chinese fixtures. | UI Designer + Test Strategist | Integrated release |

[E1]: ../guidance-specification.md
[E2]: ../design-research.md
[E3]: ../../../impeccable/DESIGN.md
[E4]: ../../../impeccable/PRODUCT.md
[E5]: ../product-manager/analysis.md
