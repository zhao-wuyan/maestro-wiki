# Verified Source Conflicts and Integrity Findings

Evidence baseline: `maestro-flow@125c61e8fbc4415a4d96342b0903d55a3ce8428b`.

| ID | Finding | Source A clause | Source B / verification | Normalized status | Product consequence |
|---|---|---|---|---|---|
| SME-C-001 | 所有 chain 声明的相对 schema 路径均不可解析。 | `chains/_router.json#$schema = ./chain-graph.schema.json`; singles use `../chain-graph.schema.json`; `_intent-map` uses `intent-map.schema.json`. | 实际只发现 `src/coordinator/chain-graph.schema.json`; 未发现 intent-map schema。 | `conflicted` / `missing` | F-001 MUST 记录 broken schema ref，并运行自有 validator。 |
| SME-C-002 | `full-lifecycle` 有 3 个缺失 node references。 | `nodes.check_review.edges -> fix_plan`; `nodes.debug.next -> fix_execute`; `nodes.check_audit.edges -> fix_plan`. | `nodes` 中没有 `fix_plan` 或 `fix_execute`。 | `invalid-structure` | F-004 MUST 隔离该 built-in graph，直到修复。 |
| SME-C-003 | named graph 与 coordinator chain table 对闭环尾链意见不同。 | 13 个 `chains/*.json` 命名图中 `manage-harvest` 出现次数为 0；`full-lifecycle` terminal 为 `done/success`。 | `.codex/skills/Maestro/SKILL.md:462-484` 多条 chain 追加 `manage-harvest --auto`。 | `conflicted` | closure MUST 作为 overlay，不能宣称是 chain topology。 |
| SME-C-004 | `brainstorm-driven` 步骤集合不同。 | `chains/brainstorm-driven.json`: brainstorm -> init -> analyze -> plan -> execute。 | `.codex/skills/Maestro/SKILL.md` Chain Map: brainstorm -> plan -> execute -> quality-review -> harvest。 | `conflicted` | F-005 MUST 保留两个 observations；F-004 不得混成一张“权威图”。 |
| SME-C-005 | `verify` 首命令在 CLI variants 间不同。 | `.codex/skills/maestro-next/SKILL.md:184`: verify -> `quality-review`。 | `.claude/commands/maestro-next.md:166`: verify -> `maestro-execute`。 | `conflicted` | CLI 未知时 MUST 比较展示；不得跨平台选一个覆盖另一个。 |
| SME-C-006 | 同名 `maestro` 的执行模型不同。 | Codex `.codex/skills/Maestro/SKILL.md` purpose/invariant: coordinator 逐步 in-context 直调，no spawning。 | Claude `.claude/commands/maestro.md:16-18,38-50`: 创建 session 并 dispatch `maestro-ralph-execute`。 | `verified-variant-difference` | F-002 MUST 将 execution model 放在 variant，不放在 common entity。 |
| SME-C-007 | 同名 `team-coordinate` 的并发与会话架构不同。 | Codex `.codex/skills/team-coordinate/SKILL.md:8-40`: CSV wave + `spawn_agents_on_csv`, `.workflow/.csv-wave/`。 | Claude `.claude/skills/team-coordinate/SKILL.md:7-45`: dynamic team-worker + message bus, `.workflow/.team/`。 | `verified-variant-difference` | 同名合并 MUST NOT 抹平工具面、状态路径或调度模型。 |
| SME-C-008 | `manage-learn` 的生存状态互相冲突。 | `.codex/skills/manage-learn/SKILL.md:8-16`: 当前单条 append-only insight capture。 | Codex/Claude `manage-knowhow-capture` 声明 `insight` “replaces former manage-learn”; Claude 无 `manage-learn.md`。 | `conflicted` | F-008 MUST 平台感知并显示迁移冲突；Claude MAY 给替代项，不能伪造 variant。 |
| SME-C-009 | “learn” 意图存在三种不同动作。 | `.codex/skills/maestro-learn/SKILL.md`: 路由 learn-* 思考链。 | `_intent-map.json` 的 `learn` 路由 `singles/knowhow-capture`; `workflows/learn.md` 用 `manage-learn` 记录洞察。 | `conflicted` | Diagnosis MUST 区分“理解/探究”“记录单条洞察”“捕获会话/knowhow”。 |
| SME-C-010 | Claude help catalog 已漂移。 | `.claude/skills/maestro-help/SKILL.md:44-56` 称 catalog 是 single source，并声称 64 commands / 44 skills。 | catalog 实际 63/44，源目录实际 65 Claude commands / 45 Claude skills。 | `stale` | catalog MUST 仅作 secondary observation；F-001 从目录发现。 |
| SME-C-011 | diagnosis guide 的 intent-map 结论已过期。 | `guide/maestro-workflow-diagnosis.md:58-60` 称 map 没有 grill、blueprint、analyze-macro。 | pinned `chains/_intent-map.json` 明确包含三者，且共有 50 patterns。 | `stale` | F-006 MUST 以 clause hash 标 stale；F-005 保留历史 provenance。 |
| SME-C-012 | `spec-add` 平台能力不对称。 | Codex `.codex/skills/spec-add/SKILL.md`: project `.workflow/specs/`，含 pattern/decision/rule 等扩展类别。 | Claude `.claude/commands/spec-add.md`: 支持 project/global/team/personal scopes；类别/参数契约不同。 | `verified-variant-difference` | closure UI MUST 先选择 CLI，再显示合法 scope/category。 |

## Verification Notes

- `git -C maestro-flow rev-parse HEAD` verified the pinned revision.
- Parsed all `chains/**/*.json` successfully with PowerShell `ConvertFrom-Json`.
- Structural validation independently checked `entry`, `next`, and decision `edge.target` references.
- Source counts verified from directories: 78 Codex skills, 45 Claude skills, 65 Claude commands, 13 named graphs, 38 single graphs, 50 intent patterns.
- No CSV file was modified.
