---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-001
type: functional
priority: Must
traces_to: [G-001, F-001]
status: complete
---
# REQ-001: 可信快照构建与激活
## Description
构建器 MUST 从固定 `maestro-flow` 修订发现、解析、规范化、调和和验证来源，并发布内容寻址的 Trusted Snapshot。
## User Story
As a 内容维护者, I want 可重放的可信快照, so that 用户事实始终可审计。
## Acceptance Criteria
- [ ] Given 相同修订、schema、解析器与策略, When 重复构建, Then 语义哈希 MUST 完全一致。
- [ ] Given 关键字段缺失或冲突, When 执行发布, Then Publication Gate MUST 阻止激活并保留报告。
- [ ] Given 构建成功, When 激活, Then manifest MUST 列出全部分片摘要和来源修订。

