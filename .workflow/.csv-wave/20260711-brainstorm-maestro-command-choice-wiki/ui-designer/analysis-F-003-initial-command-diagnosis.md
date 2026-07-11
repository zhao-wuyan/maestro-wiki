# F-003 Initial Command Diagnosis

[Back to UI analysis](analysis.md) | Related: [F-002](analysis-F-002-command-catalog-cli-variants.md), [F-004](analysis-F-004-bounded-scenario-graph-explorer.md)

## UI Decision

Make diagnosis the novice-default workspace, using an adaptive form for the five explicit profile dimensions and a fixed result structure: one primary command, no more than two alternatives, visible exclusions, confidence, and evidence. The UI MUST NOT imitate a chat assistant or hide ranking inputs behind an opaque success message.

## Entry and Profile

The first viewport begins with `你现在想完成什么？`, a concise task-goal field with example intent chips that insert/edit text rather than replace it with a hidden category. A secondary row offers direct command search and built-in scenario access for users who already know their path.

Diagnosis dimensions:

| Dimension | Control | Disclosure rule |
|---|---|---|
| 任务目标 | Short text field/textarea + intent suggestions | Always visible; unmatched user text is retained. |
| 项目状态 | Single-select list with plain Chinese lifecycle labels | Asked when state changes eligibility or prerequisites. |
| 严谨度 | Segmented control: `快速`, `标准`, `正式`, `多角色` | Visible after goal; helper explains effect on chain length, not quality shortcuts. |
| 时间预算 | Segmented/menu: `几分钟`, `单次会话`, `多阶段` | Asked when candidate cost differs materially. |
| CLI 环境 | Segmented control: `Codex`, `Claude`, `不确定` | Always visible before recommendation; unknown triggers platform comparison. |

Completed groups collapse to a readable summary and remain directly editable. `查看全部条件` exposes all five groups. Progressive disclosure SHOULD reduce first-run burden, but every value affecting a result MUST remain inspectable after submission.

## Result Hierarchy

1. **Decision summary:** `首选命令` label, command name, one-sentence fit, confidence state (`高`, `有限`, `需要比较`), CLI, complexity, and evidence status.
2. **Why this fits:** Three concise reason rows tied to profile signals. Reasons appear before source provenance.
3. **Before you run it:** Prerequisites, expected output/effects, and platform invocation.
4. **Next path:** Open the bounded scenario focused at the selected command.
5. **Alternatives:** Up to two equal cards with the decisive difference and why they ranked lower.
6. **Excluded candidates:** Collapsed by default but visible, grouped by unsupported CLI, unmet prerequisite, mismatched lifecycle, time cost, or trust gate.

The selected recommendation uses an orange keyline and `首选` text, not an orange fill across the entire card. Teal communicates verified evidence and path continuity. Confidence MUST include label and icon; percentages MAY appear only if calibrated and explained.

## Low-Confidence and No-Match States

When top candidates are close, required profile fields are unknown, or evidence conflicts, the result changes to `需要比较` rather than showing a winner banner. It presents two or three equal candidates, names the missing discriminator, and offers a focused follow-up control such as `确认项目是否已有计划`. The UI MUST NOT auto-select after a timeout or use celebratory success language.

No eligible result states `目前没有可核验的匹配项`, lists hard exclusions, and offers filtered catalog search plus profile editing. The `singles/quick` fallback MAY appear as a low-confidence reference only when its prerequisites/CLI are verified; it MUST NOT be framed as universally best.

## Responsive and Interaction Contract

- Desktop: 4-column adaptive profile panel and 8-column result area; result remains empty-state content until submission.
- Tablet: profile above result or 5/7 split depending on available width; no fluid type scaling.
- Mobile: one column, 44px controls, result follows profile; a sticky submit button is allowed only above bottom navigation and safe-area inset.
- Hover helper text MUST also appear on focus and behind visible info buttons for touch.
- Keyboard focus follows dimensions, action, result summary, reasons, prerequisites, alternatives, exclusions, then evidence. On validation error, show a summary and link to each field rather than silently moving focus.
- Re-running diagnosis preserves the previous result until replacement is ready and labels it `上次结果`; this prevents a blank flash and false continuity.
- Reduced motion disables accordion height animation and any animated score/path transition.

## Acceptance Cues

- The five profile dimensions and all result-affecting values are visible and editable.
- Every result explains the selected candidate, alternatives, exclusions, prerequisites, CLI, confidence, and evidence.
- Ambiguous fixtures visibly enter comparison; no-match remains honest and useful.
- A touch user receives every explanation available to a hover user.
- Long Chinese input and command names do not shift action placement or obscure the evidence state.

## Evidence

- [Session guidance sections 1.2, 4.3, 4.6, 9.1, and F-003](../guidance-specification.md) defines the five dimensions and fixed result contract.
- [Design research: Preliminary Product Thesis](../design-research.md) supports diagnosis followed by a curated command-chain map and rejects the empty canvas.
- [DESIGN.md: Overview, Application Shell, Buttons, and Do/Don't](../../../impeccable/DESIGN.md) establishes the Decision Console, first-viewport task access, and evidence-on-demand.
- [Product Manager F-003](../product-manager/analysis-F-003-initial-command-diagnosis.md) identifies diagnosis as the core product moment and requires calibrated ambiguity.

