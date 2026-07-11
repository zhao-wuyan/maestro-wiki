---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-002
type: functional
priority: Must
traces_to: [G-003, G-004, F-002]
status: complete
---
# REQ-002: Command 与 CLI Variant 目录
## Description
目录 MUST 将稳定 Command 身份与平台特定 CLI Variant 分离，并支持搜索、筛选、详情与比较。
## User Story
As a 高频操作者, I want 直接查找适用变体, so that 我不必重复诊断。
## Acceptance Criteria
- [ ] Given 一个 Command, When 查看详情, Then 系统 MUST 展示每个 CLI Variant 的 invocation、参数、资格与证据。
- [ ] Given 选定 CLI, When 搜索, Then 不可用变体 MUST 标为不可操作而非伪装等价。
- [ ] Given 同名异义定义, When 调和, Then 系统 MUST 保持拆分或显式冲突。

