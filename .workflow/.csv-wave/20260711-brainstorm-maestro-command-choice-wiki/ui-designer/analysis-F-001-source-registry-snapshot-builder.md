# F-001 Source Registry & Snapshot Builder

[Back to UI analysis](analysis.md) | Related: [F-005](analysis-F-005-provenance-conflict-freshness.md), [F-006](analysis-F-006-chinese-first-localization-pipeline.md)

## UI Decision

Treat the snapshot builder as a trust substrate with two disclosure levels. Normal users MUST see a compact current-data identity and health summary; maintainers MUST receive a dedicated inspection surface for source-family coverage, parser diagnostics, deterministic replay, diffs, and release blocking. Build internals MUST NOT dominate diagnosis or catalog work.

## Primary Jobs

| User | Job | Success state |
|---|---|---|
| Command chooser | Confirm that recommendations use a current, verified Maestro revision. | A compact control states revision, freshness, and whether degraded data affects the current fact. |
| Maintainer | Decide whether a candidate snapshot can publish. | Coverage, errors, warnings, conflicts, tombstones, and hash replay are visible and actionable. |
| Reviewer | Compare a candidate with the stable channel. | Semantic additions, removals, parser-caused changes, and unexplained coverage drops are grouped. |

## Surface Anatomy

1. **Global snapshot control:** Utility-bar button labelled `数据版本`, followed by short revision and icon/text state such as `125c61e8 · 已验证`. It opens a compact popover with snapshot hash, source revision, build date, parser bundle, warnings, and `查看构建详情`.
2. **Snapshot details header:** Stable/candidate channel, immutable content hash, source revision, schema/parser/policy versions, last promotion, and rollback target. Copy actions use icon buttons with tooltips.
3. **Coverage band:** Six source-family rows for chains, Codex skills, Claude commands, Claude skills, workflows, and guides. Each row shows discovered, parsed, normalized, published, failed, and delta counts.
4. **Pipeline stage rail:** `发现 -> 解析 -> 规范化 -> 对账 -> 验证 -> 发布`. Each stage uses icon + text + count. Selecting a stage filters diagnostics without changing page layout.
5. **Diagnostics table:** Severity, code, source family, repository-relative path, affected entity, message, and evidence link. Raw console output is secondary and MAY be downloadable.
6. **Determinism panel:** First/second build digest, policy/parser identity, mismatch field, and compare action. A matching run says `内容哈希一致`; it does not use an ambiguous green dot.

## States and Interaction

| State | Presentation | Required action |
|---|---|---|
| Building | Fixed-geometry skeleton rows and stage-specific progress text. | Announce completion/failure through a polite live region; do not continuously announce count changes. |
| Verified | Check-circle + `可发布` or `当前稳定版`; source revision and content hash remain copyable. | Promotion is available only to authorized maintainers. |
| Degraded | Alert icon + `可浏览，存在警告`; list affected feature/field coverage. | Normal users can continue when the affected fact is not blocked. |
| Blocked | Octagon/alert + `阻止发布`; primary blocker summary appears before warning totals. | Focus moves to the blocker summary only after an explicit publish attempt. |
| Non-deterministic | `重复构建哈希不一致`; show the first differing artifact and volatile field candidate. | No publish action; compare is primary. |
| Rollback | Confirmation dialog names source and target hashes and affected channel only. | Rollback changes the pointer, not artifact data. |

Hover MAY reveal a one-line source-family explanation, but the same text MUST be available from a visible info button on touch and by keyboard focus. Tables switch to labelled stacked rows below 768px; stage filters become a horizontally scrollable tablist with 44px targets, while the page itself MUST NOT horizontally scroll.

## Data-to-UI Contract

The UI requires `source_revision`, `content_hash`, `schema_version`, parser/policy hashes, stage status, coverage by source family, warning/error counts, excluded entities, tombstones, artifact digests, and stable/candidate diff. Missing fields MUST render as `缺失` and MUST NOT collapse into zero.

The global control uses only the stable snapshot currently loaded by the client. Candidate data MUST NOT leak into catalog or diagnosis until promotion. Repository paths displayed to users are normalized and relative; machine-local absolute paths are never shown as canonical evidence.

## Acceptance Cues

- A user can identify the active revision and trust state from any page in one interaction.
- A maintainer can locate the source family responsible for a coverage drop without reading raw logs.
- Same-revision replay mismatch is visually blocking and cannot be mistaken for a warning.
- Status uses text and icon in addition to color, focus order follows the pipeline, and reduced motion disables progress animation.
- The snapshot screen remains dense and work-focused; it MUST NOT become a dashboard of decorative metric cards.

## Evidence

- [Session guidance sections 1, 5, 7, and F-001](../guidance-specification.md) require a pinned, replayable, multi-source snapshot and machine-readable diagnostics.
- [Design research: Repository Evidence and Reliability findings](../design-research.md) supplies the source-family counts and stale-inventory risk.
- [DESIGN.md: Application Shell, Inputs, Elevation, and Do/Don't](../../../impeccable/DESIGN.md) requires flat hierarchy, explicit state, familiar controls, and no decorative card wall.
- [Product Manager F-001](../product-manager/analysis-F-001-source-registry-snapshot-builder.md) makes reproducibility and visible parse failures a P0 release gate.

