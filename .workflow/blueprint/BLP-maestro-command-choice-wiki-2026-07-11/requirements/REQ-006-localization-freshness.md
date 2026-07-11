---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-006
type: functional
priority: Must
traces_to: [G-006, F-006]
status: complete
---
# REQ-006: 中文优先与翻译新鲜度
## Description
产品 MUST 默认提供中文解释，并 MUST 保留 command、argument、path 与 sigil 等技术 token 原文。
## User Story
As a 中文用户, I want 新鲜且一致的中文内容, so that 我无需牺牲技术准确性。
## Acceptance Criteria
- [ ] Given 源字段 hash 改变, When 构建 locale, Then 受影响消息 MUST 标记 stale。
- [ ] Given 翻译缺失, When 展示, Then SHOULD 回退到标记后的源内容。
- [ ] Given 中英文搜索, When 查询, Then MUST 命中同一稳定实体。

