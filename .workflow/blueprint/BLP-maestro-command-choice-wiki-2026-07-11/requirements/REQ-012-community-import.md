---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-012
type: functional
priority: Could
status: complete
---
# REQ-012: 社区场景包本地导入
## User Story
As a 社区用户, I want 安全本地导入, so that 外部内容不能污染内置数据。
## Acceptance Criteria
- [ ] Given 超限资源、危险 URL、路径穿越、许可不明或不兼容, When 验证, Then MUST 使用稳定错误码拒绝。
- [ ] Given 合法包, When 往返导出, Then 谱系 MUST 保留。
- [ ] Given 任意包, When 预览, Then 产品 MUST NOT 执行其命令。
