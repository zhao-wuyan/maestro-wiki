# F-003 Initial Command Diagnosis

## Decision

诊断器 MUST 先判定“用户需要哪种路由域”，再选择命令。五维 Diagnosis Profile 为 `task_goal`、`project_state`、`rigor`、`time_budget`、`cli_environment`；此外 MUST 保存用户原文和 evidence status。关键词只生成候选，MUST NOT 直接成为最终推荐。

## Router Domains

| Domain | Owner | Use when | Forbidden merge |
|---|---|---|---|
| `atomic-next` | `maestro-next` | 用户只要一个下一动作或一个原子 skill。 | candidate pool 明确排除 `maestro`、`maestro-ralph*`、player、composer。 |
| `static-chain` | `maestro` | 多步链可以一次确定并按顺序推进。 | 不应被包装成单命令推荐。 |
| `adaptive-chain` | `maestro-ralph` | decision nodes 会按运行结果重建/增删步骤。 | 不应与静态 chain 共用“固定步骤”承诺。 |
| `state-continuation` | `chains/_router.json` | coordinator 续跑，根据 initialized/artifact/review/UAT 状态委派 graph。 | 其结果不能冒充 `maestro-next` 的原子自然下一步。 |
| `direct-atomic` | concrete skill/command | 用户已明确命令意图，且前置满足。 | 不需要先经过 selector。 |

## First-Command Rules

按优先级执行：

1. **Explicit valid invocation**: 用户明确指定命令且目标 CLI variant 存在，SHOULD 直达该命令；仍需前置校验。
2. **Continuation semantics**: “continue/next/继续”若用户请求单动作，使用 `maestro-next` state inference；若用户恢复 coordinator session，使用 `maestro`/`maestro-ralph` continue。产品 MUST 询问或根据现有 session 区分。
3. **Orchestration need**: 多阶段但固定用 `maestro`；步骤会随门禁改变用 `maestro-ralph`。
4. **Small known task**: 小而明确、追求快速实现用 `maestro-quick`；它可无 init，仍会做简化 analyze/plan/execute。
5. **Epistemic need**:
   - 已有主张需要证伪 -> `maestro-grill`
   - 需要多角色发散 -> `maestro-brainstorm`
   - 需要证据/评分/scope verdict -> `maestro-analyze`
   - 需要正式规格包 -> `maestro-blueprint`
   - scope 已定、需要任务合同 -> `maestro-plan`
6. **Closure need**: 只有任务结束且出现可复用知识时，才进入 F-008；closure MUST NOT 抢占未完成任务的首命令。

## Project-State Branches

`maestro-next` 的 Codex/Claude契约给出相近的 atomic lifecycle table：

| State | Atomic natural next |
|---|---|
| 无 `.workflow/`、无源码 | `maestro-brainstorm` |
| 无 `.workflow/`、有源码 | `maestro-init` |
| 有 state、无 roadmap/milestones | macro `maestro-analyze` |
| 有 macro analyze、无 roadmap | `maestro-roadmap` |
| 有 roadmap、phase 未启动 | phase `maestro-analyze` |
| latest artifact = analyze | `maestro-plan` |
| latest artifact = plan | `maestro-execute` |
| latest artifact = execute | `quality-review` |
| review PASS | `quality-auto-test` |
| test green + milestone | `maestro-milestone-audit` |
| gaps/failed | `quality-debug` |

但 `chains/_router.json` 在“initialized + no roadmap”时会依据 `accumulated_context` 委派 `next-milestone` 或 `brainstorm-driven`。这不是简单冲突，而是 domain-specific behavior。产品 MUST 显示“Atomic recommendation”和“Coordinator continuation”标签；不能合并成单一规则。

## Candidate Scoring

先执行 hard filters：

- variant 在目标 CLI 不存在 -> remove。
- milestone commands 无 current/resolved milestone -> remove。
- merge 无 active fork -> remove。
- plan 无 phase/upstream/adhoc route -> remove或显示 prerequisite。
- blueprint 在 `.workflow/` 未初始化时 -> 显示 `maestro-init` 前置或编排入口。

再评分：

```text
intent ownership > router-domain fit > lifecycle fit > rigor fit > time fit
> recent-activity avoidance > explanatory evidence quality
```

`_intent-map.json` 的 50 patterns SHOULD 用于 candidate recall。fallback `singles/quick` MUST 仅标为低置信 fallback，不能被解释为普遍最佳。

## Similar-Command Exclusion Reasons

结果 MUST 为每个未选的强候选提供 exclusion code：

- `WRONG_DOMAIN`: atomic selector vs orchestrator。
- `WRONG_EPISTEMIC_JOB`: grill vs brainstorm vs analyze。
- `PREREQUISITE_MISSING`: milestone、plan、code evidence、workflow init。
- `CLI_UNAVAILABLE`: 目标平台无 variant。
- `TOO_HEAVY` / `TOO_LIGHT`: 与 rigor/time 不匹配。
- `SOURCE_CONFLICT`: 行为字段冲突，无法确定。

## Low-Confidence Policy

以下任一情况 MUST 进入比较态：top1/top2 接近、CLI 未知、router domain 不明确、source conflict、项目状态缺失、用户同时表达互斥目标。比较态展示最多 3 个候选、补充信息、差异和被排除原因；MUST NOT 使用“已选对”文案。

## Output Contract

```json
{
  "profile": {},
  "router_domain": "atomic-next",
  "top_pick": {"command_id": "...", "variant_id": "..."},
  "alternatives": [],
  "reasons": [],
  "prerequisites": [],
  "excluded": [],
  "confidence": {"level": "high|medium|low", "basis": []},
  "evidence_refs": [],
  "scenario_entry": "..."
}
```

## Evidence

- `maestro-flow/.codex/skills/maestro-next/SKILL.md:33-49,108-229`.
- `maestro-flow/.claude/commands/maestro-next.md:28-38,90-201`.
- `maestro-flow/chains/_intent-map.json` -> ordered patterns and fallback.
- `maestro-flow/chains/_router.json` -> project-state decision graph.
- `maestro-flow/.codex/skills/maestro-ralph/SKILL.md:31-35,263-361`.

