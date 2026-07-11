# F-007 Community Scenario Packages

## Decision

社区场景包 MUST 是声明式、可版本控制、默认不可信的数据。它引用 canonical command IDs 与允许的 CLI Variants，不得嵌入任意 shell、未验证 skill body 或本地绝对路径。导入可预览，但只有通过 schema、graph、variant、revision、privacy、license 和 evidence validation 后 MAY 获得 `validated/current` 状态。

## Package Shape

```json
{
  "schema_version": "scenario-package/1.0",
  "scenario_id": "community.example.auth-hardening",
  "version": "1.2.0",
  "title": {"zh-CN": "认证加固"},
  "author": {},
  "license": "...",
  "maestro_revision_range": ">=125c61e8 <next-breaking",
  "cli_support": ["codex", "claude"],
  "entry": "n1",
  "first_command_profile": {},
  "nodes": [],
  "edges": [],
  "closure_policy": {"mode": "conditional"},
  "evidence_refs": [],
  "lineage": {"parent_id": null, "parent_version": null}
}
```

Command node MUST 引用 `command_id`，并 MAY 限制 `variant_ids[]`、args template 与 platform。包内不得复制命令描述作为权威事实；可携带 locale annotation，但必须关联 evidence/ref hash。

## First-Command Contract

社区场景必须声明进入条件，而不是只画第一条边：

```json
{
  "task_goal": ["debug", "review"],
  "required_state": ["source-present"],
  "rigor": ["standard", "formal"],
  "time_budget": ["session", "multi-stage"],
  "cli": ["codex"],
  "entry_command_id": "cmd.maestro-analyze"
}
```

validator MUST 确认 entry command 在声明 CLI/revision 中有 verified variant。若 profile 与 graph entry 不一致，导入 MUST 失败。

## Graph Validation

- entry、node IDs、edge targets 唯一且存在。
- 至少一个 terminal 可达；所有 command nodes SHOULD 可达。
- decision edge 必须有 condition/label/default semantics。
- loop 必须声明 `max_visits`。
- command ID 与 variant constraints 必须在 target snapshot 存在。
- package MUST NOT 使用当前 snapshot 中 `invalid-structure` 的 built-in graph 作为 dependency。
- closure node MUST NOT 被硬编码为 universal mandatory tail；closure policy 应允许 `none`。

`chains/full-lifecycle.json` 的 missing refs SHOULD 成为 malicious/broken fixture：即使包的 JSON schema 合法，也必须因 graph reference validation 被拒绝。

## Trust Levels

| Status | Meaning |
|---|---|
| `unverified` | 已解析但未通过全部验证，只能隔离预览。 |
| `validated` | 对指定 snapshot/CLI 通过 schema 与语义验证。 |
| `current` | validated 且 revision range 覆盖当前 snapshot。 |
| `outdated` | 曾 validated，但 command/variant/source hash 漂移。 |
| `rejected` | 恶意、断边、未知命令、许可/隐私失败。 |

社区权威 MUST 与 built-in 权威分区。下载量、点赞或作者声誉 MAY 影响排序，但 MUST NOT 覆盖兼容性和验证状态。

## Privacy and Safety

导出 MUST 默认剥离：绝对路径、repo remote、环境变量值、session transcript、用户名、token、未声明资产。导入 MUST 拒绝 path traversal、外部执行 payload、未知 URL scheme 与嵌入式凭据。evidence ref 指向仓库源时 SHOULD 使用相对 path + revision + hash。

## Fork and Update

fork MUST 保存 parent ID/version、修改摘要与 evidence delta。上游版本更新时，系统 SHOULD 计算：

- command/variant removed or added。
- branch/terminal changed。
- closure policy changed。
- source hash drift。
- locale stale。

若 entry command 被 tombstone，fork MUST 变为 outdated，不得静默替换为相似命令。

## SME Acceptance Scenarios

1. 合法 package 在 Codex/Claude variant 均存在时 round-trip 无损。
2. 引用 Claude `manage-learn` 被拒绝为 unavailable。
3. 引用 `cmd.maestro` 但未限制 variant 时，预览展示 execution-model differences。
4. graph 复制 `full-lifecycle` 断边时被拒绝。
5. 强制每条 terminal -> harvest 的包被 policy validator 标记为不符合 built-in promotion 条件。
6. revision 升级导致 command hash 变化时状态转 outdated，原版本仍可审计。

