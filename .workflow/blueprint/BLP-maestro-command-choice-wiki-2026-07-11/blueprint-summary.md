---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
document_type: blueprint-summary
status: complete
generated_at: 2026-07-11T19:50:00+08:00
---
# Maestro Command Choice Wiki Blueprint

## Outcome
一个独立、中文优先、只读的 Maestro Flow 命令决策平台：从固定源码修订生成 Trusted Snapshot，通过 CLI Variant 目录、确定性诊断、DecisionTrace 和有界 ScenarioGraph 给出可解释的首命令与有限后续路径。

## Scope
- MVP：可信快照、字段证据、目录/搜索、中文新鲜度、首命令诊断、DecisionTrace、诊断基准、有界场景图、条件知识闭环。
- 非 MVP：社区包本地安全导入。
- 明确延后：公共账号、在线发布、审核控制面与排名。

## Architecture
Static-first build/read split；不可变内容寻址快照；原子 channel pointer 与 LKG；构建期适配器摄取；本地确定性诊断；内置与社区共享类型但隔离 namespace、Authority Tier 和 lineage。

## Package
- 13 functional requirements + 6 NFRs
- 4 accepted ADRs
- 5 Epics + 18 Stories
- Readiness: **94% Pass**

## Next
推荐运行 `$maestro-flow:maestro-roadmap --from blueprint:BLP-maestro-command-choice-wiki-2026-07-11`。

