---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-003
type: functional
priority: Must
traces_to: [G-002, G-003, F-003]
status: complete
---
# REQ-003: 首命令诊断
## Description
诊断器 MUST 基于目标、CLI 与必要的项目状态确定性过滤和排序候选；产品 MUST NOT 执行命令。
## User Story
As a 首次选择者, I want 一个可信首命令, so that 我能正确开始 Maestro 工作流。
## Acceptance Criteria
- [ ] Given 目标与 CLI, When 诊断, Then 结果 MUST 包含一个首选和最多两个备选。
- [ ] Given 资格不足或证据阻塞, When 排序, Then 候选 MUST 被排除并记录理由。
- [ ] Given 两轮追问后仍低置信, When 输出, Then 系统 MUST 进入比较态而非继续追问。

