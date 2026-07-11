---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: EPIC-005
priority: Could
mvp: false
size: L
requirements: [REQ-012, REQ-013, NFR-S-001]
architecture: [ADR-004]
dependencies: [EPIC-004]
status: complete
---
# EPIC-005: 社区包导入与控制面边界
## Stories
### STORY-005-001: Quarantine 验证
- [ ] 包在隔离区校验大小、路径、URL、许可、兼容和图边界。
- [ ] 失败原子删除并返回稳定错误码；不得执行命令。
**Size**: L | **Traces**: REQ-012
### STORY-005-002: 谱系往返
- [ ] 合法包导入导出保持 namespace、authority 和 lineage。
- [ ] 不得提升为内置权威。
**Size**: M | **Traces**: REQ-012
### STORY-005-003: 公共控制面边界
- [ ] MVP 无账号、在线发布、审核或排名依赖。
- [ ] 未来接口不得侵入内置静态读取。
**Size**: S | **Traces**: REQ-013
