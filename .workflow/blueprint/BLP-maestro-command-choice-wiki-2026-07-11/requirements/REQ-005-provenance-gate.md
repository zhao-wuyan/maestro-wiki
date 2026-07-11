---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-005
type: functional
priority: Must
traces_to: [G-001, G-004, F-005]
status: complete
---
# REQ-005: 字段证据与 Publication Gate
## Description
内置事实 MUST 具有 EvidenceRef；Evidence Status、Authority Tier 与 Release Severity MUST 独立版本化。
## User Story
As a 维护者, I want 字段级证据和门禁, so that 未验证事实不会发布。
## Acceptance Criteria
- [ ] Given 内置关键字段无证据, When 验证, Then 发布 MUST 被阻止。
- [ ] Given 多来源冲突, When 调和, Then 全部观察与选值规则 MUST 被保留。
- [ ] Given 用户查看推荐, When 打开证据, Then MUST 能定位路径、修订、哈希和位置。

