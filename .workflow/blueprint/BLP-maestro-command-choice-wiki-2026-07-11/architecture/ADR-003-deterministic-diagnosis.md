---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: ADR-003
status: Accepted
traces_to: [REQ-003, REQ-004, REQ-011, NFR-P-001, NFR-U-001, NFR-O-001]
date: 2026-07-11
---
# ADR-003: 本地确定性诊断与 DecisionTrace
## Decision
诊断 MUST 先按 CLI Variant 和前置条件硬过滤，再对剩余候选排序；每次结果生成 DecisionTrace。无候选进入 NO_MATCH，低置信进入 COMPARE。
## Alternatives
| Option | Pros | Cons |
|---|---|---|
| Deterministic local (chosen) | 可解释、离线、可测试 | 需治理规则 |
| LLM-only | 灵活 | 不稳定、难审计 |
| keyword match | 简单 | 忽略生命周期与资格 |
## Evidence
- `REQ-003`, `REQ-004`, `REQ-011`
- `.workflow/specs/architecture-constraints.md` CLI Variant Axis
- AGY verdict C: accept
