---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: EPIC-004
priority: Should
mvp: true
size: XL
requirements: [REQ-009, REQ-010, REQ-011, NFR-U-001]
architecture: [ADR-003, ADR-004]
dependencies: [EPIC-003]
status: complete
---
# EPIC-004: 基准、有界场景图与知识闭环
## Stories
### STORY-004-001: 诊断基准治理
- [ ] 双重标注、裁决和受保护 holdout 可审计。
- [ ] 策略变更运行回归并生成 policy ID。
**Size**: L | **Traces**: REQ-011
### STORY-004-002: 有界图与线性等价
- [ ] 构建门禁验证节点 12、深度 6、扇出 3。
- [ ] 图与线性视图信息等价且全键盘可用。
**Size**: L | **Traces**: REQ-009
### STORY-004-003: 条件知识闭环
- [ ] 终态在三种命令与无建议间确定性选择。
- [ ] 用户可跳过，路径不得强制尾链。
**Size**: M | **Traces**: REQ-010
