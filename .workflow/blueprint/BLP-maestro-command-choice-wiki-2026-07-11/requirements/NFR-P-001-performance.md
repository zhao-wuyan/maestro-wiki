---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: NFR-P-001
type: non-functional
category: Performance
priority: Must
status: complete
---
# NFR-P-001: 本地交互性能
## Requirement
搜索 p95 MUST <=200ms，诊断 p95 MUST <=500ms（1,000 Command、常规桌面设备）。
## Acceptance Criteria
- [ ] Given 1,000 Command, When 搜索, Then p95 MUST <=200ms。
- [ ] Given 冷启动, When 首次可交互, Then SHOULD <=2s。
