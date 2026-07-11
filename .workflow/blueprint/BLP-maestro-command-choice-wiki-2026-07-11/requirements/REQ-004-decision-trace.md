---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: REQ-004
type: functional
priority: Must
traces_to: [G-002, G-004, F-003]
status: complete
---
# REQ-004: DecisionTrace 与比较解释
## Description
每次诊断 MUST 产生版本化 DecisionTrace，统一驱动结果解释、比较、场景聚焦与测试重放。
## User Story
As a 用户, I want 看见推荐和排除理由, so that 我能判断是否采纳。
## Acceptance Criteria
- [ ] Given 诊断完成, When 查看依据, Then MUST 显示匹配信号、排除项、未知项、策略版本和 snapshot hash。
- [ ] Given 切换比较或场景, When 导航, Then 所有视图 MUST 使用同一 DecisionTrace。
- [ ] Given 重放相同输入, When 策略与快照相同, Then 输出 MUST 一致。

