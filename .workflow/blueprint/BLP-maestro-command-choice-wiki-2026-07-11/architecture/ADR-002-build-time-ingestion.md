---
session_id: BLP-maestro-command-choice-wiki-2026-07-11
id: ADR-002
status: Accepted
traces_to: [REQ-002, REQ-005, NFR-M-001]
date: 2026-07-11
---
# ADR-002: 构建期摄取与字段级证据
## Decision
浏览器 MUST NOT 解析仓库 Markdown；独立适配器在构建期产生 observation，调和器保留全部观察、选值规则和三条正交信任维度。
## Alternatives
| Option | Pros | Cons |
|---|---|---|
| Build-time adapters (chosen) | 确定、快速客户端 | 适配器维护 |
| Browser parsing | 无预构建 | 慢且不安全 |
| docs-site inventory only | 简单 | 已证实漂移 |
## Evidence
- `maestro-flow/.codex/skills/*/SKILL.md`, `workflows/*.md`, `src/cli.ts`
- `REQ-002`, `REQ-005`; AGY verdict B: accept

