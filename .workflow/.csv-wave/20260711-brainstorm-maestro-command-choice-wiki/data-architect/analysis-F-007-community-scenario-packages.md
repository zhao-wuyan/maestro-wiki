# F-007 Community Scenario Packages - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-004](analysis-F-004-bounded-scenario-graph-explorer.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## Data Outcome

Define a portable, human-readable package that can carry a bounded scenario graph, localized explanations, dependency refs, author/license metadata, compatibility, evidence, and fork lineage without weakening built-in authority. Imports MUST begin in quarantine and MUST NOT redefine built-in command or scenario IDs.

## Package Boundary

The package uses the normalized `ScenarioGraph` schema rather than upstream chain JSON. This lets built-in and community graphs share rendering and validation while preserving separate namespaces and authority.

```yaml
package_schema_version: "1.0.0"
scenario_id: community/<publisher>/<slug>
version: 1.2.0
author: { id: <stable-author-id>, display_name: <name>, url: <optional-https> }
license: Apache-2.0
description_key: community.<publisher>.<slug>.description
compatibility:
  maestro_revision: { min: <git-rev>, max: <git-rev-or-null> }
  snapshot_schema: ">=1.0.0 <2.0.0"
  command_id_epoch: 1
dependencies:
  commands:
    - command_id: cmd_<id>
      variant_surfaces: [codex_skill, claude_command]
      required: true
  scenarios: []
graph: <normalized-community-ScenarioGraph>
locales: [<LocaleMessage>, ...]
lineage:
  parent_scenario_id: <id-or-null>
  parent_version: <semver-or-null>
  change_summary: <text-or-null>
evidence_refs: [<portable-evidence-ref>, ...]
assets: []
package_digest: sha256:<hex>
```

The graph MUST reference stable `command_id` values and optional variant surfaces. It SHOULD include `name_hint` only for human diff readability; validation MUST ignore the hint for identity. Packages MUST NOT embed authoritative copies of command descriptions, prerequisites, or invocation syntax.

## Portable Evidence and Privacy

Portable evidence uses repository URL, revision, relative path, locator, and hash. Export MUST remove:

- drive-letter, UNC, home-directory, or other absolute paths;
- private repository identifiers unless explicitly declared and allowed;
- environment variable values, tokens, secrets, or session content;
- undeclared local assets and network URLs outside an allowlist;
- source excerpts beyond configured size and license policy.

The pinned `spec/inventory.json` machine-local `D:/maestro2/...` paths are a required redaction fixture. The validator MUST parse path fields structurally and SHOULD scan free text for path/secret patterns. Sanitization MUST produce a preview diff; it MUST NOT silently alter the signed package after author confirmation.

## Import Lifecycle

```text
receive bytes
  -> compute original package hash
  -> parse in size/time-limited quarantine
  -> schema validation
  -> privacy/link/license validation
  -> dependency and compatibility resolution
  -> graph structural validation
  -> locale/protected-token validation
  -> canonical round-trip and digest verification
  -> unverified | validated | rejected
  -> current | outdated when compared with selected snapshot
```

Required public states are `unverified`, `validated`, `current`, `outdated`, and `rejected`. `validated` means the package passed machine checks; it MUST NOT imply built-in authority. `current` additionally means its compatibility range and locked command/variant dependencies resolve against the selected snapshot.

## Compatibility Resolution

The importer resolves dependencies through command IDs, redirects, tombstones, and variant availability:

- Exact live ID plus required variant surfaces: compatible.
- Rename or merge redirect with compatible replacement: compatible with recorded redirect warning.
- Tombstone without replacement: incompatible.
- Split tombstone: ambiguous; author review required.
- Live command but requested platform surface absent/reference-only: incompatible for that CLI path.
- Snapshot schema outside declared range or different `command_id_epoch`: migrate in quarantine or reject.
- Built-in scenario dependency version mismatch: incompatible unless the declared range allows it.

The package SHOULD lock the resolved dependency set after validation so later previews can show exactly what changed between snapshots. It MUST retain the author's original compatibility declaration separately from validator findings.

## Isolation and Authority

Storage namespaces are separate:

```text
community/quarantine/<import-id>/
community/validated/<publisher>/<scenario-id>/<version>/
snapshots/<id>/...                       # built-in only
```

Community packages MUST NOT enter built-in diagnosis candidate sets by default. Search ranking SHOULD prioritize compatibility, validation state, task match, and author trust; popularity MUST NOT be the only ordering signal. Promotion requires maintainer review, evidence completion, ID/namespace decision, and regression fixtures. Promotion creates a new built-in snapshot and retains lineage; it does not mutate the package.

## Fork and Round-Trip Semantics

Forks preserve parent ID/version and a structured change summary. The differ compares nodes, edges, command dependencies, locale messages, compatibility, and evidence refs by stable ID. A fork gets its own community scenario ID and package digest.

Canonical serialization MUST sort maps/sets where order is non-semantic while preserving graph order fields where meaningful. Export -> import -> export of a valid package MUST preserve the semantic digest. Unknown extension fields MAY be retained in a namespaced `extensions` map; unknown top-level fields MUST fail schema validation unless the schema version permits them.

## Validation Gates

- Schema and package size/depth limits.
- Unique community IDs and namespace ownership.
- Command/scenario reference resolution and required CLI support.
- Entry/reachability/terminal/cycle/branch/node-budget graph checks.
- SPDX license presence and allowlist policy.
- HTTPS/link allowlist and asset declaration.
- Absolute path, secret, environment value, and session-content scanning.
- Locale source hashes, protected tokens, and message-key namespace.
- Package digest and lossless canonical round-trip.
- Evidence ref portability and optional source-license checks.

## Acceptance Contract

- Valid fixtures MUST round-trip with the same semantic digest.
- Unknown commands, split IDs, unavailable variants, incompatible revisions, unbounded cycles, missing licenses, malicious links, traversal strings, absolute paths, and secrets MUST be rejected or require explicit review according to policy.
- A validated but outdated package MUST remain browseable with a clear status and incompatibility report.
- Built-in and community provenance/status MUST remain distinguishable on every surface.
- Promotion MUST generate new built-in evidence and regression artifacts while retaining community lineage.

## Open Decisions

- Choose package container: single YAML/JSON file versus signed archive with declared assets. MVP SHOULD prefer a single structured file.
- Define publisher identity and signature requirements.
- Set SPDX allowlist, link policy, graph/package size limits, and moderation retention.
- Define whether private organization packages share the community schema under a private namespace.

