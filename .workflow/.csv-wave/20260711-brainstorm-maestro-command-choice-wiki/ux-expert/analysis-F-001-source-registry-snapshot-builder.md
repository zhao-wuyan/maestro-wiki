# F-001 UX Analysis: Source Registry & Snapshot Builder

[Back to UX index](analysis.md)

## UX Decision

The snapshot builder is a trust service, not the primary user journey. The product MUST start from the latest published snapshot and MUST keep the last valid snapshot usable when a newer build is blocked. It MUST NOT show an empty graph, empty catalog, or zero-result diagnosis as if source discovery had succeeded.

## User Journey

The default shell shows one compact trust line: source revision, build age, publication state, and any user-relevant warning count. A user who opens it sees a trust drawer with:

1. Snapshot ID and pinned Maestro revision.
2. Coverage for chains, Codex skills, Claude commands, Claude skills, workflows, and guides.
3. Parser and validation status.
4. Blocking versus non-blocking diagnostics.
5. Changes from the previous published snapshot.

The main Diagnose, Scenarios, and Commands routes MUST remain available while this drawer is open. A novice SHOULD see “数据已验证” or “使用上一版已验证数据” before technical hashes. An expert MAY expand adapters, hashes, parser versions, and source paths.

## States and Recovery

| State | Visible behavior |
|---|---|
| Loading manifest | Preserve the shell; show a compact loading state, not an empty content grid. |
| Published current | Show revision and “已验证”; do not add a persistent success banner. |
| Published with warnings | Keep content usable; identify affected surfaces and link to details. |
| New build blocked | Continue serving the previous snapshot and label the attempted update as blocked. |
| No published snapshot | Show a blocking data-unavailable state with diagnostics and retry; MUST NOT fabricate starter scenarios. |
| Source removed | Preserve tombstone links so old URLs and community dependencies explain the removal. |

Recovery language MUST state whether the problem affects all data or only a source family. A parser failure in guides SHOULD NOT imply that verified command invocations are unavailable.

## Trust Disclosure

Coverage counts are evidence, not a quality score. The UI MUST avoid a single percentage that hides missing source families. The snapshot diff SHOULD group added, changed, removed, conflicted, and stale entities. Any visible warning MUST name its effect, for example “3 scenarios unavailable because node references do not resolve.”

Repository evidence: maestro-flow/docs-site/prebuild.js copies Claude commands, Claude skills, and guides but not the full Codex surface. docs-site/src/client/pages/QuickStartPage.tsx embeds hand-authored command and scenario data. These are concrete reasons to show adapter coverage and generated-snapshot provenance rather than a generic “last updated” date.

## Mobile and Accessibility

On mobile, trust status SHOULD be a single labeled button in the app bar. The drawer becomes a full-screen sheet with headings and summary-first disclosure. Status MUST use text plus icon, never color alone. Build-stage updates MUST use a polite live region and MUST NOT repeatedly move focus.

## Evidence and Handoff

- Guidance sections 6-8 define discover -> parse -> normalize -> reconcile -> validate -> publish and immutable snapshots.
- design-research.md records 78 Codex skill directories, 45 Claude skill directories, 65 Claude command files, and known docs-site coverage asymmetry.
- F-005 owns field-level conflict presentation; F-006 owns translation drift; this feature supplies their snapshot-level status.
- UX acceptance SHOULD include recovery from blocked update, no-snapshot failure, partial adapter warning, and tombstoned deep link.
