---
title: "Architecture Constraints"
readMode: required
priority: high
category: arch
keywords:
  - architecture
  - module
  - layer
  - boundary
  - dependency
  - structure
---

# Architecture Constraints

## Module Structure

## Layer Boundaries

## Dependency Rules

## Technology Constraints

## Entries



<spec-entry category="arch" keywords="maestro-wiki,product-boundary,docs-site" date="2026-07-11" sid="S-20260711-p8zo" title="Maestro Wiki: Product Boundary" description="Independent wiki product boundary" source="finish-work:brainstorm-maestro-command-choice-wiki">

### Maestro Wiki: Product Boundary

The wiki MUST remain an independent product. maestro-flow/docs-site MAY be used as reference evidence only and MUST NOT become the application architecture or canonical source tree.

</spec-entry>

<spec-entry category="arch" keywords="snapshot,diagnosis,last-known-good,trust" date="2026-07-11" sid="S-20260711-e1w6" title="Maestro Wiki: Trusted Read Loop" description="End-to-end trusted read contract" source="finish-work:brainstorm-maestro-command-choice-wiki">

### Maestro Wiki: Trusted Read Loop

Immutable snapshot build, atomic promotion, local deterministic diagnosis, evidence health, and last-known-good fallback MUST form one trusted read loop. Clients MUST NOT mix shards across snapshot hashes.

</spec-entry>

<spec-entry category="arch" keywords="provenance,authority,release-severity,trust" date="2026-07-11" sid="S-20260711-yxnk" title="Maestro Wiki: Orthogonal Trust Dimensions" description="Three-dimensional trust-state contract" source="finish-work:brainstorm-maestro-command-choice-wiki">

### Maestro Wiki: Orthogonal Trust Dimensions

evidence_status, authority_tier, and release_severity MUST be separate versioned dimensions. Consumers MUST NOT infer one dimension from another.

</spec-entry>

<spec-entry category="arch" keywords="cli-variant,catalog,diagnosis,compatibility" date="2026-07-11" sid="S-20260711-vnoa" title="Maestro Wiki: CLI Variant Axis" description="Shared executable variant contract" source="finish-work:brainstorm-maestro-command-choice-wiki">

### Maestro Wiki: CLI Variant Axis

Every actionable reference MUST resolve to a command ID plus an eligible CLI Variant or an explicit unavailable state. Catalog, diagnosis, graphs, packages, and closure MUST use the same eligibility contract.

</spec-entry>