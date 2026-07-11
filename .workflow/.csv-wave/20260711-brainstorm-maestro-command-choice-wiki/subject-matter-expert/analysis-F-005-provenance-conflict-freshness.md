# F-005 Provenance, Conflict & Freshness

## Decision

Provenance MUST 以字段/行为 clause 为粒度，而不是只在页面底部列“来源文件”。每个 normalized field MUST 保存选中值、所有 observations、resolution rule、revision、hash、parser version、status 与 conflict note。结构冲突和不存在的 variant MUST 阻断 built-in 发布；解释文本 stale MAY 降级展示，但必须标记。

## Observation Model

```json
{
  "field": "variants[codex].candidate_routes.verify",
  "selected_value": "quality-review",
  "selected_source": ".../.codex/skills/maestro-next/SKILL.md#A_SCORE_CANDIDATES",
  "observations": [
    {"value": "quality-review", "platform": "codex", "status": "verified"},
    {"value": "maestro-execute", "platform": "claude", "status": "verified"}
  ],
  "resolution_rule": "platform-scoped-no-merge",
  "status": "verified-variant-difference"
}
```

当 observations 实际属于不同 platform/domain 时，系统 SHOULD 标为 `verified-variant-difference`，而非伪 conflict。只有同一字段、同一平台、同一路由域出现不兼容值时，才标 `conflicted`。

## Verified Conflict Classes

| Class | Evidence | Resolution |
|---|---|---|
| Broken structure | `chains/full-lifecycle.json` 引用不存在的 `fix_plan` / `fix_execute`。 | `invalid-structure`; block graph publish。 |
| Topology disagreement | `chains/brainstorm-driven.json` 与 Codex `Maestro/SKILL.md` Chain Map 步骤不同。 | 两个 observations 均保留；chain JSON 优先用于 graph，coordinator table 作为 alternate runtime chain。 |
| Closure disagreement | 13 个 named graph 无 harvest；coordinator tables 多次追加 harvest。 | runtime topology 与 closure overlay 分离。 |
| Platform route difference | Codex `maestro-next` verify -> `quality-review`; Claude -> `maestro-execute`。 | platform-scoped fields；CLI unknown 时低置信比较。 |
| Same-name execution difference | Codex/Claude `maestro`、`team-coordinate` 使用不同执行模型。 | common entity + separate variants。 |
| Migration conflict | `manage-learn` 当前 skill 与 `manage-knowhow-capture insight` “replaces former” 声明并存。 | status `conflicted`; closure engine 不静默替换。 |
| Stale catalog | Claude help catalog 为 63 commands/44 skills，源目录为 65/45。 | catalog secondary + stale warning。 |
| Stale guide clause | 2026-06-23 diagnosis guide 称 intent map 缺 grill/blueprint/analyze-macro，pinned map 已包含。 | clause stale; history retained。 |
| Missing schema reference | 53 个 chain JSON 的相对 `$schema` 均不存在。 | missing evidence + local validator version recorded。 |

## Source Resolution Rules

1. **Topology fields**: valid chain JSON SHOULD 优先；若结构 invalid，不得选为 publish value。
2. **Variant behavior**: 对应平台的 command/skill definition MUST 主导 invocation、args、tools、state effects。
3. **Workflow detail**: workflow MAY 补充阶段与存储，但与 CLI definition 冲突时 MUST 标 conflict。
4. **Guide content**: guide MAY 提供解释和历史背景，MUST NOT 覆盖 pinned behavior。
5. **Catalog/inventory**: 仅作 discovery hint；freshness 未验证前 MUST NOT 主导 coverage。
6. **No cross-domain overwrite**: `_router`、`maestro-next`、`maestro`、`maestro-ralph` 的路由结果属于不同 owner/domain，MUST 分字段保存。

## Freshness

每条 observation MUST 保存 `source_revision` 和 `content_hash`。当 source path 在新 revision 消失时，系统 MUST 生成 tombstone，不得静默删除。guide/localization 记录 SHOULD 绑定 clause hash；整文件任意改动不应让所有无关段落 stale，但被引用 clause hash 变化必须 stale。

Freshness status：

- `verified`: 当前 revision 解析并通过门禁。
- `conflicted`: 同 field/domain 有不兼容 observations。
- `stale`: 源 hash/revision 已改变，解释或翻译未更新。
- `missing`: 预期 source/schema/variant 不存在。
- `invalid-structure`: 源存在但不能形成合法 graph。
- `community-unverified`: 社区 observation 尚未通过兼容性验证。
- `tombstoned`: 过去存在，当前 revision 已删除。

## UI Contract

页面摘要 MUST 显示 evidence status；drawer 展示 selected value、resolution rule、source path、revision、hash、clause/JSON pointer 和 alternate observations。用户 SHOULD 能看到“为什么选中”和“为什么排除”，而不是只看 source count。

对于 `manage-learn` 冲突，closure UI 应显示：

- Codex `manage-learn`: verified available, append-only specs store。
- Claude `manage-learn`: missing。
- related alternative `manage-knowhow-capture insight`: available, different storage/identity contract。
- migration relation: conflicted。

## Publish Gates

- Built-in graph: `conflicted` MAY 发布只读冲突页，但 `invalid-structure` MUST 阻断可导航场景。
- Command detail: variant differences MAY 发布；missing platform MUST 标 unavailable。
- Diagnosis: source conflict affecting top pick MUST 降为低置信或阻断自动选择。
- Localization: stale MAY 回退源文；conflicted MUST 显示冲突，不得生成确定性译文。
- Community: missing evidence/revision MUST NOT 获得 current 状态。

## Evidence

- `maestro-flow/chains/full-lifecycle.json`.
- `maestro-flow/chains/brainstorm-driven.json`.
- `maestro-flow/.codex/skills/Maestro/SKILL.md:410-518`.
- `maestro-flow/.codex/skills/maestro-next/SKILL.md:175-229`.
- `maestro-flow/.claude/commands/maestro-next.md:157-201`.
- `maestro-flow/.codex/skills/manage-learn/SKILL.md:8-16`.
- `maestro-flow/.codex/skills/manage-knowhow-capture/SKILL.md:8-10,90-91`.

