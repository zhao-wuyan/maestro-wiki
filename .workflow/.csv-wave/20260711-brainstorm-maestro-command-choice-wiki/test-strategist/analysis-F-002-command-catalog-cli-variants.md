# F-002 Test Strategy: Command Catalog & CLI Variants

## 1 Quality Objective

F-002 MUST let users inspect shared command intent without losing platform truth. A Command Entity MAY aggregate common semantics, but every Codex skill, Claude command and Claude skill MUST remain a separately testable CLI Variant. The catalog MUST NOT infer a missing platform implementation from a same-name file elsewhere.

## 2 Core Fixtures

| Fixture | Why it matters | Expected result |
|---|---|---|
| Codex/Claude `maestro-next` | Same concept, different discovery and invocation (`$skill` versus `Skill()`) | One entity only if semantic identity evidence supports it; two variants with distinct invocation, tools and constraints. |
| Codex/Claude skill `team-coordinate` | Same name but CSV-wave versus dynamic team-worker architecture | Variants retain separate execution model, state path and tool surface; no field overwrites the other. |
| Codex `manage-learn` with no Claude command | Platform absence | Claude variant is explicitly unavailable; no fabricated `/manage-learn`. |
| `spec-add` and `manage-harvest` on multiple surfaces | Cross-platform overlap | Shared intent plus independently evidenced arguments/availability. |
| Duplicate name with different purpose | Identity collision | Two command IDs or an unresolved split conflict, never filename-only merge. |
| Rename with stable identity mapping | URL continuity | Old alias resolves to canonical detail URL; tombstone/redirect retains evidence. |

## 3 Contract and Integration Tests

### 3.1 Identity and Reconciliation

- `command_id` uniqueness and persisted identity-map references MUST be 100% valid.
- Same-name/same-semantics fixtures SHOULD merge only common fields; platform-specific arguments, tools, side effects and execution model stay in `variants[]`.
- Same-name/different-semantics fixtures MUST split or remain `conflicted`; test output MUST retain every observation and resolution rule.
- Case, hyphen and alias mutations MUST NOT create accidental duplicates, but MAY create aliases only when evidence or an authored identity decision exists.
- Deleting a variant MUST create an unavailable/tombstone state while preserving the command URL and previous evidence.

### 3.2 Variant Completeness

For every published variant, assert non-empty `platform`, `surface`, `invocation`, `availability`, `source_path`, `source_revision`, `content_hash` and `parser_version`. `argument_hint`, constraints and effects MAY be unknown only with `status: missing`; the UI MUST NOT show guessed values.

Contract tests MUST compare normalized variants back to their source:

- Codex skill frontmatter and `<purpose>/<invariants>` clauses.
- Claude command YAML sequence-form tools and `Skill()` behavior.
- Claude skill nested resource references and role files.
- Absence in a surface is a tested fact, not an extraction error unless the registry requires that surface.

### 3.3 Search, Filter and Compare

- Search MUST find each command by Chinese title/alias, English canonical name and exact invocation; technical tokens retain case and punctuation.
- Filters for intent, lifecycle, CLI, complexity, prerequisites and trust state MUST compose deterministically and preserve a stable URL.
- CLI segmented controls MUST keep unsupported choices visible as labelled unavailable states where comparison is useful.
- Compare MUST allow up to three commands and expose differences in intent, prerequisites, expected artifacts, invocation, CLI availability, trust and evidence. Equal fields SHOULD collapse only when values and status are equal.
- Sorting MUST be stable across rebuilds with the same snapshot; popularity MUST NOT outrank compatibility or trust for authoritative results.

### 3.4 Accessibility and Responsive Behavior

- Catalog rows, filters, compare tray and copy actions MUST be keyboard reachable with visible focus and accessible names.
- Status and CLI MUST use text/icon semantics, not color alone.
- At 200% text zoom and mobile width, longest command names MUST wrap without obscuring invocation or row actions.
- Copy invocation MUST announce success without moving focus; unavailable variants MUST explain why through programmatically associated text.

## 4 Compatibility and Release Gates

| Gate | Target |
|---|---|
| Published command with >=1 evidenced variant | 100% |
| Published variant required fields/evidence | 100% |
| False cross-CLI variant synthesis | 0 |
| Broken stable command URLs after rename/removal | 0 |
| Search recall by canonical name and invocation | 100% |
| Critical catalog/compare axe findings | 0 |

Snapshot compatibility tests MUST load the current schema and every declared supported minor. Unknown schema major MUST fail closed with an upgrade message. A client MUST NOT combine catalog shards from different snapshot hashes.

## 5 User Task Tests

Novice script: find a command for a stated task, identify whether it is usable in Codex, compare one alternative, and state one prerequisite. Frequent-user script: search by invocation, apply CLI/lifecycle filters, compare three candidates and deep-link to evidence. Success requires a supported invocation and correct explanation; finding a similarly named but wrong variant is a critical failure.

Repository evidence: `.codex/skills/maestro-next/SKILL.md`, `.claude/commands/maestro-next.md`, both `team-coordinate/SKILL.md` files, and the 8-name cross-skill overlap at the pinned revision. Node-RED's separation of nodes, flows and collections supports keeping atomic commands distinct from scenarios and curated collections.

