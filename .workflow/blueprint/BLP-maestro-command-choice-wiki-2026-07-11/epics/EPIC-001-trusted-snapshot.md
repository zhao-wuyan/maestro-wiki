---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: EPIC-001
priority: Must
mvp: true
size: XL
requirements: [REQ-001, REQ-005, REQ-007, NFR-R-001, NFR-M-001, NFR-O-001]
architecture: [ADR-001, ADR-002]
dependencies: []
status: complete
---
# EPIC-001: 可信快照构建与原子发布
## Stories
### STORY-001-001: 可重放构建
As a 内容维护者, I want 固定修订构建, so that 快照可审计。
- [ ] 相同修订、schema、解析器和策略产生相同语义哈希。
- [ ] manifest 包含修订、版本、策略和分片摘要。
**Size**: M | **Traces**: REQ-001
### STORY-001-002: 字段级证据
As a 审计者, I want EvidenceRef, so that 每个关键事实可定位。
- [ ] 证据含路径、修订、哈希和位置。
- [ ] 三个信任维度独立存储。
**Size**: M | **Traces**: REQ-005
### STORY-001-003: Publication Gate
As a 发布者, I want 阻止无证据与冲突事实, so that 快照可信。
- [ ] 阻塞项导致构建拒绝并生成报告。
- [ ] 未标记字段不得静默发布。
**Size**: M | **Traces**: REQ-005
### STORY-001-004: 原子激活与 LKG
As a 运维者, I want 原子切换和回退, so that 客户端不混分片。
- [ ] channel pointer 仅指向完整快照。
- [ ] 激活失败保留 LKG 并显示诊断。
**Size**: L | **Traces**: REQ-007
