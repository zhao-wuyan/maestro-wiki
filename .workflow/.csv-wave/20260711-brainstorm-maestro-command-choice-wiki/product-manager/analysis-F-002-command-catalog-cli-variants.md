# F-002 Command Catalog & CLI Variants

[Back to product analysis](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-003](analysis-F-003-initial-command-diagnosis.md)

## Product Outcome

Give frequent operators a direct, stable, searchable reference surface while helping novices inspect a recommendation. This implements the two-speed position in guidance D8.

## MVP Boundary

MUST provide stable command URLs, Chinese/English query matching, CLI availability filters, compare, and a detail split between common meaning and Codex/Claude variants. The low overlap reported in `../design-research.md` (8 shared names versus 70 Codex-only and 37 Claude-only) means platform absence MUST be explicit, not rendered as missing UI. Search SHOULD index invocation syntax without translating it.

## Decisions and Metrics

- P0, after F-001 and evidence status from F-005.
- Success: every published command has at least one evidence-backed variant; median moderated lookup <=15 seconds; stable URL snapshots do not change across content-only rebuilds.
- Compare SHOULD start with user-selected items and MUST NOT default to decorative card walls prohibited by D12.

## Dependencies and Risks

Depends on F-001 identities and F-005 status vocabulary; supplies entities to F-003, F-004, and F-008. Risk: collapsing same-name/different-semantics entries. Mitigate with variant-specific source observations and conflict display.

