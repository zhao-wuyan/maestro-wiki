# F-006 Chinese-first Localization Pipeline

[Back to product analysis](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-002](analysis-F-002-command-catalog-cli-variants.md)

## Product Outcome

Provide trustworthy Chinese-first decision support while preserving exact command syntax and making translation freshness visible.

## MVP Boundary

MUST default to `zh-CN`, separate stable message keys from command facts, retain source revision/hash/reviewer state, and automatically mark translations stale after source-hash changes. Chinese titles/aliases, English names, and invocation syntax MUST all be searchable. Commands, parameters, paths, and schema keys MUST NOT be translated. ComfyUI’s `translationSourceHash` and block-hash pattern, cited in `../design-research.md`, is relevant external product evidence.

## Decisions and Metrics

- Schema/freshness core is P0; breadth grows through P1/P2.
- Success: 100% changed source fixtures stale on next build; no stale translation appears as verified; mixed Chinese/English query fixtures pass.
- Fallback SHOULD show the latest source text with a clear source-language/status label.

## Dependencies and Risks

Depends on F-001 hashes and supplies all UI features. Risk: product copy and authoritative semantics drifting together. Keep translation records separate and reviewable; future locales MAY reuse the identical provenance contract.

