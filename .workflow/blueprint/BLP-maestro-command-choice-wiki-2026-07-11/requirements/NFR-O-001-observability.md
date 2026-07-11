---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: NFR-O-001
type: non-functional
category: Observability
priority: Must
status: complete
---
# NFR-O-001: 可观测性
## Requirement
系统 MUST 记录构建、激活、诊断和导入结构化事件且不得记录私密任务文本。
## Acceptance Criteria
- [ ] Given 关键操作, When 完成或失败, Then 事件 MUST 包含 revision、snapshot hash、policy ID、结果与稳定错误码。
- [ ] Given 私密自由文本, When 记录事件, Then MUST 被排除或不可逆脱敏。
