---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: EPIC-002
priority: Must
mvp: true
size: L
requirements: [REQ-002, REQ-006, REQ-008, NFR-P-001, NFR-U-001]
architecture: [ADR-002]
dependencies: [EPIC-001]
status: complete
---
# EPIC-002: CLI Variant 目录与中文检索
## Stories
### STORY-002-001: Command/Variant 分离
- [ ] 详情展示各 variant 的 invocation、参数、资格和证据。
- [ ] 同名异义保持拆分或冲突。
**Size**: M | **Traces**: REQ-002
### STORY-002-002: 双语搜索与资格状态
- [ ] 中英文查询命中同一 Command。
- [ ] 不可用 variant 显式不可操作。
**Size**: M | **Traces**: REQ-002, REQ-006
### STORY-002-003: 中文新鲜度
- [ ] 技术 token 保留原文。
- [ ] source hash 改变使对应消息 stale。
**Size**: S | **Traces**: REQ-006
### STORY-002-004: 专家旁路与状态恢复
- [ ] 首屏可直接搜索。
- [ ] Back 恢复查询、过滤和滚动位置。
**Size**: M | **Traces**: REQ-008
