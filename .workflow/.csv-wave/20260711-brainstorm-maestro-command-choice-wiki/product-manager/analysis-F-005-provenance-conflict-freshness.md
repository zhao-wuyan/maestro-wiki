# F-005 Provenance, Conflict & Freshness

[Back to product analysis](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-003](analysis-F-003-initial-command-diagnosis.md)

## Product Outcome

Make trust inspectable at the point of choice, not hidden in build logs. Users and maintainers can see why a value won, what disagreed, and whether it remains current.

## MVP Boundary

MUST apply guidance section 7’s field-level state model and publication gates across catalog, diagnosis, and graph surfaces. Built-in fields without evidence MUST be blocked; conflict and stale indicators MUST deep-link to revision, path, hash, parse time, selected observation, and conflict summary. The stale `maestro-flow/spec/inventory.json` date (2026-03-15 versus pinned source 2026-06-26) is a required freshness fixture.

## Decisions and Metrics

- P0 paired with F-001; trust state is product data.
- Success: 100% published selected fields have refs, zero silent deletions, 100% conflict/stale fixtures discoverable from affected pages.
- Non-color labels and keyboard access MUST satisfy guidance D12.

## Dependencies and Risks

Consumes F-001 observations; governs F-002/F-003/F-004 and community status in F-007. Risk: overwhelming normal users. Use concise status at decision points and progressive disclosure for full provenance; unexplained recommendations MUST NOT ship.

