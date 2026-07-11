---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-007
type: functional
priority: Must
status: complete
---
# REQ-007: 快照更新与 LKG 恢复
## User Story
As a 运维者, I want 原子更新与回退, so that 用户始终读取完整快照。
## Acceptance Criteria
- [ ] Given 新快照验证失败, When 更新, Then MUST 保留 Last Known Good 且不得混合分片。
- [ ] Given 失败, When 查看状态, Then MUST 显示拒绝原因、旧修订与年龄。
