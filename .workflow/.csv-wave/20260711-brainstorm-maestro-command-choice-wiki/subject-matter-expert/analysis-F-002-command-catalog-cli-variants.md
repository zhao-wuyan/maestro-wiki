# F-002 Command Catalog & CLI Variants

## Decision

Command Entity MUST 代表跨平台共同意图，CLI Variant MUST 代表真实可调用行为。合并键 MUST 使用稳定 `command_id` + 语义证据；文件名相同只生成 merge candidate，MUST NOT 自动合并行为字段。

## Minimum Model

```json
{
  "command_id": "cmd.maestro",
  "canonical_name": "maestro",
  "common_intent": "route an intent to a command chain",
  "fingerprints": ["static-lifecycle-coordinator"],
  "variants": [{
    "variant_id": "cmd.maestro.codex-skill",
    "platform": "codex",
    "surface": "skill",
    "invocation": "$maestro",
    "argument_hint": "...",
    "execution_model": "sequential-in-context",
    "state_effects": ["creates .workflow/.maestro session"],
    "availability": "verified",
    "evidence": []
  }]
}
```

Variant MUST 包含 `platform`、`surface`、`invocation`、`argument_hint`、`allowed_tools`、`execution_model`、`candidate_domain`、`prerequisites`、`state_effects`、`outputs`、`availability`、`source refs`。

## Verified Differentiation Cases

### `maestro`

- Codex: `.codex/skills/Maestro/SKILL.md` 的 purpose/invariants 规定协调器逐步在当前上下文直接调用 skill，顺序执行，禁止 `spawn_agents_on_csv`。
- Claude: `.claude/commands/maestro.md:16-18,38-50` 规定先创建 session，再统一 dispatch 到 `maestro-ralph-execute`，step 由 Ralph CLI 完成确认。

共同语义 MAY 归并为“intent-to-chain coordinator”，但 `execution_model`、step loader、goal/session 行为 MUST 留在 variant。

### `team-coordinate`

- Codex: `.codex/skills/team-coordinate/SKILL.md:8-40` 使用 `spawn_agents_on_csv`、linear waves 和 `.workflow/.csv-wave/`。
- Claude: `.claude/skills/team-coordinate/SKILL.md:7-45` 使用 runtime role-spec、`team-worker`、message bus 和 `.workflow/.team/`。

这是同名异构。详情页 MUST 显示“协调模型”比较，MUST NOT 只显示一个共享描述。

### `maestro-next`

- 两个平台都限定为单个原子命令，不创建 session，并排除 orchestrators。
- Codex `.codex/skills/maestro-next/SKILL.md:17-20,41-49,221-245` 通过 `maestro ralph skills --platform codex` 校验 project/global skill，并记录 scope/path。
- Claude `.claude/commands/maestro-next.md:14-38` 使用 `Skill()` surface；其 route table 对 `verify` 选择 `maestro-execute`，而 Codex 选择 `quality-review`。

因此 catalog MUST 支持 variant-level route observations 与 conflict badge。

### `spec-add`

- Codex `.codex/skills/spec-add/SKILL.md:8-39` 面向 project `.workflow/specs/`，支持 `pattern`、`decision`、`rule`、`validation` 等扩展类别。
- Claude `.claude/commands/spec-add.md:12-28` 支持 project/global/team/personal scopes，并依赖 `workflows/specs-add.md` 的 scope 路由。

UI MUST 先确定 CLI，再展示合法 scope/category；跨平台共同表单 SHOULD 只保留两边都明确支持的字段。

### `manage-learn`

- Codex variant 存在，契约是单条 append-only insight capture。
- Claude command 不存在。`manage-knowhow-capture insight` 是另一个命令的替代路径，不是同一 variant。

目录 MUST 显示 `Claude: unavailable`，MAY 提供“相关替代”链接，但 MUST NOT 生成 `/manage-learn` 调用。

## Similar-Skill Comparison Fields

每个详情页 SHOULD 固定展示：

| Field | Question answered |
|---|---|
| Use when | 这个命令拥有哪类用户问题？ |
| Do not use when | 哪个邻近命令拥有该问题？ |
| First-command eligibility | 能否作为首命令，还是只适合作为下游步骤？ |
| Required evidence/state | 运行前必须已有何种代码、artifact、milestone 或 spec？ |
| Output contract | 产出是观点、判断、规格、计划、代码、质量结果还是知识记录？ |
| Execution model | 原子、短流水线、静态 chain、自适应 chain、并行 team？ |
| CLI availability | Codex skill / Claude command / Claude skill 是否真实存在？ |
| Conflicts/freshness | 哪些行为字段仍有源冲突或 stale？ |

## Catalog Filters

Catalog MUST 支持 intent、lifecycle、fingerprint、platform、surface、state effects、complexity、requires-init、creates-session、writes-code、knowledge-closure 与 evidence status。搜索 SHOULD 同时索引原名、调用语法、中文解释和“不要用于”文本。

## Acceptance Tests

1. `maestro` Codex/Claude variants 展示不同 execution model。
2. `team-coordinate` 不被错误压平。
3. Claude 查询 `manage-learn` 返回 unavailable + related alternative，不返回伪 invocation。
4. `spec-add` 表单按平台切换 scope/category。
5. CLI 未知时，`verify` route conflict 可见且不自动选择。

