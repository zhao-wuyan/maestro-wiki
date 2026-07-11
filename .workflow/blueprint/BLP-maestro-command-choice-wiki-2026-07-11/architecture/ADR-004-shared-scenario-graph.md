---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: ADR-004
status: Accepted
traces_to: [REQ-009, REQ-012, REQ-013, NFR-S-001]
date: 2026-07-11
---
# ADR-004: 共享 ScenarioGraph 与隔离权威
## Decision
内置与已验证社区包 MAY 使用同一 ScenarioGraph 类型和渲染器，但 MUST 保持 namespace、Authority Tier 与 lineage 隔离；图和线性视图 MUST 同源。公共写控制面后置。
## Alternatives
| Option | Pros | Cons |
|---|---|---|
| Shared typed graph (chosen) | 一致验证与可访问性 | 需严格隔离 |
| Separate schemas | 强隔离 | 重复与漂移 |
| Unrestricted editor | 灵活 | 超出边界且风险高 |
## Evidence
- `REQ-009`, `REQ-012`, `REQ-013`, `NFR-S-001`
- Upstream system architect G-003/S-004; AGY verdict D: accept

