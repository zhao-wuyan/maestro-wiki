---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: EPIC-003
priority: Must
mvp: true
size: XL
requirements: [REQ-003, REQ-004, NFR-P-001, NFR-O-001]
architecture: [ADR-003]
dependencies: [EPIC-002]
status: complete
---
# EPIC-003: 确定性诊断与 DecisionTrace
## Stories
### STORY-003-001: 资格过滤与 1+2 结果
- [ ] 先过滤不可用 CLI Variant，再排序。
- [ ] 只输出一个首选和最多两个备选，绝不执行命令。
**Size**: L | **Traces**: REQ-003
### STORY-003-002: 比较降级
- [ ] 最多两轮追问。
- [ ] 低置信或无明显领先进入 COMPARE/NO_MATCH。
**Size**: M | **Traces**: REQ-003
### STORY-003-003: DecisionTrace 重放
- [ ] trace 包含 profile、过滤、信号、策略和 snapshot hash。
- [ ] 相同输入与版本重放完全一致。
**Size**: M | **Traces**: REQ-004
### STORY-003-004: 跨视图解释状态
- [ ] 目录、比较、场景和证据使用同一 trace。
- [ ] 导航不丢失选择和未知项。
**Size**: M | **Traces**: REQ-004
