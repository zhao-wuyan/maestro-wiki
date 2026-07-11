# F-003 UX Analysis: Initial Command Diagnosis

[Back to UX index](analysis.md)

## UX Decision

The shortest reliable diagnosis begins with one natural-language goal and one CLI choice. It then asks only the next question whose answer can change candidate eligibility or ordering. The flow MUST stop after at most two adaptive follow-up pages and MUST show a comparison state when uncertainty remains.

## Shortest Reliable Flow

### Pass 0: Goal and CLI

The first viewport asks “你现在想完成什么？” and offers Codex, Claude, and 不确定. The submit action is “开始诊断.” Natural language requires no Maestro vocabulary and no sigil.

From this input, the system generates intent candidates from normalized rules such as chains/_intent-map.json, then filters them against platform availability. The intent map fallback to singles/quick MUST be labeled low confidence and MUST NOT silently become a recommendation.

### Pass 1: Project State, only when decisive

Ask “项目现在进行到哪一步？” only when:

- The intent is “继续/下一步” or similarly state-dependent.
- A candidate prerequisite depends on initialization, active milestone, pending plan, review verdict, or UAT state.
- Lifecycle state changes the top ordering.

Choices use plain Chinese lifecycle labels and include “不确定.” The raw state fields in chains/_router.json remain evidence detail.

### Pass 2: Working Style, only when still ambiguous

One page contains two compact controls:

- Rigor: 快速, 标准, 正式, 多角色.
- Time: 数分钟, 单次会话, 多阶段.

This page appears only when the unresolved choice is between an atomic command, a short chain, and an orchestrator. It MUST NOT be used to bypass prerequisites or safety gates.

### Stop Rule

Diagnosis stops early when the top candidate has a verified CLI variant, no unmet blocking prerequisite, no blocking source conflict, and a validated score margin. If that condition is not reached after Pass 2, the product shows the closest candidates side by side and identifies the missing facts.

All five profile dimensions remain visible in an editable “诊断依据” summary. Values may be explicit or “unknown”; hidden inference MUST NOT masquerade as user input.

## Result Contract

The result MUST display:

1. One primary command and selected-platform invocation.
2. Up to two alternatives.
3. Matched goal signals and lifecycle signals.
4. Preconditions and expected output.
5. Why each alternative was not first.
6. Confidence band.
7. Missing information and evidence status.
8. Copy command, View scenario, Compare, and Inspect evidence actions.

The result MUST distinguish $maestro-next as a single atomic recommendation path from $maestro as multi-step orchestration. The underlying sources make this distinction explicit: maestro-next does not create a session or chain, while maestro coordinates sequential chain execution.

## Uncertainty

Use calibrated labels:

- **高把握**: eligible verified variant, clear separation, no blocking conflict.
- **可用但需确认**: a reasonable leader exists, but one unknown could change ordering.
- **信息不足**: candidates remain close, CLI is unknown, or evidence conflicts.

The interface SHOULD avoid false-precision percentages. “可用但需确认” and “信息不足” MUST include a sentence beginning “还缺少” and offer the single most discriminating edit. Low confidence MUST use equal visual weight for candidates and MUST NOT use success language.

Recommendation confidence, source freshness, and translation status remain separate labels. A high-confidence recommendation from stale evidence is possible and must look different from low recommendation confidence on current evidence.

## Novice and Expert Modes

Guided mode shows one question at a time, short hints, and plain-language reasons. This aligns with [GOV.UK question-page guidance](https://design-system.service.gov.uk/patterns/question-pages/) and [NN/G progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/).

Compact mode exposes all five fields in one panel, supports keyboard submit, and keeps candidate/evidence summaries open. Experts MAY bypass diagnosis through global search or a known scenario. Switching modes MUST preserve every profile value and current result.

On mobile, question controls are full width, the result order remains unchanged, alternatives stack vertically, and the primary action stays visible without covering content.

## Evidence and Handoff

- chains/_intent-map.json: 50 intent patterns and explicit quick fallback.
- chains/_router.json: lifecycle decisions and prerequisite-relevant state.
- .codex/skills/maestro-next/SKILL.md: intent plus lifecycle scoring, top-N, availability validation, prerequisites, W001 close-score warning, W002 low-match warning.
- .codex/skills/maestro/SKILL.md: narrow versus broad work and bounded clarification.
- Test handoff MUST include high-confidence early stop, state-only follow-up, working-style follow-up, unknown CLI comparison, unavailable variant, close top scores, and conflicted evidence.
