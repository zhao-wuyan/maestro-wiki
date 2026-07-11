# Pinned Source Findings and Fixture Register

Baseline: `maestro-flow@125c61e8fbc4415a4d96342b0903d55a3ce8428b`. These observations were verified in the working tree on 2026-07-11 and SHOULD be copied as minimal fixtures rather than altered in place.

| Fixture ID | Verified source observation | Expected test use |
|---|---|---|
| `SRC-COUNT-001` | 78 directories under `.codex/skills`, 45 under `.claude/skills`, 65 Markdown files under `.claude/commands`, 13 named graph JSON files, 38 `chains/singles/*.json`, and 50 `_intent-map.json` patterns. | Full-revision discovery baseline and unexplained coverage-drop gate. |
| `SRC-SCHEMA-001` | All 53 JSON files under `chains/` and `chains/singles/` reference schema paths that do not resolve in the pinned tree: 14 `./chain-graph.schema.json`, 38 `../chain-graph.schema.json`, and one `intent-map.schema.json`. | Missing-schema diagnostics; adapters MUST still parse bytes but validators MUST NOT claim schema-verified status. |
| `GRAPH-REF-001` | `chains/full-lifecycle.json` has three dangling targets: `check_review -> fix_plan`, `debug -> fix_execute`, and `check_audit -> fix_plan`. | Real negative graph fixture; publication MUST reject/quarantine it and list all three failures. |
| `GRAPH-LOOP-001` | `chains/quality-loop.json` contains bounded revisit nodes: `debug.max_visits = 2` and `re_execute.max_visits = 3`, with a reachable `done` terminal. | Positive cyclic-graph fixture and max-visits preservation test. |
| `GRAPH-VALIDATOR-001` | `src/coordinator/graph-loader.ts` checks required fields, entry and direct references, while product rules also require reachability, depth, fan-out and cycle boundedness. | Regression comparison demonstrating why the wiki validator has broader invariants. |
| `ROUTE-FIRST-001` | `src/coordinator/intent-router.ts` evaluates patterns in order, returns the first matching route, and falls back to `singles/quick`; `_intent-map.json` has 50 patterns. | Candidate-evidence fixture; user diagnosis MUST add profile/state/CLI/trust filters and mark fallback low confidence. |
| `CLI-NEXT-001` | Codex `maestro-next` discovers `--platform codex` skills and invokes `$skill`; Claude `maestro-next` invokes `Skill()` from its command surface. | Same command concept with separate CLI variants, invocation and validation behavior. |
| `CLI-TEAM-001` | Codex `.codex/skills/team-coordinate/SKILL.md` uses `spawn_agents_on_csv` and `.workflow/.csv-wave/`; Claude `.claude/skills/team-coordinate/SKILL.md` uses dynamic `team-worker`, `TeamCreate`/`Agent`, and `.workflow/.team/`. | Same-name/different-execution reconciliation fixture; variants MUST NOT be merged semantically. |
| `CLI-ABSENCE-001` | `manage-learn` exists as a Codex skill but no `.claude/commands/manage-learn.md` exists; `manage-harvest` and `spec-add` have Codex and Claude surfaces. | Platform-absence, closure-policy and unavailable-invocation tests. |
| `FRONTMATTER-001` | Codex skills use scalar `allowed-tools` in representative files; Claude commands use YAML sequences. All 78 Codex `SKILL.md` files include `name`, `description`, and `argument-hint`. | YAML-shape compatibility and required-key extraction tests. |
| `ENCODING-001` | Markdown source families in the pinned checkout use CRLF and no UTF-8 BOM, while content contains Chinese, English and technical tokens. | Add LF, BOM, invalid UTF-8 and Unicode-normalization mutations; semantic parse SHOULD remain stable or fail explicitly. |
| `STALE-INVENTORY-001` | `spec/inventory.json` metadata says `generated_at: 2026-03-15`, contains `D:/maestro2/...` machine-local directories, and totals 29 commands/19 skills. | Stale-source rejection, absolute-path sanitization and coverage-conflict tests. |
| `DOCS-COVERAGE-001` | `docs-site/prebuild.js` copies Claude commands, Claude skills and guides but does not copy `.codex/skills`. | Secondary-source coverage drift fixture; docs-site output MUST NOT be canonical. |
| `DOCS-MANUAL-001` | `docs-site/src/client/pages/QuickStartPage.tsx` embeds command and scenario metadata, including a universal harvest tip. | Manual metadata drift and topology/closure conflict fixture. |
| `SOURCE-CONFLICT-001` | `chains/full-lifecycle.json` ends at task/milestone completion while coordinator documentation may append harvest-like knowledge steps. | Field-level conflict and closure-overlay test; graph topology MUST remain unchanged. |

## Fixture Handling Rules

- Each fixture MUST record source path, revision, git blob hash, extracted line/span and license context.
- Minimal copies SHOULD preserve the triggering structure while removing unrelated content.
- Raw source bytes and expected normalized output MUST be stored separately.
- A fixture update MUST show the previous and new semantic diff; maintainers MUST NOT overwrite a failing fixture merely to make CI green.
- Fuzz-discovered counterexamples MAY become permanent fixtures after minimization and security review.
