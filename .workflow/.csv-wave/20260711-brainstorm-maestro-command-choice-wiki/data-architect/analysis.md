# Data Architect Analysis: Trustworthy Maestro Wiki Data Plane

## 1 Role Mandate

Define the canonical entities, source contracts, reconciliation rules, immutable snapshot format, and compatibility boundary for the Maestro command-choice wiki. The data plane MUST make every published fact reproducible from pinned source revision `125c61e8fbc4415a4d96342b0903d55a3ce8428b`; it MUST preserve field-level observations instead of flattening disagreements; it MUST NOT inherit `maestro-flow/docs-site` as a source of truth; and it SHOULD let catalog, diagnosis, bounded graphs, localization, and community packages consume one validated snapshot.

The architecture is intentionally stricter than the upstream formats. The pinned source contains useful structure, but it is not internally self-validating:

- `maestro-flow/chains/full-lifecycle.json:2-14` exposes `$schema`, `id`, `entry`, `inputs`, and a keyed `nodes` map. All 52 chain documents resolve `$schema` to a missing sibling `chain-graph.schema.json`; the only found schema is `maestro-flow/src/coordinator/chain-graph.schema.json`.
- That surviving schema requires command nodes to contain `type`, `cmd`, and `next` and disallows unknown properties (`src/coordinator/chain-graph.schema.json:89-112`), while real command nodes contain `description` and one contains `cwd`. Real input therefore MUST be parsed with an adapter contract and separately diagnosed against upstream schema claims.
- `maestro-flow/chains/full-lifecycle.json:41`, `:66`, and `:80` reference absent nodes `fix_plan` and `fix_execute`. Three graph commands (`quality-business-test`, `quality-integration-test`, `quality-test-gen`) also have no current Codex skill, Claude command, or Claude skill definition at the pinned revision.
- CLI source formats are asymmetric. Codex `maestro-next` declares scalar YAML frontmatter and `$maestro-next` invocation (`.codex/skills/maestro-next/SKILL.md:1-19`); Claude declares list-valued tools and executes through `Skill()` (`.claude/commands/maestro-next.md:1-16`). All 78 Codex skills and all 65 Claude commands have `argument-hint`; none of the 45 Claude skills do. A required `argument_hint` field therefore MUST support an evidenced missing state and MUST NOT be invented from a filename.
- Same-name implementations may share purpose but diverge operationally. Codex `team-coordinate` uses `spawn_agents_on_csv` (`.codex/skills/team-coordinate/SKILL.md:1-9`); Claude `team-coordinate` uses Team/Agent primitives (`.claude/skills/team-coordinate/SKILL.md:1-4`, `:81-113`). These are CLI Variants, not interchangeable invocations.
- `maestro-flow/spec/inventory.json:358-369` reports only 29 commands and 19 skills, was generated on 2026-03-15, and embeds machine-local `D:/maestro2/...` source paths. The pinned commit is dated 2026-06-26. Inventory MUST remain secondary freshness evidence.
- `maestro-flow/docs-site/prebuild.js:9-44` copies Claude commands, Claude skills, and top-level guides but not Codex skills. `QuickStartPage.tsx:38` and `:406` hand-author command and scenario arrays. Both MAY supply drift findings and MUST NOT create canonical entities.

The source census at the pinned revision is 78 Codex skills, 45 Claude skills, 65 Claude commands, 13 named scenario graphs, 38 single-command graphs, 50 intent patterns, 122 workflow Markdown files, and 79 guide Markdown files (`../design-research.md:13-21`). These counts are snapshot assertions, not permanent constants.

## 2 Decision Digest

### Decisions

> **Cross-Role Resolution (S-002)**: F-003 MUST publish a versioned `DecisionTrace` containing normalized profile values and unknowns, eligible candidates, hard exclusions, score contributions, tie/compare reason, primary and alternatives, evidence refs, snapshot hash, and policy version.

| Feature | Data decision | Required consequence |
|---|---|---|
| F-001 | Build from the pinned Git tree through six typed adapters and publish an immutable manifest plus observation ledger. | Working-tree line endings, timestamps, copied docs-site data, and stale inventory MUST NOT affect the semantic digest. |
| F-002 | Separate immutable `command_id` from mutable names and model `codex_skill`, `claude_command`, and `claude_skill` as independent variants. | Same-name sources MUST NOT auto-merge without semantic evidence; platform behavior remains variant-scoped. |
| F-003 | Store diagnosis inputs, candidate features, exclusions, score contributions, CLI availability, and evidence as an auditable decision record. | `_intent-map.json` MAY generate candidates but MUST NOT be the whole diagnosis model or silently force its `singles/quick` fallback. |
| F-004 | Normalize keyed chain node maps into typed nodes and derived edges while retaining the original JSON pointers. | Dangling targets, unresolved commands, unbounded cycles, or missing terminals MUST quarantine a built-in scenario. |
| F-005 | Resolve every normalized field from an append-only set of observations with explicit rule, status, and conflict objects. | Built-in recommendation facts with `missing` or blocking `conflicted` status MUST NOT publish; removals create tombstones. |
| F-006 | Keep locale records outside command/graph facts and bind each translation to a field-specific semantic source hash. | Changed source text or placeholder/token contracts MUST mark the translation stale during the same build. |
| F-007 | Use a namespaced, versioned community package that references stable built-in IDs and is validated in quarantine. | Community graphs MUST NOT inject or shadow built-in IDs, and compatibility MUST be evaluated against a snapshot manifest. |
| F-008 | Store closure as a terminal policy evaluation, not as an edge appended to every graph. | `spec-add`, `manage-learn`, `manage-harvest`, or no recommendation MUST be selected from explicit terminal signals and remain optional. |

### Interfaces

> **Cross-Role Resolution (G-002)**: Trust MUST be modeled as three orthogonal contracts: `evidence_status`, `authority_tier`, and `release_severity`. Mapping rules MUST be published, and consumers MUST NOT infer one dimension from another.

| Producer | Consumer | Stable interface | Contract |
|---|---|---|---|
| Source adapters | Observation ledger | `SourceDocument`, `Observation`, `EvidenceRef`, parser diagnostics | Adapters MUST preserve source path, revision, JSON pointer or Markdown span, raw hash, parser fingerprint, and raw value. |
| Identity reconciler | Catalog, graph bridge | `CommandEntity`, `CliVariant`, aliases, redirects | Identity decisions MUST be persisted in `identity-map.yaml`; filenames MAY suggest candidates but MUST NOT decide identity. |
| Field reconciler | All built-in features | `ResolvedField<T>` and `Conflict` | Every selected value MUST name its winning observation and all competing observations. |
| Scenario normalizer | Graph and linear views | `ScenarioGraph` with typed nodes, edges, terminal policies, ref resolutions | Both views MUST consume the same graph payload; UI-only labels live in locale records. |
| Diagnosis index | Recommendation engine | command/variant facets, lifecycle rules, evidence state | The engine MUST only recommend a variant whose static and snapshot availability are verified for the selected CLI. |
| Locale builder | Search and presentation | `LocaleMessage`, stale state, token set, source hash | Search MAY index stale text for discovery but presentation MUST label it and fall back to current source content. |
| Snapshot publisher | Static app and package validator | immutable manifest, entity shards, reverse indexes, compatibility descriptor | Frontends MUST consume only `published` snapshots and MUST NOT parse repository Markdown at runtime. |
| Community importer | Community browser | quarantined package, validation report, resolved dependency lock | A package becomes `validated` only after schema, reference, privacy, license, and revision checks pass. |

### Cross-Cutting Positions

| Position | Normative rule | Rationale |
|---|---|---|
| Git tree is the byte authority | Raw hashes MUST use bytes read from the pinned Git object, not checkout bytes. | Prevents CRLF, BOM, and local filter differences from changing reproducibility. |
| Identity is curated, facts are observed | The identity registry MAY assert sameness, split, rename, and redirect; it MUST NOT invent command semantics. | Stable IDs survive source moves without making the registry a semantic shadow catalog. |
| Volatile metadata is outside semantic hashes | `extracted_at` and `built_at` MUST be recorded but excluded from entity and snapshot content digests. | Same revision and parser set can reproduce the same digest at a later time. |
| Variant divergence is expected | Cross-platform invocation, tools, arguments, and effects SHOULD be reported as variant deltas, not conflicts. | Codex and Claude are intentionally asymmetric surfaces. |
| Missing evidence is data | Required keys MUST remain present as `ResolvedField` values with `missing` status when no observation exists. | Prevents silent synthesis and makes partial coverage measurable. |
| Built-in and community authority are separate | Community IDs MUST use a separate namespace and MUST NOT be selected by built-in diagnosis until promoted. | Validation does not equal maintainer endorsement. |
| Re-ingestion precedes migration | Parser changes SHOULD rebuild built-in snapshots from source; migrations are for retained authored/community state. | Avoids carrying normalization mistakes forward indefinitely. |
| Search is derived | Search documents MUST be reproducible outputs of the snapshot, never independently authored facts. | Keeps filters, aliases, locales, and provenance aligned. |

### Findings Summary

| Feature | Concrete finding | Architectural response |
|---|---|---|
| F-001 | The source tree has six authority classes plus secondary inventory/docs-site evidence, and all 52 chain `$schema` paths are broken. | Registry-driven discovery with adapter-specific parse diagnostics and count assertions. |
| F-002 | CLI coverage is 78/45/65 with only eight Codex/Claude skill-name overlaps; Claude skills lack frontmatter `argument-hint`. | Independent variants, explicit missing fields, and identity decisions based on common outcome plus variant semantics. |
| F-003 | `_intent-map.json` has 50 regex patterns and `fallback.graph = singles/quick` (`chains/_intent-map.json:283-306`); `_router.json` uses project state fields such as `latest_artifact_type` and `uat_status`. | Treat intent and lifecycle facts as separately weighted, evidenced features with exclusions and low-confidence compare mode. |
| F-004 | `full-lifecycle` has three dangling targets, while `quality-loop` has explicit `max_visits` values and router terminals use `delegate_graph`. | Typed graph bridge, reachability/cycle validation, and quarantine instead of best-effort repair. |
| F-005 | Upstream schema claims disagree with documents, inventory is stale, and chain-to-command refs can be unresolved. | Conflict classes distinguish source disagreement, schema drift, stale secondary evidence, and broken references. |
| F-006 | Guides mix Markdown with optional title-only frontmatter; technical tokens and invocations occur inside prose and structured fields. | CommonMark/YAML parsing, field/block hashes, protected token sets, and locale records separate from facts. |
| F-007 | External graph products support portable graph data, but Maestro graphs depend on stable command and scenario refs. | Community package carries compatibility range, dependency lock, lineage, and resolved ID references. |
| F-008 | `manage-learn` appends one insight to `.workflow/specs/learnings.md`; `manage-harvest` extracts, scores, deduplicates, and routes multiple fragments; `spec-add` writes category-specific stable entries. | Closure policy evaluates cardinality, stability, task completion, and intended store; graph topology remains unchanged. |

## 3 Data Architecture

### 3.1 Filesystem Layout

The following layout separates human-authored contracts, rebuildable cache, immutable publication output, translations, and untrusted packages. Generated directories SHOULD be disposable; authored registries and locale files MUST be version controlled.

```text
data/
  registry/
    source-registry.yaml          # pinned repos, source families, globs, authority
    identity-map.yaml             # immutable IDs, source bindings, split/merge decisions
    precedence.yaml               # field-scoped selection rules
    overlays.yaml                 # explicit, evidenced upstream defect dispositions
  schemas/
    v1/
      source-document.schema.yaml
      command.schema.yaml
      scenario.schema.yaml
      provenance.schema.yaml
      locale.schema.yaml
      manifest.schema.yaml
      community-package.schema.yaml
  authored/
    locales/
      zh-CN/*.yaml
    scenarios/*.yaml              # curated overlays referencing stable IDs only
    diagnosis/*.yaml              # product rules, never copied upstream regex wholesale
    closure-policies.yaml
  migrations/
    snapshot/*.yaml
    community/*.yaml
    locale/*.yaml
  fixtures/
    sources/{chains,codex-skills,claude-commands,claude-skills,workflows,guides}/
    golden/
    invalid/
  cache/                           # ignored; keyed parse and reconcile artifacts
    blobs/
    parsed/
    dependency-index/
  build/                           # ignored; atomic staging area
  snapshots/
    sha256-<snapshot-digest>/
      manifest.yaml
      commands/*.yaml
      scenarios/*.yaml
      evidence/*.yaml
      locales/<locale>/*.yaml
      indexes/{search,aliases,refs,reverse-refs}.json
      diagnostics/{discover,parse,reconcile,validate,publish}.ndjson
  community/
    quarantine/<import-id>/
    validated/<publisher>/<scenario-id>/<version>/
    rejected/<import-id>/validation-report.yaml
```

`overlays.yaml` MUST be narrow and explicit. For example, it MAY suppress publication of `full-lifecycle` while retaining the raw graph and diagnostics; it MUST NOT silently create `fix_plan` or `fix_execute`. An upstream fix should remove the overlay in the next source revision.

### 3.2 YAML Schemas

These are normative contract fragments. `!` denotes required presence; a required `ResolvedField` MAY contain `value: null` only with `status: missing`. Values that appear in the product MUST carry evidence.

#### Source registry and source document

```yaml
source_registry:
  registry_version: "1.0.0"!
  repositories:
    - repository_id: maestro-flow!
      url: https://github.com/catlog22/maestro-flow.git!
      revision: 125c61e8fbc4415a4d96342b0903d55a3ce8428b!
      adapters:
        - adapter_id: chain-json!
          parser_version: "1.0.0"!
          include: ["chains/*.json", "chains/singles/*.json"]!
          exclude: ["chains/_intent-map.json"]
          authority: topology
        - adapter_id: intent-map-json
          include: ["chains/_intent-map.json"]
          authority: intent-candidate
        - adapter_id: codex-skill-md
          include: [".codex/skills/*/SKILL.md"]
          authority: codex-variant
        - adapter_id: claude-command-md
          include: [".claude/commands/*.md"]
          authority: claude-command-variant
        - adapter_id: claude-skill-md
          include: [".claude/skills/*/SKILL.md"]
          authority: claude-skill-variant
        - adapter_id: workflow-md
          include: ["workflows/**/*.md"]
          authority: operational-context
        - adapter_id: guide-md
          include: ["guide/**/*.md"]
          authority: explanatory-context

source_document:
  source_document_id: srcdoc_<stable-id>!
  repository_id: maestro-flow!
  revision: <40-hex>!
  path: <git-relative-posix-path>!
  adapter_id: <adapter-id>!
  parser_fingerprint: "<adapter-version>+<config-hash>"!
  git_blob_oid: <git-object-id>!
  raw_content_hash: sha256:<hex>!
  parsed_content_hash: sha256:<hex>!
  extracted_at: <RFC3339>!         # excluded from semantic hashes
  diagnostics: [<diagnostic-id>]
```

#### Evidence, observations, and resolved fields

```yaml
evidence_ref:
  evidence_id: ev_<stable-id>!
  source_document_id: srcdoc_<id>!
  revision: <40-hex>!
  path: <git-relative-path>!
  locator:
    kind: json-pointer | frontmatter-key | markdown-span | line-span!
    value: "/nodes/check_review/edges/0/target"!
    start_line: 41
    end_line: 41
  raw_content_hash: sha256:<hex>!
  excerpt_hash: sha256:<hex>!

observation:
  observation_id: obs_<stable-id>!
  subject_ref: command:<id> | variant:<id> | scenario:<id>!
  field_path: "variants[variant-id].invocation.syntax"!
  value: <typed-value-or-null>!
  value_hash: sha256:<hex>!
  evidence_id: ev_<id>!
  authority_class: topology | platform-definition | workflow | guide | secondary!
  parser_fingerprint: <fingerprint>!
  freshness: current | stale | unknown!

resolved_field:
  value: <typed-value-or-null>!
  status: verified | conflicted | stale | missing | community-unverified!
  selected_observation_id: obs_<id-or-null>!
  observation_ids: [obs_<id>, ...]!
  resolution_rule: <rule-id>!
  conflict_ids: [conflict_<id>]

conflict:
  conflict_id: conflict_<stable-id>!
  subject_ref: <entity-ref>!
  field_path: <field-path>!
  class: semantic | invocation | argument | topology | reference | schema-drift | freshness!
  severity: info | warning | blocking!
  selected_observation_id: obs_<id-or-null>
  competing_observation_ids: [obs_<id>, ...]!
  reason: <machine-code>!
  resolution: unresolved | precedence | maintainer-overlay | upstream-fixed!
```

Field selection MUST use field-scoped precedence:

| Field domain | First authority | Supplements | Never canonical alone |
|---|---|---|---|
| Scenario entry, node type, transitions, terminal status, loop bound | valid `chains/*.json` | curated scenario overlay | guides, workflows, docs-site |
| Intent route candidate | `_intent-map.json` | authored diagnosis rules | docs-site prose |
| Lifecycle state signal | `_router.json` fields such as `ctx.project.latest_artifact_type`, `has_pending_plans`, `review_verdict`, `uat_status` | authored user-facing state map | raw keyword match alone |
| Variant name, invocation, arguments, tools, platform constraints | matching CLI definition | workflow operational detail | another platform's definition |
| Common command purpose | identity decision plus compatible platform observations | workflows and guides | filename or inventory row alone |
| Explanatory text and aliases | reviewed locale/authored content | guides | stale inventory/docs-site |

#### Command entity and CLI variant

```yaml
command_entity:
  schema_version: "1.0.0"!
  command_id: cmd_<immutable-id>!
  canonical_name: <ResolvedField<string>>!
  aliases: <ResolvedField<string[]>>!
  summary: <ResolvedField<string>>!
  intent_tags: <ResolvedField<string[]>>!
  lifecycle_tags: <ResolvedField<string[]>>!
  prerequisites: <ResolvedField<Requirement[]>>!
  effects: <ResolvedField<Effect[]>>!
  variants: [variant_<id>, ...]!
  evidence: [ev_<id>, ...]!
  freshness: current | stale | mixed!
  conflicts: [conflict_<id>, ...]!
  tombstone: null | tombstone_<id>!

cli_variant:
  variant_id: variant_<immutable-id>!
  command_id: cmd_<id>!
  platform_surface: codex_skill | claude_command | claude_skill!
  source_scope: repository | project | global | unknown!
  invocation:
    kind: dollar-skill | slash-command | skill-tool | natural-trigger!
    syntax: <ResolvedField<string>>!
  argument_hint: <ResolvedField<string|null>>!
  allowed_tools: <ResolvedField<string[]>>!
  constraints: <ResolvedField<Constraint[]>>!
  prerequisites: <ResolvedField<Requirement[]>>!
  effects: <ResolvedField<Effect[]>>!
  availability:
    source_presence: present | missing | shadowed!
    invocation_status: verified | reference-only | unavailable | unknown!
    supported_revision_range: <semver-or-git-range>!
  source_path: <git-relative-path>!
  source_revision: <40-hex>!
  content_hash: sha256:<hex>!
  parser_version: <semver+config-hash>!
  evidence: [ev_<id>, ...]!
  conflicts: [conflict_<id>, ...]!
```

`command_id` is allocated once in `identity-map.yaml` and survives rename or path movement. The matcher SHOULD propose identity candidates using exact aliases, chain refs, common outcome, inputs, effects, and semantic similarity. A proposal MUST require maintainer acceptance when the same name has materially different outcome or side effects. Cross-platform differences such as `$maestro-next` versus `Skill({skill: ...})`, or `spawn_agents_on_csv` versus Team/Agent primitives, belong in variants and SHOULD NOT overwrite common fields.

#### Scenario graph and reference resolution

```yaml
scenario_graph:
  schema_version: "1.0.0"!
  scenario_id: scenario_<immutable-id>!
  namespace: builtin | community/<publisher>!
  canonical_name: <ResolvedField<string>>!
  goal_key: <message-key>!
  entry_node_id: node_<id>!
  inputs: [<typed-input>, ...]!
  cli_support: [codex, claude]!
  nodes:
    - node_id: node_<id>!
      source_key: check_review!
      type: command | decision | terminal!
      command_ref: cmd_<id-or-null>
      variant_selector: [codex_skill, claude_command]
      decision_expression: <string-or-null>
      terminal_status: success | failure | blocked | delegated | paused | null
      max_visits: <integer-or-null>
      closure_policy_id: <id-or-null>
      evidence: [ev_<id>, ...]!
  edges:
    - edge_id: edge_<id>!
      from: node_<id>!
      to: node_<id>!
      condition:
        kind: next | value | match | default | delegate!
        value: <typed-value-or-null>
      label_key: <message-key-or-null>
      evidence: [ev_<id>, ...]!
  validation:
    status: valid | quarantined | invalid!
    diagnostic_ids: [diag_<id>, ...]!
  provenance: [ev_<id>, ...]!
```

The adapter derives edges from upstream `next`, decision `edges[].target`, and terminal `delegate_graph`; it retains each original JSON pointer. It MUST NOT repair dangling targets. `max_visits` on a node overrides a graph default; absence is not equivalent to unlimited for a detected cycle and MUST trigger a validation decision.

#### Locale record and translation source hash

```yaml
locale_message:
  schema_version: "1.0.0"!
  locale: zh-CN!
  message_key: "command.cmd_<id>.summary"!
  subject_ref: command:cmd_<id>!
  source_field_path: summary!
  source_locale: en!
  source_text: <latest-selected-source-text>!
  translation_text: <translated-text>!
  protected_tokens: [maestro-next, "$maestro-next", "--dry-run"]!
  translation_source_hash: sha256:<hex>!
  source_revision: <40-hex>!
  translation_status: draft | reviewed | stale | rejected | missing!
  reviewer: <identity-or-null>
  reviewed_at: <RFC3339-or-null>
```

`translation_source_hash` MUST be `sha256(JCS({subject_ref, field_path, source_text, protected_tokens, placeholder_schema}))`. It MUST NOT include `source_revision` or extraction time; unchanged semantic text can remain current across revisions. A changed selected observation, protected token, or placeholder contract changes the hash and marks the translation stale. File hashes alone are too coarse because one Markdown edit would invalidate unrelated messages.

#### Snapshot manifest and community package

```yaml
snapshot_manifest:
  schema_version: "1.0.0"!
  snapshot_id: sha256:<semantic-digest>!
  source_revisions: { maestro-flow: <40-hex> }!
  parser_fingerprints: { chain-json: <fingerprint>, codex-skill-md: <fingerprint> }!
  built_at: <RFC3339>!              # excluded from semantic digest
  semantic_digest: sha256:<hex>!
  coverage:
    source_documents: { chains: 52, codex_skills: 78, claude_commands: 65, claude_skills: 45, workflows: 122, guides: 79 }!
    commands: <count>!
    variants: <count>!
    scenarios: <count>!
    translated_fields: <count>!
  warning_ids: [diag_<id>, ...]!
  blockers: [diag_<id>, ...]!
  compatibility:
    community_schema: ">=1.0.0 <2.0.0"!
    command_id_epoch: 1!
  publication_status: blocked | validated | published!

community_package:
  package_schema_version: "1.0.0"!
  scenario_id: community/<publisher>/<slug>!
  version: <semver>!
  author: { id: <string>, display_name: <string> }!
  license: <SPDX-id>!
  description_key: <message-key>!
  compatibility:
    maestro_revision: { min: <git-rev>, max: <git-rev-or-null> }!
    snapshot_schema: ">=1.0.0 <2.0.0"!
    command_id_epoch: 1!
  dependencies:
    commands: [{ command_id: cmd_<id>, variant_surfaces: [codex_skill] }]
    scenarios: [{ scenario_id: scenario_<id>, version: <semver> }]
  graph: <ScenarioGraph-with-community-namespace>!
  locales: [<LocaleMessage>, ...]
  lineage:
    parent_scenario_id: <id-or-null>
    parent_version: <semver-or-null>
    change_summary: <string-or-null>
  evidence_refs: [<portable-evidence-ref>, ...]!
  package_digest: sha256:<hex>!
```

Community evidence refs MUST be portable: repository URL, revision, relative path, locator, and hash. Absolute local paths, environment values, session text, and undeclared assets MUST NOT survive export. Built-in IDs are referenced, never redefined.

### 3.3 Indexer Algorithm

The pipeline is `discover -> parse -> normalize -> reconcile -> bridge -> validate -> localize -> index -> publish`. Each stage emits NDJSON diagnostics with stable codes.

```text
1. Verify registry revision exists and resolve the exact Git commit.
2. Discover files with `git ls-tree -r -z <revision>` and adapter globs.
3. Read each blob with `git cat-file`; compute raw SHA-256 over committed bytes.
4. Cache lookup by (repository, revision, path, raw_hash, adapter_id,
   parser_fingerprint). Parse JSON, YAML frontmatter, and CommonMark AST with
   structured parsers; emit SourceDocument, observations, refs, and warnings.
5. Normalize source-native shapes without selecting winners. Preserve raw keys,
   JSON pointers/Markdown spans, nulls, and unknown extension fields.
6. Resolve identity candidates through identity-map.yaml. New or ambiguous
   candidates enter `identity-review`; they MUST NOT silently merge.
7. Reconcile each field using precedence.yaml. Emit ResolvedField and Conflict;
   keep every losing observation and the rule that selected the winner.
8. Run the typed Ref Bridge for command, variant, scenario, locale, and evidence
   refs. Emit exact, alias, redirect, ambiguous, unresolved, or incompatible.
9. Validate schema, unique IDs, reference integrity, graph reachability,
   terminal reachability, cycle bounds, CLI support, provenance coverage,
   freshness, and publication gates.
10. Recompute field-level translation hashes and mark locale records stale.
11. Derive search documents, alias indexes, graph reverse refs, diagnosis facets,
    and community compatibility indexes from validated entities only.
12. Canonicalize all semantic payloads with RFC 8785 JCS, sort collections by
    stable ID, hash shards, then hash the manifest input. Write to a staging
    directory and atomically rename it to snapshots/<snapshot_id>.
```

Incremental builds MUST preserve the same output as a clean build:

- Parse cache key: `repository + revision + path + raw_hash + adapter_id + parser_fingerprint`.
- Dependency index: `source_document_id -> observation_ids -> entity fields -> refs -> search/locale shards`.
- A changed blob reparses only that document, then reconciles affected subjects and reverse references.
- A changed identity rule invalidates every subject named by that rule and all graph/community refs to it.
- A changed precedence rule invalidates the matching field domain, even if source blobs did not change.
- A parser fingerprint change invalidates that adapter family. A schema-major change forces a clean normalize/reconcile pass.
- A locale record rebuild is keyed by `translation_source_hash`; unrelated source edits MUST NOT invalidate it.
- A removed file emits removal observations. An entity becomes a tombstone only after reconciliation confirms no surviving authoritative binding.
- CI MUST compare an incremental build with a clean build for identical semantic digest. Build timestamps and extraction timestamps are excluded from that comparison.

### 3.4 Ref Bridge

The Ref Bridge converts source-native references into stable product references. It is typed because the same token can name a command, a graph, a variant, or prose.

| Source field | Resolution index | Output | Failure behavior |
|---|---|---|---|
| `chains/*: nodes.<key>.cmd` | exact variant name, command alias, identity binding | `command_ref` plus compatible variant selectors | Unresolved command blocks that built-in node and scenario. |
| `nodes.<key>.next`, `edges[].target` | node keys within one graph | edge target node ID | Missing target is a blocking graph diagnostic; no synthetic node. |
| terminal `delegate_graph` and `_intent-map.patterns[].route.graph` | scenario source ID and redirect index | `scenario_ref` | Missing/ambiguous graph blocks route publication. |
| CLI frontmatter `name` | source binding and platform surface | variant ID, then command ID | Same name across surfaces is a candidate, not an automatic merge. |
| Markdown invocation parsed from AST code spans/blocks | invocation and alias index | low-authority relation observation | Ambiguous prose remains unresolved and cannot create identity. |
| docs-site `COMMANDS`/`SCENARIOS` | secondary drift index | comparison finding only | MUST NOT create or overwrite canonical entities. |
| community `dependencies.commands[].command_id` | snapshot command ID/redirect/tombstone index | locked dependency resolution | Unknown, split, tombstoned-without-replacement, or unsupported variant rejects import. |

Resolution records MUST include `input_token`, `source_locator`, `candidate_ids`, `selected_id`, `method`, `confidence`, and `status`. Allowed statuses are `exact`, `alias`, `redirect`, `ambiguous`, `unresolved`, and `incompatible`. A redirect MAY keep old community packages usable after rename or merge. A split MUST return `ambiguous` until the package author selects the intended successor.

The bridge also creates reverse indexes: command -> scenarios, command -> diagnosis rules, source document -> visible fields, locale message -> source field, and community package -> built-in dependencies. These indexes SHOULD drive impact previews before a source revision or schema upgrade is published.

### 3.5 Lifecycle

| Object | Lifecycle | Required behavior |
|---|---|---|
| Source document | discovered -> parsed -> accepted / parse-failed -> removed | Parse failure retains the raw hash and diagnostics; it MUST NOT look like absence. |
| Observation | emitted -> active -> superseded / source-removed | Observations are append-only within a snapshot build record and remain inspectable after losing precedence. |
| Identity candidate | proposed -> accepted / split / rejected | Only accepted bindings can join sources under one `command_id`. |
| Resolved field | verified / conflicted / stale / missing / community-unverified | State changes are deterministic outputs of observations, rules, and freshness checks. |
| Built-in entity | draft -> validated -> published -> deprecated -> tombstoned | Published snapshots are immutable; later states appear in a new snapshot. |
| Scenario | parsed -> bridged -> valid / quarantined / invalid -> published | Structural defects such as `full-lifecycle` dangling targets quarantine the scenario, not the entire catalog. |
| Translation | missing -> draft -> reviewed -> stale -> reviewed / rejected | Source-hash drift causes `stale` immediately; review creates a new locale record revision. |
| Community package | quarantined -> unverified -> validated -> current / outdated / rejected -> promoted | Promotion creates or links a built-in ID through maintainer review; it MUST NOT mutate the original package. |
| Snapshot | building -> blocked / validated -> published -> superseded | Only `published` snapshots are application inputs. Every state retains a manifest and diagnostics. |

Freshness is source-type aware. Git-native definitions are current when read at the manifest revision. Generated sources such as `spec/inventory.json` require declared generation revision or, lacking it, a generated timestamp and coverage comparison; the observed 2026-03-15 date and 29/19 totals make this inventory stale against the 2026-06-26 pinned tree. Guide prose MAY be published stale with a visible label; topology, invocation, required prerequisites, and diagnosis eligibility MUST NOT.

### 3.6 Migration

Schema versions use SemVer. A breaking change to IDs, required fields, node semantics, hash canonicalization, or compatibility interpretation MUST increment the major version. Additive optional fields MAY increment minor; clarifications and validator fixes MAY increment patch but still require a parser fingerprint change when output can change.

Migration rules:

1. Built-in snapshots MUST remain immutable. When source and parser are available, rebuild from the pinned source rather than mutating an old snapshot.
2. Migration code MUST be pure, deterministic, idempotent, and fixture-tested. Every run records `migration_id`, `from_version`, `to_version`, input digest, output digest, tool version, and diagnostics.
3. The reader SHOULD support the current and immediately previous major schema during a declared transition window. Community imports outside that window MUST be migrated in quarantine or rejected with an actionable report.
4. A source rename updates `identity-map.yaml` bindings while preserving `command_id`, variant ID, stable URL, and an alias. No content migration is needed.
5. A command merge chooses a surviving ID, creates redirects from retired IDs, retains tombstones, and rewrites authored refs in a new revision. Community refs MAY resolve through the redirect.
6. A command split creates new IDs and marks the old ID `split`; automatic ref migration MUST NOT guess. Built-in and community scenarios become `needs-review` until each reference is assigned.
7. Translation migration preserves a reviewed translation only when its recomputed `translation_source_hash` matches. Field moves require an explicit message-key alias; text changes require review.
8. Community package migration MUST preserve author, license, lineage, source evidence, and the pre-migration package digest. It MUST rerun privacy and compatibility validation after transformation.
9. Hash algorithm changes create a new `hash_epoch` and snapshot ID. Old hashes MUST remain verifiable through their algorithm prefix.
10. Tombstones MUST survive at least the supported community compatibility window and SHOULD include replacement, split candidates, reason, and first/last revision.

## 4 File Index

| File | Contents |
|---|---|
| [analysis.md](analysis.md) | Role Mandate; Decision Digest; Filesystem Layout; YAML Schemas; Indexer Algorithm; Ref Bridge; Lifecycle; Migration; File Index; Outstanding TODOs |
| [analysis-F-001-source-registry-snapshot-builder.md](analysis-F-001-source-registry-snapshot-builder.md) | Source adapters, deterministic hashing, incremental build DAG, snapshot publication |
| [analysis-F-002-command-catalog-cli-variants.md](analysis-F-002-command-catalog-cli-variants.md) | Stable identity, CLI variant boundaries, search and comparison projections |
| [analysis-F-003-initial-command-diagnosis.md](analysis-F-003-initial-command-diagnosis.md) | Auditable profile, candidate and exclusion records, confidence and CLI gates |
| [analysis-F-004-bounded-scenario-graph-explorer.md](analysis-F-004-bounded-scenario-graph-explorer.md) | Graph normalization, reference bridging, structural validation, linear projection |
| [analysis-F-005-provenance-conflict-freshness.md](analysis-F-005-provenance-conflict-freshness.md) | Observation ledger, field reconciliation, conflicts, freshness, tombstones |
| [analysis-F-006-chinese-first-localization-pipeline.md](analysis-F-006-chinese-first-localization-pipeline.md) | Message keys, field hashes, protected tokens, stale translation behavior |
| [analysis-F-007-community-scenario-packages.md](analysis-F-007-community-scenario-packages.md) | Portable package contract, isolation, compatibility, lineage, graph dependencies |
| [analysis-F-008-conditional-knowledge-closure.md](analysis-F-008-conditional-knowledge-closure.md) | Terminal signals, closure policy rules, optional recommendation records |

## 5 Outstanding TODOs

- Bootstrap `identity-map.yaml` for the pinned revision and require SME review for all same-name cross-surface candidates; owner: Data Architecture + SME.
- Decide whether the three unresolved graph commands are removed upstream, renamed, or represented as unavailable historical variants; owner: Maestro maintainers.
- Resolve or explicitly quarantine the `full-lifecycle` dangling targets before F-004 built-in publication; owner: Scenario maintainers.
- Choose the production RFC 8785/JCS implementation and verify byte-for-byte parity on Windows and CI Linux; owner: Platform Engineering.
- Define blocking versus warning policy for `argument_hint: missing` on Claude skills that lack an invocation statement in the body; owner: Product + Data Architecture.
- Specify the diagnosis scoring/rule schema and create a labeled scenario corpus; owner: SME + Test Strategy.
- Establish translation reviewer identities, protected-token extraction rules, and stale-content SLA; owner: Localization.
- Define the SPDX license allowlist, secret/absolute-path detectors, and maximum package graph size for community import; owner: Security + Product.
- Decide snapshot retention and tombstone compatibility windows before public community packages are accepted; owner: Product Operations.
