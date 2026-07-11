# F-006 Chinese-first Localization Pipeline - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-001](analysis-F-001-source-registry-snapshot-builder.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## Data Outcome

Make `zh-CN` the default authored reading layer while preserving technical names, arguments, paths, code, schema keys, and invocation syntax exactly. Locale records MUST be separated from command/graph facts and MUST carry field-level source hashes, review state, reviewer, and review time. A source change MUST mark affected translations stale in the same build.

## Source Reality

Localization input is heterogeneous:

- CLI frontmatter contains English descriptions plus Chinese/English bodies and code-like invocations.
- Workflows are mostly plain Markdown; only four of 122 files have frontmatter.
- Guides mix plain Markdown and title-only YAML frontmatter. `guide/harvest-guide.md:1-3` has only `title`, while `guide/maestro-workflow-diagnosis.md` begins directly with a heading.
- `workflows/chinese-response.md:1-20` gives style guidance: Simplified Chinese, English technical terms, and unchanged code/commands/paths.
- Existing `QuickStartPage.tsx:38-60` embeds parallel `zh`/`en` objects in source code. It is drift evidence, not the new translation store.

The adapter MUST use YAML and CommonMark parsers. Regex-only line extraction SHOULD NOT be used for full documents because fenced code, tables, inline code, and optional frontmatter affect protected-token handling.

## Message Identity

Message keys bind stable entity identity and semantic field, not source path:

```text
command.<command_id>.title
command.<command_id>.summary
variant.<variant_id>.constraint.<constraint_id>
scenario.<scenario_id>.title
scenario.<scenario_id>.edge.<edge_id>.label
diagnosis.reason.<rule_id>
closure.<policy_id>.reason
```

A source rename or file move MUST NOT change a message key. A command split creates new keys and makes the old translation require explicit reassignment. Reusable generic UI messages MAY use product-scoped keys, but Maestro semantic claims MUST retain a subject/field binding and evidence.

## Translation Source Hash

```text
translation_source_hash = sha256(JCS({
  subject_ref,
  source_field_path,
  source_text,
  protected_tokens,
  placeholder_schema
}))
```

The hash MUST be field-specific. It MUST NOT include source revision, source path, extraction time, or unrelated fields. Therefore a new revision with identical selected source text remains current; a changed invocation token, placeholder, or source sentence becomes stale.

`source_revision` remains stored for audit. A locale record is current only when its stored hash equals the current computed hash and its status is `reviewed`. Review after a stale change creates a new record revision; history SHOULD remain queryable.

## Locale Record

```yaml
locale_message:
  locale: zh-CN
  message_key: command.cmd_<id>.summary
  subject_ref: command:cmd_<id>
  source_field_path: summary
  source_text: <current-source>
  translation_text: <reviewed-Chinese>
  protected_tokens: [maestro-next, "$maestro-next", "--dry-run"]
  placeholders: [{ name: command, type: string }]
  translation_source_hash: sha256:<hex>
  source_revision: <git-revision>
  translation_status: draft | reviewed | stale | rejected | missing
  reviewer: <id-or-null>
  reviewed_at: <RFC3339-or-null>
  provenance: [ev_<id>, ...]
```

Technical token extraction MUST include inline/fenced code, command names, flags, paths, schema keys, placeholders, and explicit protected spans. Validation MUST compare token multisets and placeholder types between source and translation. Translators MAY add Chinese explanation around a token but MUST NOT alter `$maestro-next`, `/maestro-next`, `Skill()`, `--dry-run`, or file paths.

## Stale and Fallback Behavior

| Status | Presentation | Search |
|---|---|---|
| `reviewed` | Show Chinese by default; provenance available | Index Chinese, aliases, source name, invocation |
| `draft` | Maintainer preview only | Exclude from public default index |
| `stale` | Show explicit stale label and latest source fallback; never call current | MAY retain old Chinese at lower weight with stale facet |
| `missing` | Show marked source text and technical identifiers | Index source text and invocation |
| `rejected` | Do not publish translation | Source fallback only |

Stale status MUST be consistent across catalog, diagnosis, graph, search, and community preview because all surfaces read the same locale shard. Search SHOULD index Chinese aliases and MAY add pinyin initials as a derived, non-authoritative field.

## Incremental Localization

- Source-field changes invalidate only message keys bound to the changed field.
- Identity redirects remap message-key aliases; splits require review.
- Protected-token extractor changes alter its parser fingerprint and recompute affected hashes.
- Locale-only edits rebuild locale and search shards without reparsing Maestro sources.
- Clean and incremental builds MUST produce identical stale/current states.
- Snapshot diff SHOULD show added, changed, stale, re-reviewed, missing, and removed messages.

## Community Locale Compatibility

Community packages MAY carry locale records in their namespace. They MUST use the same hash and token rules, identify source text, and remain `community-unverified` until package validation. A community translation MUST NOT override a built-in key. Forks preserve locale lineage and recompute source hashes after graph/message changes.

## Acceptance Contract

- Changing one source summary MUST stale only its bound translations, not the entire source file.
- Changing a protected flag or placeholder MUST stale the translation and fail token validation until corrected.
- Source file rename with unchanged identity/text MUST retain current translation state.
- Chinese, English canonical name, aliases, and invocation syntax MUST all find the same command.
- Long Chinese text and untranslated source fallback MUST use the same data contract on desktop and mobile.

## Open Decisions

- Define reviewer identity and approval workflow for built-in `zh-CN` content.
- Choose block granularity for long guide-derived explanations.
- Decide whether stale translations remain visible by default or require user expansion; guidance requires visible stale state either way.
- Define pinyin generation library/version as part of the search-index fingerprint.

