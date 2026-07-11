# F-008 Conditional Knowledge Closure

[Back to UI analysis](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-004](analysis-F-004-bounded-scenario-graph-explorer.md)

## UI Decision

Render task completion first and knowledge closure second. A terminal MAY recommend `manage-learn`, `spec-add`, `manage-harvest`, or no action based on typed signals, but it MUST remain dismissible and MUST NOT block or redefine scenario completion. Uncertainty defaults to no closure recommendation.

## Terminal Anatomy

1. **Completion state:** Explicit terminal label (`任务完成`, `已阻断`, or `可选闭环`) and what the scenario has achieved.
2. **Output summary:** Key produced artifacts or unresolved condition, using compact rows rather than nested cards.
3. **Optional closure band:** Heading `是否需要沉淀这次结果？`, triggering signal, recommended command, one-sentence persistence behavior, CLI availability, trust, and `查看依据`.
4. **Actions:** Secondary action to copy/open command detail, `暂不处理`, and optional `稍后查看`. There is no forced next button when the task is complete.

The closure band is an unframed tinted section within the terminal area, not a large upsell card. If multiple mutually exclusive options are justified, use radio rows with a clear `不沉淀` option and explain the difference; never present three equal promotional cards.

## Four Outcome Treatments

| Terminal signal | Recommendation | UI copy / confirmation |
|---|---|---|
| One reusable insight during active work | `manage-learn` | `记录一条可复用洞察` and explain append-only behavior. A small text preview MAY show what will be captured, but the wiki does not execute it. |
| Stable architecture constraint, convention, pattern, or quality rule | `spec-add` | `写入稳定规范` and require an explicit stability/category confirmation before presenting invocation as ready. |
| Multiple completed artifacts need extraction, deduplication, and routing | `manage-harvest` | `整理并路由多个产物` and show provenance, confidence, and dedup expectations. |
| Incomplete task, insufficient evidence, or no reusable knowledge | No recommendation | Show completion/blocker only. MAY offer `了解知识沉淀方式` as tertiary help, not a command tail. |

Every recommendation MUST state which observed terminal signal triggered it and link to an evidence-backed CLI variant. A missing variant or conflicted essential fact suppresses the decisive action and shows the reason.

## Interaction and States

- `暂不处理` closes/collapses the closure band while preserving `任务完成`; it does not count as an error or incomplete step.
- Users MAY reopen closure from the terminal detail or scenario history without rerunning diagnosis.
- When terminal signals change after a snapshot/policy update, a prior recommendation is labelled with its old snapshot and reevaluated before being shown as current.
- Hover MAY show a short command explanation, but the same content is available through a visible info/evidence action on touch and keyboard focus.
- Focus order is terminal heading, output summary, closure explanation, option rows/actions, evidence. No focus is moved automatically when the optional band appears.
- Reduced motion removes band expand/collapse animation and any path-to-terminal animation.
- Loading preserves the completed terminal and skeletons only the optional recommendation. Failure to evaluate closure MUST NOT erase or downgrade completion.

## Responsive Rules

Desktop may place output summary and closure band in a 5/7 split when content is short. At <=767px they stack in semantic order, with 44px radio/action targets. Command invocation uses a scrollable code row with a separate copy button. Long Chinese explanations wrap; action buttons may become full-width but MUST NOT cover bottom navigation or safe-area content.

The linear scenario view includes the same terminal and closure semantics as the graph view. Screen readers hear completion before the optional recommendation, and the no-recommendation outcome is explicit rather than an empty region.

## Acceptance Cues

- All four signal families render distinct, understandable outcomes.
- No closure action is universal or mandatory; dismissing it preserves completion.
- `spec-add`, `manage-learn`, and `manage-harvest` explain different persistence semantics and use evidence-backed CLI variants.
- Missing/conflicted data suppresses decisive invocation rather than guessing.
- Graph and linear terminal views remain semantically identical across desktop, touch, keyboard, and reduced-motion settings.

## Evidence

- [Session guidance sections 1.2, 2, 3, 4.3, 5, 9.3, and F-008](../guidance-specification.md) defines the four conditional outcomes and prohibits a universal tail.
- [Design research: Knowledge-closing commands](../design-research.md) distinguishes append-only insight capture, stable spec persistence, and multi-artifact harvest.
- [DESIGN.md: Graph Nodes, Buttons, Visual Language, and Motion](../../../impeccable/DESIGN.md) supports explicit terminal types, restrained decisive actions, and brief state motion.
- [Product Manager F-008](../product-manager/analysis-F-008-conditional-knowledge-closure.md) frames conservative no-action as the safe default under uncertainty.

