---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: ADR-001
status: Accepted
traces_to: [REQ-001, REQ-007, NFR-P-001, NFR-R-001, NFR-O-001]
date: 2026-07-11
---
# ADR-001: 不可变快照、原子指针与 LKG
## Context
来源与生成目录会漂移，客户端不能混合不同修订的事实。
## Decision
所有读取资产 MUST 内容寻址；channel pointer 仅原子指向完整验证快照；失败 MUST 保留 Last Known Good。
## Alternatives
| Option | Pros | Cons |
|---|---|---|
| Immutable snapshot (chosen) | 可重放、可缓存、可回滚 | 构建与存储成本 |
| 在线逐项读取 | 新鲜 | 不一致、依赖运行时 |
| 可变 latest 目录 | 简单 | 缓存与分片竞态 |
## Consequences
客户端必须按 snapshot hash 请求全部分片；发布流程承担一致性门禁。
## Evidence
- `REQ-001`, `REQ-007`, `NFR-R-001`
- `.workflow/specs/architecture-constraints.md` Trusted Read Loop
- AGY Gemini 3.5 Flash verdict A: accept
