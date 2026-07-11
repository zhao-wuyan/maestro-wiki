# F-004 Bounded Scenario Graph Explorer

## Decision

Scenario Graph MUST 是围绕单一用户目标的只读优先、有界 graph。图数据与线性视图 MUST 使用同一 normalized representation。发布前 MUST 验证结构引用、可达性、分支解释、循环上限、CLI availability 和 terminal semantics。

## Node Semantics

| Node type | Required normalized fields | User-facing meaning |
|---|---|---|
| command | command ID, variant constraints, args template, expected output, next | 执行一个可验证命令步骤 |
| decision | predicate source, edges, default behavior, evidence | 根据 artifact/state 选择路径 |
| terminal | status, summary, completion meaning | 当前 chain 的运行结果，不是知识闭环 |
| delegate terminal | target graph, mapped inputs | 切换到另一个有界 graph |

`chains/_router.json` 是 decision/delegate 的典型来源；`chains/quality-loop.json` 是循环上限来源；`chains/full-lifecycle.json` 展示结构缺陷来源。

## Branch Conditions to Preserve

产品 MUST 保存原始 predicate 和用户解释，不得只保留箭头：

- `_router#/nodes/check_init`: `initialized=false` -> init，否则继续检查 roadmap。
- `_router#/nodes/check_artifact_state`: latest `plan` -> execute；latest `execute` -> review gate；latest `brainstorm` -> analyze。
- `_router#/nodes/check_review`: `review_verdict=BLOCK` -> `quality-loop` from `plan_gaps`；否则检查 UAT。
- `_router#/nodes/check_uat`: null -> test；passed -> all-phases check；other -> debug with `--from-uat`。
- `full-lifecycle#/nodes/check_test`: passed -> milestone audit；default -> debug。
- `quality-loop#/nodes/check_business_test`: passed -> review；default -> gap plan。

Edge label SHOULD 使用 `description`，若缺失则从 `value`/`match`/`default` 生成短中文标签，同时保留原 expression 下钻。

## Structural Integrity Finding

`chains/full-lifecycle.json` 当前存在：

1. `check_review` default/blocked edge target `fix_plan`，但无该 node。
2. `debug.next = fix_execute`，但无该 node。
3. `check_audit` failure edge target `fix_plan`，但无该 node。

因此该文件虽然 JSON 有效，built-in validator MUST 将其状态设为 `invalid-structure`，MUST NOT 发布为可导航完整场景。UI MAY 在维护者诊断页展示隔离版本及错误，但普通用户不应进入断路图。

## Loop Policy

所有回边 MUST 有 `max_visits` 或 graph-level bound。`quality-loop` 中：

- `debug.max_visits = 2`
- `re_execute.max_visits = 3`

线性视图 MUST 显示“最多重试 N 次”，到达上限后进入 blocked/escalated terminal，而不是无限重复。若源 graph 未声明上限，产品 MUST NOT 自行猜测；built-in publication SHOULD 阻断。

## Terminal and Closure Separation

已验证 13 个命名 graph 中 `manage-harvest` 出现次数为 0。相反，Codex `Maestro/SKILL.md` 的 Chain Map 在多条 coordinator chain 后追加 `manage-harvest --auto`。Scenario Graph MUST 保留 chain JSON 的 topology；知识闭环作为 `closure_policy` overlay 单独显示：

```json
{
  "terminal_id": "done",
  "runtime_status": "success",
  "closure_policy": {
    "mode": "conditional",
    "candidates": ["spec-add", "manage-learn", "manage-harvest", "none"]
  }
}
```

terminal success MUST NOT 自动触发 closure，也 MUST NOT 被翻译成“知识已沉淀”。

## Boundedness Rules

- 单个 built-in graph SHOULD 不超过 12 command nodes、路径深度 6、单 decision 3 个出边。
- 超限 MUST 拆为 delegate graph 或 collection。
- 唯一 entry MUST 可达；至少一个 terminal MUST 可达。
- 每个 node MUST 有至少一个 verified CLI variant 或明确 platform restriction。
- 图与线性视图 MUST 共享 node IDs、edge IDs 和 focus state。

## Conflict Presentation

`chains/brainstorm-driven.json` 的步骤为 brainstorm -> init -> analyze -> plan -> execute；Codex `Maestro/SKILL.md` Chain Map 的同名 chain 为 brainstorm -> plan -> execute -> quality-review -> harvest。产品 MUST NOT 合并为一条混合路径。内置场景 SHOULD 以 chain JSON 为 topology observation，并在 provenance drawer 显示 coordinator variant 提出的 alternate chain，状态 `conflicted`。

## Acceptance Tests

1. `full-lifecycle` missing refs 被阻断。
2. `quality-loop` 循环上限在图与线性视图一致。
3. `_router` delegate inputs (`entry_override`, `args_prefix`) 不丢失。
4. terminal success 不自动产生 closure node。
5. CLI 筛选后若 entry command 无可用 variant，场景状态变为 incompatible。
6. 分支 edge 在移动线性视图中保留条件和默认路径。

