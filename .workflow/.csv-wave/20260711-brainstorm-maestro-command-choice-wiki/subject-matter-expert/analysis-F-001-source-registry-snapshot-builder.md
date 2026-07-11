# F-001 Source Registry & Snapshot Builder

## Decision

数据管线 MUST 采用 `discover -> parse -> normalize -> reconcile -> validate -> publish`，并以 `source_type + relative_path + source_revision` 标识不可变 source record。任何手工 catalog、guide 摘要或 coordinator 内嵌表都只能成为 observation，MUST NOT 代替仓库源目录发现。

## Verified Source Surface

在 pinned revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b` 上已验证：

| Source adapter | Count | Authority boundary |
|---|---:|---|
| `maestro-flow/.codex/skills/*/SKILL.md` | 78 | Codex invocation、allowed tools、参数、状态与副作用 |
| `maestro-flow/.claude/commands/*.md` | 65 | Claude slash command invocation 与行为 |
| `maestro-flow/.claude/skills/*/SKILL.md` | 45 | Claude skill/team architecture；不可与 slash command 混作同一 surface |
| `maestro-flow/chains/*.json` | 13 named + `_router` + `_intent-map` | graph topology、entry、decision、terminal、delegate |
| `maestro-flow/chains/singles/*.json` | 38 | 单命令图 |
| `maestro-flow/chains/_intent-map.json` | 50 patterns | 候选生成与 fallback 证据 |
| `maestro-flow/workflows/*.md` | workflow detail | 阶段、存储、错误和操作说明 |
| `maestro-flow/guide/*.md` | explanatory context | 教学、术语、历史诊断；MAY stale |

## Adapter Contract

每条 source record MUST 包含：

```json
{
  "source_id": "sha256(source_type + path + revision)",
  "source_type": "chain|codex-skill|claude-command|claude-skill|workflow|guide",
  "path": "maestro-flow/...",
  "revision": "125c61e8...",
  "content_hash": "sha256:...",
  "parser_version": "...",
  "extracted_at": "...",
  "parse_status": "ok|warning|error",
  "clauses": [],
  "raw_frontmatter": {},
  "warnings": []
}
```

Markdown adapter SHOULD 将 frontmatter 与具名块（`purpose`、`context`、`invariants`、`execution`、`error_codes`、`success_criteria`）分成独立 clause。JSON adapter MUST 保存 JSON Pointer，例如 `#/nodes/check_review/edges/0`，以支持字段级引用。

## Validation Gates

1. **Syntax gate**: JSON/Markdown/frontmatter 可解析。
2. **Schema-reference gate**: `$schema` 可解析且 hash 被记录。当前 53 个 chain JSON 的相对 `$schema` 路径均不存在；builder MUST 产生 warning/error，而不是忽略。
3. **Graph reference gate**: `entry`、`next`、edge `target`、fork/join/gate refs 必须指向现有 node。`chains/full-lifecycle.json` 当前有 `fix_plan` 和 `fix_execute` 缺失，MUST 被判为不可发布 built-in graph。
4. **Reachability gate**: 唯一 entry 可到达至少一个 terminal；所有 built-in nodes SHOULD 可达。
5. **Loop gate**: 循环路径 MUST 有明确 visit bound。`chains/quality-loop.json` 的 `debug.max_visits=2`、`re_execute.max_visits=3` 是正例。
6. **Variant gate**: invocation 对应的 skill/command 必须在目标平台真实存在。
7. **Freshness gate**: pinned revision、source hash 与 secondary inventory 日期必须比较。

JSON parse 成功 MUST NOT 被视为 graph valid。当前结构检查证明 `full-lifecycle` 可被 `ConvertFrom-Json` 解析，却无法沿所有失败分支遍历。

## Reliability Rules

- Chains SHOULD 主导 topology，但 MUST NOT 主导平台 invocation。
- CLI definition MUST 主导相应 variant 的参数、tools、状态和副作用。
- Workflow MAY 补充过程细节；冲突时 MUST 保留两侧 observation。
- Guide MAY 提供中文解释，但 MUST NOT 单独创建 command entity 或当前路由事实。
- `.claude/skills/maestro-help/index/catalog.json` MUST 标为 secondary：它生成于 2026-06-21，实际含 63 commands/44 skills，而源目录为 65/45。

## Publish Artifact

snapshot manifest MUST 包含 source revision、schema version、parser versions、coverage counts、blocking errors、warnings、conflict count、tombstones 与 deterministic content hash。相同 revision + parser versions + config MUST 生成相同 hash；`extracted_at` SHOULD 排除在内容 hash 之外。

## Acceptance Fixtures

- 正常 Codex/Claude frontmatter。
- 同名跨 CLI 异构的 `team-coordinate`。
- 缺失 Claude variant 的 `manage-learn`。
- 断边的 `full-lifecycle`。
- 失效 `$schema` 引用。
- stale help catalog 与 stale guide clause。
- chain table 与 chain JSON 冲突但均可解析的 `brainstorm-driven`。

## Evidence

- `maestro-flow/chains/_intent-map.json` -> `patterns[]`, `fallback.graph`.
- `maestro-flow/chains/_router.json` -> typed decision/delegate nodes.
- `maestro-flow/chains/full-lifecycle.json` -> missing `fix_plan` / `fix_execute` refs.
- `maestro-flow/.claude/skills/maestro-help/SKILL.md:39-56` -> catalog-as-single-source claim.
- `maestro-flow/.claude/skills/maestro-help/index/catalog.json#/_metadata` -> generated date.

