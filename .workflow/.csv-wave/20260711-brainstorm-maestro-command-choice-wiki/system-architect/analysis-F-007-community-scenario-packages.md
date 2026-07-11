# F-007 Community Scenario Packages

## Architectural Decision

Community exchange begins as validated, human-readable files stored in an isolated local namespace. This needs no account or backend. Public sharing, if approved later, adds a thin mutable control plane but publishes immutable package blobs and a static read index so the core application remains service-independent.

Community content MUST NOT be trusted because it imports successfully, has many downloads, or resembles a built-in scenario. Trust is an explicit attestation for a package digest, policy version, and Maestro revision.

## Package Contract

A package contains schema version, package/scenario IDs and versions, author identity/display, license, descriptions/locales, graph, command/variant dependencies, supported CLI set, Maestro revision range, evidence refs, parent ID/version and modification summary, asset manifest, and package digest. Package versions are immutable and round-trip losslessly.

Exports MUST omit absolute paths, repository identifiers, environment values, session contents, secrets, and undeclared assets by default. Packages MUST NOT contain executable code. URLs are data and remain inert until validated against an allowlist.

## Local Import State Machine

`selected -> parsed -> previewed -> validating -> {validated-current | validated-outdated | unverified | rejected-quarantined} -> stored-isolated`

Preview occurs before storage and lists dependencies, CLI support, revision compatibility, author/license, links/assets, and privacy findings. Validation checks schema/size/depth, digest, IDs/references, graph bounds, command/variant existence, CLI support, revision range, license, URL schemes, path traversal strings, sensitive fields, and locale integrity. Rendering uses the same bounded viewer only after validation; unverified preview uses inert text/metadata.

## Optional Public Sharing Architecture

The write/control plane consists of:

1. Submission API issuing immutable object-upload locations and package IDs.
2. Object storage for original immutable bytes, addressed by digest.
3. Relational metadata/audit database for versions, authors, moderation states, attestations, lineage, and compatibility results.
4. Queue workers running the same validator library as local import, plus malware/link/license/privacy policies.
5. Moderator workflow that can approve visibility but cannot grant built-in authority.
6. Materializer that emits a signed, immutable community index and package metadata to CDN.

The static app reads the materialized index. Live submission/moderation status MAY use the API. If the service fails, built-in data and cached/materialized community content remain readable. Accounts, comments, likes, payments, and organization-private collections SHOULD remain outside MVP.

Public state transitions are `submitted -> quarantined -> validated -> moderated-visible -> current/outdated`, with terminal `rejected` and reversible visibility suspension. A new Maestro snapshot revalidates compatible packages asynchronously and publishes a new community index; it never mutates old attestations.

## Trust, Security, and Observability

Validated community packages stay `community-validated`, never `builtin-verified`. Optional author signatures MAY supplement service attestations. Ranking SHOULD prioritize current compatibility, trust tier, task fit, CLI support, and maintained lineage; popularity MUST NOT be the sole ranker.

Machine-readable rejection codes include schema, size, digest, path/privacy, unsafe URL, license, unknown command/CLI, graph bound, and revision incompatibility. Metrics include validation yield/reasons, queue latency, moderation age, revalidation freshness, lineage depth, and materializer lag. Audit records are append-only.

## Verification

- Lossless export/import/fork round-trip for a valid multilingual package.
- Fuzz JSON/schema and reject oversized/deep graphs, duplicate IDs, missing references, and unbounded cycles.
- Reject absolute paths, traversal strings, secret-like fields, unsafe URLs, undeclared assets, and missing license.
- Validate current, outdated, and incompatible revision fixtures for both CLIs.
- Simulate API/queue/materializer failure and verify static built-in/community read behavior.
- Assert database moderation cannot promote a package into the built-in namespace.

## Evidence

- Guidance defines package fields, privacy exclusions, isolated validation, states, lineage, and ranking: `guidance-specification.md:219-229`.
- ComfyUI evidence supports serializable graph files, dependency preview, and privacy/asset concerns: `design-research.md:42-64`.
- Node-RED separates nodes, flows, and collections; n8n organizes community discovery by facets: `design-research.md:66-92`.
- Product guidance explicitly rejects an unreviewed public market: `guidance-specification.md:51-61`.

