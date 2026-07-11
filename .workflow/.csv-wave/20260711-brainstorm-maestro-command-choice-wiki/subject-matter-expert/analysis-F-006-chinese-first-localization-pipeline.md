# F-006 Chinese-first Localization Pipeline

## Decision

`zh-CN` MUST 是默认解释层，但命令名、invocation、参数、flag、文件路径、JSON key、error code 与 RFC 2119 关键词 MUST 保持技术原文。翻译对象 SHOULD 是稳定的行为 clause 和产品解释，不是整份源文件的无差别副本。

## Translatable Units

| Unit | Example key | Translation rule |
|---|---|---|
| Common intent | `command.maestro.intent.summary` | 可跨 CLI 共享，但只能描述共同语义。 |
| Variant behavior | `variant.maestro.codex.execution_model` | MUST 按 platform/surface 分开。 |
| Use when / avoid when | `command.grill.use_when` | 绑定具体 source clauses 与 revision。 |
| Branch label | `scenario.quality_loop.edge.review_blocked` | 保留原 predicate 下钻。 |
| Prerequisite | `command.milestone_audit.requires_milestone` | 由 variant/state evidence 驱动。 |
| Conflict explanation | `conflict.manage_learn.migration` | MUST 显示 status，不可翻成确定事实。 |
| Closure rationale | `closure.spec_add.stable_rule` | 绑定 policy version 与 evidence refs。 |

## Hash and Review Contract

```json
{
  "message_key": "command.analyze.use_when",
  "locale": "zh-CN",
  "source_clause_ids": ["src:...#purpose", "src:...#invariants/10"],
  "translation_source_hash": "sha256:...",
  "source_revision": "125c61e8...",
  "status": "reviewed|draft|stale|blocked-conflict",
  "reviewer": "...",
  "reviewed_at": "..."
}
```

source clause hash 变化后，译文 MUST 立即 stale。若 source field 进入 `conflicted`，译文 SHOULD 进入 `blocked-conflict`，并显示各 variant/observation，而不是自动挑选一侧。

## Concrete Freshness Example

`guide/maestro-workflow-diagnosis.md:58-60` 在 2026-06-23 声称 `_intent-map.json` 没有 grill、blueprint、analyze-macro。pinned revision 的 `chains/_intent-map.json` 已明确包含这三个 pattern。该 guide clause MAY 保留为历史诊断，但其“当前事实”翻译 MUST 标 stale。产品 SHOULD 显示“历史观察，已被 revision 125c61e8 的源数据取代”。

## Chinese Differentiation Vocabulary

中文说明 MUST 使用稳定、非同义堆叠的动词：

| Command | Preferred Chinese verb | Avoid conflation |
|---|---|---|
| `maestro-next` | 选择一个下一命令 | 不称为“自动工作流” |
| `maestro` | 编排固定/已选命令链 | 不称为“单命令推荐” |
| `maestro-ralph` | 自适应推进并重判链路 | 不称为普通固定 pipeline |
| `maestro-grill` | 质证、压力测试已有主张 | 不称为发散 brainstorm |
| `maestro-brainstorm` | 发散、多角色综合 | 不称为证据化技术评估 |
| `maestro-analyze` | 调查、评分、形成判断 | 不称为正式 PRD 生成 |
| `maestro-blueprint` | 生成正式规格包 | 不称为执行计划 |
| `maestro-plan` | 形成可执行任务合同 | 不称为产品规格 |
| `manage-learn` | 记录单条洞察 | 不称为学习分析或批量回收 |
| `manage-harvest` | 批量提取、去重、路由产物知识 | 不称为简单 note capture |

## Search

索引 MUST 同时包含：

- 中文标题、摘要、use/avoid terms。
- 英文 command/skill name。
- invocation (`$maestro-next`, `/maestro-next`)。
- flags、aliases 与 error codes。
- 拼音首字母 MAY 用作辅助，但不得影响 canonical identity。

“学习”查询 SHOULD 区分三类结果：

1. 学习/理解代码 -> `maestro-learn` / `learn-*`。
2. 记录一条洞察 -> `manage-learn` 或平台替代。
3. 捕获 session/template/recipe/insight knowhow -> `manage-knowhow-capture`。

## Fallback Rules

- stale translation: 显示标记后的最新源文 + 旧译文，MAY 继续浏览。
- missing translation: 显示源文，MUST 保留技术 token。
- conflicted semantics: 显示对照表，MUST NOT 生成单一确定性摘要。
- missing CLI variant: 中文文案必须说“该平台不可用”，不能只隐藏按钮。

## Acceptance Tests

1. `$`、`/`、flag 和 command case 不被翻译。
2. Codex/Claude `maestro` execution model 使用不同 message keys。
3. source clause hash 改变只让相关翻译 stale。
4. stale diagnosis guide 不再以“当前”状态出现。
5. “学习”“记录洞察”“回收产物”搜索返回分组结果。
6. 最长中文解释在移动端不覆盖 command name 或 status badge。

