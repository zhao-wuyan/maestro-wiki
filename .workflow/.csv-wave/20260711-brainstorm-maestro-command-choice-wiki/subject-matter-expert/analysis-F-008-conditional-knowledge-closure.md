# F-008 Conditional Knowledge Closure

## Decision

Closure Recommendation MUST 由任务完成度、知识粒度、稳定性、产物数量、目标存储和 CLI availability 决定。`spec-add`、`manage-learn`、`manage-harvest` 不是同义尾链；用户 MAY 跳过。若无可复用知识、任务未完成或证据不足，产品 MUST 推荐 `none`。

## Closure Matrix

| Terminal signal | Recommendation | Preconditions | Why not the others |
|---|---|---|---|
| 已确认稳定的架构约束、编码约定、模式或质量规则 | `spec-add` | category/scope 已知；spec store 已初始化；用户确认稳定性。 | `manage-learn` 偏单条洞察、可继续演化；harvest 不需要，因为结论已明确且单一。 |
| 主动工作中出现一条可复用洞察或 gotcha | `manage-learn`（仅 verified platform variant） | 单条内容；目标是 append-only learning store；允许重复。 | `spec-add` 过早规范化；harvest 对单条记录过重。 |
| 多个完成 artifacts 需要提取、分类、confidence filter、去重并路由 wiki/spec/issue | `manage-harvest` | source bundle 已完成；可预览；目标 stores 可写。 | `spec-add` 不负责提取；`manage-learn` 不负责批量 dedup/routing。 |
| 只有 session 恢复、template、recipe、reference、asset 或 structured insight 需求 | related alternative: `manage-knowhow-capture` | 用户明确要 knowhow file，而非 append-only learnings spec。 | 这是相关命令，不应伪装为三种 canonical closure outcome。 |
| 无可复用知识、任务未完成、证据低 | `none` | 无。 | 任何强制闭环都会制造噪声或错误规范。 |

## `spec-add` Behavioral Contract

Codex `.codex/skills/spec-add/SKILL.md`：

- 将 category 映射到单个 `.workflow/specs/*.md`。
- 自动提取 keywords，追加 `<spec-entry>` closed-tag。
- `.workflow/specs/` 不存在时 E002；不是无前置的 note command。
- 支持 pattern/decision/rule/validation 等扩展类别。

Claude `.claude/commands/spec-add.md` + `workflows/specs-add.md`：

- 支持 project/global/team/personal scope。
- scope/category/uid 前置与 Codex 不同。

因此 closure engine MUST 在 CLI 选择后再询问 scope/category。稳定性确认 SHOULD 是显式 boolean/choice，不能只靠关键词“always/should”推断。

## `manage-learn` Behavioral Contract and Conflict

Codex `.codex/skills/manage-learn/SKILL.md:8-16,41-58,81-99`：

- 主动工作中的单条 timeless insight。
- 纯文件操作，无 agent/CLI/LLM。
- 写 `.workflow/specs/learnings.md`，append-only。
- 同一文本不同时间生成不同 INS ID；不自动 dedup。
- `source="manual"`，可关联 phase 与 confidence。

但 `.codex/skills/manage-knowhow-capture/SKILL.md:8-10,90-91` 和 Claude counterpart 声称 `insight` replaces former manage-learn，并改写到 `.workflow/knowhow/INS-*`。同时 Claude 不存在 `.claude/commands/manage-learn.md`。

产品 MUST 将这一关系标为 `conflicted`：

- Codex + 用户明确要 append-only learning store -> MAY 推荐 `manage-learn`，同时显示迁移 conflict。
- Claude -> MUST NOT 生成 `/manage-learn`；MAY 提供 `/manage-knowhow-capture insight ...` 作为“相关替代”，并说明存储合同不同。
- CLI unknown -> MUST 进入比较态，不能自动替换。

## `manage-harvest` Behavioral Contract

`.codex/skills/manage-harvest/SKILL.md` 与 `workflows/harvest.md:94-266` 规定：

- 从 analysis、brainstorm、plan、debug、session、learning 等 artifacts 提取多个 fragments。
- 每个 fragment 有 stable ID、category、confidence、source provenance。
- read-only until routing stage；写前 dedup。
- 自动或强制路由 wiki/spec/issue。
- spec routing 必须通过 `spec-add` mechanism。
- source artifacts 永不修改。

因此 harvest SHOULD 出现在“多个完成产物”而非“每个 terminal”上。已验证 13 个 named chain graph 中没有 `manage-harvest`，而 coordinator chain tables 追加 harvest。这一差异 MUST 解释为 optional runtime closure overlay，不得把 coordinator 表当 graph topology。

## Decision Procedure

```text
if task_completed != true:
  return none
if reusable_knowledge == false:
  return none
if artifact_count > 1 or extraction_needed or routing_target_unknown:
  return manage-harvest
if knowledge_stability == stable and normative_scope_known:
  return spec-add
if knowledge_unit == single_insight and active_work == true:
  return platform-aware manage-learn outcome
return none_or_compare
```

优先级并非总是互斥。harvest 的一个 fragment MAY 最终调用 spec-add，但用户界面 MUST 表达“先批量提取，再路由规范”，而不是同时给两个无关系按钮。

## UI Explanation

每个推荐必须显示：

- 为什么现在出现。
- 将写入哪里。
- 是否 append-only / dedup / confidence-filtered。
- 是否修改 source artifacts。
- CLI availability 和 invocation。
- 可跳过选项。
- 冲突/迁移状态。

## Acceptance Tests

1. 单条稳定架构决定 -> `spec-add`，要求 category/scope 确认。
2. Codex 主动工作单条 gotcha -> `manage-learn` + migration conflict badge。
3. Claude 同一输入 -> 无 `/manage-learn`; 展示 `manage-knowhow-capture insight` related alternative。
4. 完成的 brainstorm + analyze + plan artifacts -> `manage-harvest` preview。
5. terminal success 但无可复用知识 -> `none`。
6. 未完成任务即使存在 notes -> `none` 或“稍后处理”，MUST NOT 强制尾链。
7. harvest 提取出的 stable decision -> harvest route uses spec-add mechanism，并保留 fragment provenance。

## Evidence

- `maestro-flow/.codex/skills/spec-add/SKILL.md`.
- `maestro-flow/.claude/commands/spec-add.md`.
- `maestro-flow/workflows/specs-add.md`.
- `maestro-flow/.codex/skills/manage-learn/SKILL.md`.
- `maestro-flow/workflows/learn.md`.
- `maestro-flow/.codex/skills/manage-harvest/SKILL.md`.
- `maestro-flow/workflows/harvest.md:94-266`.
- `maestro-flow/.codex/skills/manage-knowhow-capture/SKILL.md`.

