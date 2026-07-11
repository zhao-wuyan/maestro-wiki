# F-008 UX Analysis: Conditional Knowledge Closure

[Back to UX index](analysis.md)

## UX Decision

Knowledge closure is an optional post-terminal decision, not a mandatory command node. A scenario terminal MUST first explain that the working chain is complete, blocked, or paused. Only then MAY it ask whether reusable knowledge remains.

## Terminal Interaction

The terminal surface uses this order:

1. Terminal meaning and evidence of completion.
2. Outputs produced by the scenario.
3. Optional prompt: “这次工作有什么值得保留？”
4. Zero, one, or at most two closure recommendations.
5. “暂不沉淀” as a normal choice.

The closure panel MUST NOT alter scenario completion state or path length. It SHOULD remain visually separate from the terminal node so users do not infer that closure is required for success.

## Recommendation Rules

| Signal | Recommendation | UX explanation |
|---|---|---|
| One reusable insight captured during active work | manage-learn | “追加一条可复用洞察，不改写现有记录.” |
| Stable architecture constraint, convention, pattern, decision, or quality rule | spec-add | “写入分类规范；复制前确认类别和稳定性.” |
| Multiple completed artifacts need extraction, deduplication, and routing | manage-harvest | “先预览提取结果，再按置信度和目标存储路由.” |
| No reusable knowledge, incomplete work, or weak evidence | No recommendation | “当前不需要知识闭环，可稍后处理.” |

Repository sources support these distinctions:

- .codex/skills/manage-learn/SKILL.md appends one record to an append-only learning store.
- .codex/skills/spec-add/SKILL.md maps a stable categorized entry to one spec file.
- .codex/skills/manage-harvest/SKILL.md scans multiple artifacts, filters by confidence, deduplicates, preserves provenance, and routes to wiki, spec, or issue.

## Confirmation and Skip

The wiki does not execute commands. Each recommendation offers Copy command and Inspect details. Copying manage-learn requires the insight text; copying spec-add requires category plus content; copying manage-harvest SHOULD default to a dry-run or preview-oriented invocation when supported.

“暂不沉淀” MUST be visually equal to a secondary action and MUST NOT trigger guilt language. Reopening a terminal later MAY restore the closure prompt without changing scenario history.

If the system cannot distinguish a durable single insight from a stable rule, it SHOULD show both with a short differentiator and ask the user to choose. It MUST NOT recommend manage-harvest merely because a scenario ended.

## Uncertainty and Accessibility

Closure confidence is separate from recommendation confidence for the first command. The panel SHOULD state the evidence signal, such as “检测到 4 个完成产物” or “你标记了一条可复用洞察.” If the signal comes only from user choice, say so.

Native radio or button controls MUST represent the optional choices. Screen readers SHOULD hear terminal status before closure options. On mobile, recommendations stack with command details directly below each option; the skip action remains visible and the copied invocation MUST not be truncated.

## Evidence and Handoff

- Guidance section 9.3 defines the four closure outcomes and explicitly rejects a universal tail.
- chains/full-lifecycle.json terminates at lifecycle completion, while .codex/skills/maestro/SKILL.md lists chains with harvest tails; this conflict makes the visual separation between topology and closure policy essential.
- Acceptance MUST cover all four rule classes, ambiguous learn-versus-spec, multiple artifacts, no evidence, skip, revisit, selected CLI availability, and stale closure-command evidence.
