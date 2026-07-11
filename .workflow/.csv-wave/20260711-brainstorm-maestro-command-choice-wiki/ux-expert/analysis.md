# UX Expert Analysis: Maestro Command Choice Wiki

## 1 Role Mandate

The UX mandate is to make the first defensible Maestro command the shortest path while preserving enough evidence to challenge it. The product MUST open as a populated decision console, MUST NOT require graph construction, and MUST support two speeds in one information architecture:

- Guided speed for users who know their task but not the Maestro vocabulary.
- Compact speed for users who already know a command, invocation, lifecycle stage, or scenario.

The UX layer MUST consume only a published normalized snapshot. It MUST distinguish recommendation uncertainty, source freshness, and translation status instead of compressing them into one generic trust badge. It MUST preserve CLI-specific invocation semantics, because the Codex and Claude surfaces are materially different.

Repository evidence anchors this mandate:

- maestro-flow/chains/_intent-map.json contains 50 intent patterns plus a singles/quick fallback, useful for candidate generation but not a complete questionnaire.
- maestro-flow/chains/_router.json routes by initialized state, roadmap state, latest artifact, review verdict, UAT status, and milestone completion.
- maestro-flow/.codex/skills/maestro-next/SKILL.md ranks intent plus lifecycle, removes ineligible candidates, validates Codex availability, and exposes alternatives.
- maestro-flow/.codex/skills/maestro/SKILL.md distinguishes narrow actions from broad lifecycle work and permits up to three boundary clarifications.
- maestro-flow/chains/quality-loop.json contains explicit decisions and bounded loops through max_visits, so branch and loop explanations are product data, not decorative graph behavior.
- maestro-flow/docs-site/prebuild.js and docs-site/src/client/pages/QuickStartPage.tsx show the coverage and drift risks of copied sources and hand-authored command metadata; they MUST remain reference evidence only.

External evidence informs the interaction shape:

- [NN/G Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) supports deferring advanced controls.
- [GOV.UK question pages](https://design-system.service.gov.uk/patterns/question-pages/) supports focused questions and short hints.
- [Node-RED Library](https://flows.nodered.org/) demonstrates that search and browse can remain first-class alongside flows and collections.
- [React Flow accessibility](https://reactflow.dev/learn/advanced-use/accessibility) documents keyboard focus, panning, and ARIA support.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) supplies the AA baseline.

## 2 Decision Digest

### 2.1 Decisions

| Feature | UX decision | Normative outcome |
|---|---|---|
| F-001 | Treat the latest published snapshot as the visible product baseline, with compact trust status and an inspectable build report. | The shell MUST keep the last valid snapshot usable when a newer build is blocked and MUST NOT render an empty catalog or graph as if it were valid. |
| F-002 | Make global search and compact command rows the expert fast path; use one detail model for search, scenarios, and diagnosis. | Search MUST accept Chinese intent terms, canonical names, aliases, and exact CLI invocations; result state SHOULD survive detail navigation. |
| F-003 | Start with task goal plus CLI, then ask only the next question that can change eligibility or ordering. | Diagnosis MUST use all five profile dimensions as explicit values or explicit unknowns, MUST ask at most two adaptive follow-up pages, and MUST fall back to comparison when certainty remains low. |
| F-004 | Enter every scenario through a curated scenario, diagnosis result, or command reverse-link, never an empty canvas. | Desktop MUST offer graph and linear views over identical data; mobile MUST default to linear steps and MAY expose an opt-in graph view. |
| F-005 | Separate recommendation confidence, source freshness, and translation status. | Every recommendation MUST explain why it won, what was excluded, what information is missing, and whether evidence is conflicted or stale. |
| F-006 | Keep Chinese as the explanatory layer while preserving technical tokens exactly. | Locale changes MUST preserve route and selection; stale translations MUST be labeled and SHOULD fall back to marked source content. |
| F-007 | Separate built-in and community authority, with compatibility-first discovery and a staged import preview. | Community packages MUST remain quarantined until validation completes and MUST NOT be ranked primarily by popularity. |
| F-008 | Present knowledge closure as an optional terminal decision outside the scenario topology. | The terminal surface MUST recommend spec-add, manage-learn, manage-harvest, or no action from observable signals and MUST allow skip. |

### 2.2 Interfaces

> **Cross-Role Resolution (G-004, S-002)**: A failed update MUST keep the last verified snapshot active, show its revision and age, explain rejection of the newer snapshot, preserve current task state, and expose diagnostics without empty states. Result explanation, comparison, scenario focus, Back-state restoration, and evidence drill-down MUST consume the same versioned `DecisionTrace`; UX copy MUST NOT invent reasons absent from it.

| Interface | UX input | UX output and preserved state |
|---|---|---|
| Snapshot -> shell | publication status, revision, coverage, blockers, warnings | Compact trust strip, last-updated label, trust drawer; selected snapshot ID MUST remain in diagnostic links. |
| Catalog -> diagnosis | command entities, variants, prerequisites, intent and lifecycle tags | Eligible candidate set, exclusion reasons, CLI availability; unsupported variants MUST NOT be offered as actionable. |
| Diagnosis -> scenario | primary command, alternatives, profile, confidence, missing inputs | Focused entry node, suggested path, alternative entry markers; profile and selected candidate MUST be retained. |
| Scenario -> command detail | scenario ID, node ID, branch choices, viewport, view mode | Side drawer or full detail route; Back MUST restore graph viewport, path, and branch state. |
| Command detail -> scenarios | reverse scenario references and entry positions | Scenario list ordered by compatibility and task fit; command filter state MUST survive. |
| Provenance -> all surfaces | field evidence, conflict, freshness, tombstone, parser diagnostics | Layered evidence drawer with human summary first and technical source records second. |
| Locale -> all surfaces | message key, protected tokens, review and stale status | Chinese explanation plus unchanged command syntax; language switch MUST preserve the same entity and state. |
| Community validator -> plaza | dependency, license, privacy, revision, graph diagnostics | Streaming validation report, actionable failures, safe preview, and explicit import confirmation. |

### 2.3 Cross-Cutting Positions

> **Cross-Role Resolution (C-001)**: The root route remains Diagnosis, but global Search and Scenarios MUST be visually, semantically, and keyboard-accessibly available as peer actions in the first viewport. Top-level navigation MUST NOT present them as subordinate funnel exits, and direct expert navigation MUST bypass diagnosis without loss of state.

| Position | UX contract |
|---|---|
| First viewport | The root route MUST land on Diagnosis and MUST also expose populated starter scenarios plus global command search. It MUST NOT display a blank graph. |
| Two speeds | Guided and Compact modes SHOULD alter disclosure and density, not vocabulary, routes, or authority. Any user MAY reach every detail from either mode. |
| Progressive decisions | The system SHOULD ask one discriminating question at a time and MUST stop asking once the recommendation is eligible, available, and sufficiently separated from alternatives. |
| State persistence | Profile, CLI, filters, comparison set, scenario branch choices, graph viewport, and scroll position MUST survive detail transitions and browser Back. |
| Trust language | Confidence MUST be expressed as calibrated bands with reasons, not a decorative percentage. Source conflict and stale translation MUST remain separate states. |
| Product boundary | The wiki MUST NOT execute Maestro commands. Primary actions SHOULD be Copy command, View scenario, Compare, and Inspect evidence. |
| Mobile | Mobile MUST use a stable bottom or compact top navigation, default scenario linearization, full-width comparison, and full-screen detail sheets. |
| Motion | Motion MAY clarify focus and path changes, MUST respect reduced motion, and MUST NOT shift controls or simulate token-by-token intelligence. |

### 2.4 Findings Summary

| Feature | Finding and decision | Detail |
|---|---|---|
| F-001 | Trust begins with a usable published snapshot, not a pipeline dashboard. Keep the last valid snapshot visible and place diagnostics one layer down. | [F-001 analysis](analysis-F-001-source-registry-snapshot-builder.md) |
| F-002 | Search is a primary route, not a fallback. Compact rows lead to one stable command detail with variant comparison and reverse scenario links. | [F-002 analysis](analysis-F-002-command-catalog-cli-variants.md) |
| F-003 | The shortest reliable flow is goal plus CLI, followed only when necessary by project state and then working style. Stop after two adaptive pages and compare when still uncertain. | [F-003 analysis](analysis-F-003-initial-command-diagnosis.md) |
| F-004 | A scenario is a curated answer space. Diagnosis focuses a suggested path; explicit decisions progressively reveal branches; mobile starts in linear mode. | [F-004 analysis](analysis-F-004-bounded-scenario-graph-explorer.md) |
| F-005 | Users need three distinct answers: how certain the recommendation is, how current the source is, and whether the translation is current. | [F-005 analysis](analysis-F-005-provenance-conflict-freshness.md) |
| F-006 | Chinese explanation and original command syntax belong in the same result. Search and accessibility metadata must support both languages without translating protected tokens. | [F-006 analysis](analysis-F-006-chinese-first-localization-pipeline.md) |
| F-007 | Community discovery should optimize for compatibility and trust. Import is preview -> validate -> confirm -> isolate, with interruption safe at every stage. | [F-007 analysis](analysis-F-007-community-scenario-packages.md) |
| F-008 | Closure recommendations are optional post-terminal choices, never hidden graph nodes. Ask what kind of knowledge remains and show the smallest suitable command. | [F-008 analysis](analysis-F-008-conditional-knowledge-closure.md) |

## 3 Interaction Design

### 3.1 Information Architecture

The application shell SHOULD use four stable primary destinations:

1. **诊断 / Diagnose** at /diagnose, also the root route.
2. **场景 / Scenarios** at /scenarios and /scenarios/:scenario_id.
3. **命令 / Commands** at /commands, /commands/:command_id, and /compare.
4. **分享 / Plaza** at /plaza plus isolated import and fork routes.

A global search control MUST remain reachable from every destination. Desktop SHOULD use a restrained navigation rail or compact top bar. Mobile SHOULD use four labeled navigation destinations and MUST keep search reachable without opening a graph.

The first viewport is a working surface, not a landing page:

- A natural-language goal input labeled “你现在想完成什么？”
- A Codex / Claude / 不确定 CLI segmented control.
- A visible “开始诊断” command.
- A populated “常见场景” row from the validated snapshot.
- A direct “搜索命令” entry with recent or common verified commands, never an empty result wall.

The core journey is:

    Goal + CLI
        -> ask project state only when it changes eligibility or ranking
        -> ask rigor and time only when atomic versus chain choice remains
        -> primary command + up to two alternatives
        -> suggested scenario path or command detail
        -> optional terminal closure

Guided mode SHOULD default to plain Chinese descriptions, progressive questions, and collapsed evidence. Compact mode SHOULD expose all five profile controls, keyboard-first search, denser result rows, variant comparison, and evidence summaries. Mode changes MUST NOT discard the current profile or navigate to a different object.

Stable URLs MUST carry entity identity and safe decision context without leaking private task text. Free text SHOULD remain in session storage; URL state SHOULD retain safe enum values and entity IDs.

### 3.2 Sigil/Input

Natural-language diagnosis input MUST require no command sigil. Exact search MAY accept a sigil and MUST interpret it by platform:

- Codex skill invocations retain the dollar sigil, such as $maestro-next.
- Claude command invocations retain the slash sigil, such as /maestro-next.
- Claude skills MUST be labeled as a distinct surface rather than being visually rewritten as a slash command.

The first pass contains only goal and CLI because those two values produce the largest candidate reduction without demanding Maestro knowledge. “不确定” is a legitimate CLI value and MUST lead to variant comparison rather than a forced guess.

The adaptive stop rule MUST be deterministic:

1. Rank candidates from goal, explicit CLI, and known profile values.
2. Ask project state when the user says “继续/下一步,” when a prerequisite gate changes eligibility, or when lifecycle state changes the top ordering.
3. Ask one working-style page containing rigor and time controls only when the remaining distinction is atomic action versus short chain versus formal orchestration.
4. Stop when the leading candidate has a verified variant, no blocking prerequisite, no blocking evidence conflict, and a validated margin over alternatives.
5. After at most two follow-up pages, show comparison with missing-information prompts instead of continuing the questionnaire.

All five profile dimensions MUST appear in an editable “诊断依据” summary. Unknown values MUST remain visible as unknown; the system MUST NOT silently invent project state. Expert users MAY expand all dimensions before submitting.

Project-state choices SHOULD translate repository fields into user language, for example “尚未初始化,” “已有分析，尚无计划,” “已有计划，待执行,” “已执行，待审查,” “质量检查未通过,” and “里程碑可收尾.” Raw fields from chains/_router.json MAY appear only in evidence detail.

### 3.3 Visual Choreography

The transition from diagnosis to result SHOULD preserve the input area as a compact summary band while replacing the question region with the recommendation. This prevents the user from losing the basis of the result.

The result order MUST be:

1. Primary command and invocation for the selected CLI.
2. “为什么推荐” with matched goal, lifecycle signal, and working-style fit.
3. Preconditions and expected output.
4. Confidence band and missing information.
5. Up to two alternatives with “why not first.”
6. Actions: Copy command, View scenario, Compare, Inspect evidence.

When the user opens a scenario, the graph MUST focus the primary command node and highlight only the suggested route. Alternative entry nodes remain marked but not visually dominant. Decision nodes SHOULD appear as short user-facing questions with no more than three choices. Changing a decision MUST immediately recompute the downstream path and SHOULD provide an Undo action rather than a modal.

On desktop, selecting a node SHOULD open a right-side detail drawer while preserving graph position. “Open full command” MAY navigate to the stable command detail route. Browser Back MUST restore the drawer, viewport, selected node, view mode, and branch choices. On mobile, scenarios MUST open as linear steps; node detail SHOULD use a full-screen sheet, and an opt-in graph view MAY use pan and zoom without enabling editing or node dragging.

Direct search uses compact command rows rather than a decorative card wall. Each row MUST keep stable dimensions and show command, short purpose, lifecycle position, CLI surfaces, and trust state. Comparison SHOULD use aligned rows for semantics, invocation, arguments, prerequisites, effects, availability, and evidence.

### 3.4 Streaming

The published snapshot makes diagnosis and search local and fast; the interface SHOULD NOT imitate an LLM token stream. Ranked results MUST appear atomically so candidates do not reorder while a user is comparing them.

Async work MAY expose meaningful stages:

- Snapshot load: manifest -> indexes -> ready.
- Diagnosis: profile validated -> variants filtered -> evidence checked -> ranked.
- Community import: unpacked -> privacy checked -> dependencies resolved -> graph validated -> compatibility decided.

A stage indicator SHOULD appear only when work lasts long enough to avoid flicker. Search results MAY update incrementally, but count announcements MUST be throttled. Import validation MAY stream individual diagnostics because they are independently actionable. All status changes MUST use a polite ARIA live region, and completed content MUST receive managed focus only when the user initiated the transition.

### 3.5 Confirmation

This product MUST NOT execute Maestro. The primary invocation action is “复制命令,” not “运行.” Copy requires no confirmation and SHOULD produce a non-blocking confirmation that includes the selected CLI.

Confirmation is reserved for stateful or trust-sensitive actions:

- Import a community package after dependency, privacy, license, and revision preview.
- Export a package when removable private fields were detected.
- Publish or replace a fork version.
- Leave an edited community draft with unsaved changes.

Branch choices, filters, locale switches, evidence expansion, and comparison changes MUST remain immediately reversible and MUST NOT trigger confirmation dialogs.

### 3.6 Interrupt

Every multi-step interaction MUST be safely interruptible:

- Escape closes the topmost drawer, sheet, menu, or dialog and returns focus to its trigger.
- Back returns to the previous route with filters, profile, scroll, graph viewport, and branch state restored.
- “取消验证” stops community validation without importing partial state.
- Changing an upstream branch choice MUST identify downstream choices that were cleared and SHOULD offer one-step Undo.
- Refreshing a diagnosis MUST preserve the previous result until the new result is complete.

Session recovery SHOULD use session storage for private task text and URL-safe state for shareable enums. The UI MUST NOT imply that cancelling a wiki action cancels or changes an external Maestro run.

### 3.7 Accessibility

The product MUST meet WCAG 2.2 AA. In particular, focus MUST remain visible and unobscured, color MUST NOT be the only state cue, controls MUST expose name, role, and value, and targets MUST meet the 24 CSS pixel minimum while primary touch controls SHOULD be at least 44 CSS pixels.

Graph accessibility requires both enhanced graph navigation and a complete equivalent:

- Graph nodes and relevant edges SHOULD be keyboard-focusable with automatic pan to focused content, consistent with [React Flow accessibility guidance](https://reactflow.dev/learn/advanced-use/accessibility).
- The linear scenario view MUST expose the same nodes, branch labels, loop limits, prerequisites, terminal status, and selected path.
- A screen-reader summary MUST announce scenario goal, current step, selected route length, unresolved decisions, and terminal status before the node list.
- Decision nodes MUST use native radio or button semantics, not clickable canvas text.
- Zooming to 200% and reflow at 320 CSS pixels MUST NOT hide actions or require two-dimensional page scrolling outside the optional graph canvas.

Chinese explanations SHOULD use appropriate lang attributes; English command names, invocations, paths, and arguments SHOULD use lang=en where useful. Protected technical tokens MUST remain pronounceable and copyable. Reduced-motion mode MUST remove path-drawing and drawer-slide motion while preserving focus and state changes.

## 4 File Index

| File | Headings and contents |
|---|---|
| [analysis.md](analysis.md) | Role Mandate; Decision Digest; Information Architecture; Sigil/Input; Visual Choreography; Streaming; Confirmation; Interrupt; Accessibility; File Index; Outstanding TODOs |
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | UX Decision; User Journey; States and Recovery; Trust Disclosure; Mobile and Accessibility; Evidence and Handoff |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | UX Decision; Search and Browse; Command Detail; Variant Comparison; Navigation and Mobile; Evidence and Handoff |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | UX Decision; Shortest Reliable Flow; Result Contract; Uncertainty; Novice and Expert Modes; Evidence and Handoff |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | UX Decision; Entry and Orientation; Progressive Branching; Graph-to-Detail; Mobile Linear View; Accessibility; Evidence and Handoff |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | UX Decision; Three Trust Dimensions; Evidence Drawer; Conflict and Stale States; Navigation and Accessibility; Evidence and Handoff |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | UX Decision; Language Layers; Search and Input; Drift and Fallback; Layout and Accessibility; Evidence and Handoff |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | UX Decision; Plaza Discovery; Import Journey; Validation and Trust; Fork and Versioning; Interrupt and Mobile; Evidence and Handoff |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | UX Decision; Terminal Interaction; Recommendation Rules; Confirmation and Skip; Uncertainty and Accessibility; Evidence and Handoff |

## 5 Outstanding TODOs

- Validate the two-follow-up diagnosis cap and stop threshold with a labeled recommendation corpus plus novice and expert usability sessions.
- Define the exact plain-language project-state taxonomy and map every value to _router.json evidence without exposing implementation jargon.
- Agree confidence-band labels and test whether users distinguish recommendation confidence, freshness, and translation status.
- Prototype graph-to-drawer restoration with browser Back and direct deep links before selecting a graph library.
- Test scenario comprehension at 375, 320, 768, and 1440 CSS pixel widths, including quality-loop bounded cycles.
- Define privacy-preserving analytics for diagnosis completion, comparison, evidence expansion, result changes, and abandoned imports.
- Establish content rules for Chinese technical prose, protected tokens, screen-reader language changes, and stale translation fallback.
- Confirm that community package validation can be cancelled atomically and that no partial import is visible.
