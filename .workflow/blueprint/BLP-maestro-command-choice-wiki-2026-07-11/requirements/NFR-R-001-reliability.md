---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: NFR-R-001
type: non-functional
category: Reliability
priority: Must
status: complete
---
# NFR-R-001: 快照一致性
## Requirement
客户端 MUST 校验 pointer、manifest、schema、分片摘要与完整性后才激活。
## Acceptance Criteria
- [ ] Given 任一校验失败, When 激活, Then MUST 保留 LKG。
- [ ] Given 任意读取, When 加载分片, Then 跨 snapshot hash 混合率 MUST 为 0。
