# F-007 Product Contract: Community Scenario Packages

## Decision

The community MVP is a portable, human-readable scenario package with local export, import preview, validation, isolated storage, discovery, and fork lineage. It is not a hosted marketplace. Validation establishes compatibility and hygiene; it MUST NOT confer built-in authority.

## User Outcome

A user can share a useful bounded scenario as a versioned file, inspect its author, license, dependencies, CLI support, evidence, and compatible Maestro revisions before importing, then fork it without losing lineage. Unsafe or outdated packages fail with actionable reasons.

## MVP Scope

The MVP MUST:

1. Define a versioned package containing schema version, scenario ID and version, author, license, description, graph, CLI support, Maestro revision range, evidence refs, dependencies, and optional parent lineage.
2. Export human-readable JSON or an equivalent structured format without semantic loss.
3. Exclude local absolute paths, private repository identifiers, environment values, session content, credentials, and undeclared assets by default.
4. Preview metadata, dependencies, compatibility, validation findings, and privacy warnings before import.
5. Validate schema, stable IDs, graph bounds, command existence, CLI support, revision compatibility, evidence shape, license, URLs, privacy fields, path traversal strings, and package size.
6. Store accepted content in an isolated community namespace with `unverified`, `validated`, `current`, `outdated`, or `rejected` state and validation revision.
7. Preserve parent scenario ID, parent version, and change summary on fork.
8. Allow local browse/filter by task intent, project state, CLI, complexity, compatibility, validation status, and author.
9. Require explicit maintainer review, evidence completion, regression tests, and new built-in identity or lineage before promotion.

The MVP MUST NOT provide public accounts, remote publishing, comments, likes, download rankings, paid placement, automatic moderation, remote code execution, or automatic promotion. Remote asset loading SHOULD NOT be allowed in the MVP.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F007-A Package schema | Portable metadata, graph, revision/CLI range, evidence, license, lineage | Schema is human-readable and versioned independently from application code. |
| F007-B Export/redaction | Deterministic export and privacy denylist | Export fixture contains no absolute local path, secret, session text, or undeclared asset. |
| F007-C Preview/validator | Compatibility and security report before storage | Every validation failure has a stable code and field/path location. |
| F007-D Isolation/status | Community namespace and lifecycle states | Imported records cannot shadow built-in IDs or styling. |
| F007-E Round-trip/fork | Semantic round-trip and parent lineage | Export -> import -> export preserves graph meaning and records fork changes. |
| F007-F Local discovery | Filters prioritizing compatibility, validation, task fit, and author | Popularity is absent as the sole or default trust signal. |

## Acceptance Criteria

- A valid package MUST survive export/import without changes to scenario semantics, command references, edge conditions, visit limits, terminal policy, attribution, or lineage.
- Import MUST show a preview and MUST NOT write to the accepted namespace before validation completes.
- Unknown command, unknown CLI, incompatible revision, missing license, malformed graph, unbounded loop, path traversal, malicious URL, private field, oversized package, and undeclared asset fixtures MUST be rejected or quarantined explicitly.
- Built-in and community IDs MUST remain separate even when display names match.
- `validated` MUST mean schema and compatibility checks passed at a recorded revision; it MUST NOT imply maintainer endorsement.
- `current` and `outdated` MUST be derived against the active snapshot revision and compatibility range.
- Forking MUST retain parent ID/version and a modification summary.
- A promotion to built-in MUST create an auditable review event and regression coverage; import alone MUST NOT promote content.

## Evidence

- [ComfyUI workflow](https://raw.githubusercontent.com/Comfy-Org/docs/main/development/core-concepts/workflow.mdx) supports serializable graph data.
- [ComfyUI templates](https://raw.githubusercontent.com/Comfy-Org/docs/main/interface/features/template.mdx) demonstrate dependency checks before use.
- [ComfyUI share workflow](https://raw.githubusercontent.com/Comfy-Org/docs/main/cloud/share-workflow.mdx) exposes privacy and referenced-asset concerns.
- [Node-RED Library](https://flows.nodered.org/) separates nodes, flows, and collections.
- [n8n workflows](https://n8n.io/workflows/) demonstrates discovery facets and also motivates avoiding popularity as a trust substitute.
- `maestro-flow/chains/*.json` provides the repository-native graph structure that packages reference through normalized IDs.

## Dependencies And Risks

F-007 depends on F-001 schemas, F-002 IDs, F-004 graph validation/viewing, F-005 trust states, and F-006 locale packaging. The highest risks are data exfiltration, compatibility drift, and community authority confusion. The default posture MUST be untrusted and local.

## Done

F-007 is Done when a valid package round-trips, a fork preserves lineage, local discovery works, every hostile or incompatible fixture reaches a reasoned rejection/quarantine state, and no package can shadow or masquerade as built-in content.
