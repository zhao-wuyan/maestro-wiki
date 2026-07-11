---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: NFR-S-001
type: non-functional
category: Security
priority: Must
status: complete
---
# NFR-S-001: 不可信内容安全
## Requirement
导入器 MUST 限制资源、URL、路径与许可。
## Acceptance Criteria
- [ ] Given 恶意 fixture, When 导入, Then MUST 原子拒绝且不得污染内置命名空间。
- [ ] Given 拒绝, When 返回, Then MUST 提供稳定错误码。
