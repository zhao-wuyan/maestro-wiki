# F-001 Source Registry & Snapshot Builder

[Back to product analysis](analysis.md) | Related: [F-005](analysis-F-005-provenance-conflict-freshness.md), [F-006](analysis-F-006-chinese-first-localization-pipeline.md)

## Product Outcome

Create a pinned, inspectable product snapshot so every catalog item and recommendation can answer “what source and revision support this?” This is the trust substrate, aligned to guidance sections 7 and 10.

## MVP Boundary

MUST discover the six source families named in guidance, publish manifest/count/error/source-ref coverage, and reproduce hashes for a fixed revision/parser. The first acceptance corpus SHOULD reconcile the evidence counts in `../design-research.md`: 78 Codex skills, 45 Claude skills, 65 Claude commands, 13 named chains, 38 single-command graphs, 122 workflow Markdown files, and 79 guide Markdown files. It MUST NOT treat `maestro-flow/spec/inventory.json` or `maestro-flow/docs-site` output as canonical.

## Decisions and Metrics

- P0 release blocker; no hand-authored shadow catalog.
- Success: 100% deterministic fixture reruns, visible parse failures, and source coverage delta reports.
- Demo: pin revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b`, build twice, compare content hash, inspect one failed observation.

## Dependencies and Risks

No feature dependency; it enables F-002 through F-006. Primary risk is “green” builds that silently omit a source family. Mitigate with expected-family assertions and count-delta review. Product MUST distinguish completeness from correctness.

