---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: NFR-M-001
type: non-functional
category: Maintainability
priority: Should
status: complete
---
# NFR-M-001: 版本化契约
## Requirement
schema、解析器、调和规则、诊断策略和 locale bundle MUST 独立版本化。
## Acceptance Criteria
- [ ] Given breaking schema, When 消费, Then MUST 拒绝不支持的 major version。
- [ ] Given 生成镜像, When 审计, Then MUST 可追溯到 canonical 来源。
