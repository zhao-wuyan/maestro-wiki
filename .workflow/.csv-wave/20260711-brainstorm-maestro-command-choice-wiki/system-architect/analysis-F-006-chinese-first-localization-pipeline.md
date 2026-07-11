# F-006 Chinese-first Localization Pipeline

## Architectural Decision

Localization is a versioned content pipeline layered over structural snapshot fields. `zh-CN` MUST be the default authored reading layer, while command names, arguments, invocations, paths, IDs, and schema keys MUST remain source-exact. Each locale message MUST bind to a stable `message_key` and the exact source-field hash/revision it translates.

Locale bundles, fallback metadata, and multilingual search fields are generated statically. A translation-management service MAY be added later, but the published locale contract remains immutable and deployable without it.

## Locale Record and Lifecycle

`LocaleMessage` contains `message_key`, locale, value, source entity/field, `translation_source_hash`, source revision, status (`unreviewed`, `current`, `stale`, `rejected`, `missing`), translator/reviewer, reviewed time, and evidence/notes.

State transitions are:

`missing -> unreviewed -> current -> stale -> {current after review | rejected}`

A source-field hash change MUST move only linked `current` messages to `stale`. A stale message MUST NOT be presented as current. Display resolution is: current requested locale; labelled stale requested locale plus current source where policy allows; current fallback locale; source-exact value. Structural facts never pass through translation lookup.

## Build and Search Pipeline

1. Normalization emits stable translatable field keys and source hashes.
2. Locale compiler joins messages by `message_key`, validates placeholders/Markdown/link policy, and computes status.
3. Publisher emits locale bundles per locale and entity shard, plus a stale/missing coverage report.
4. Search builder indexes reviewed Chinese labels/aliases, source-language canonical names, exact invocation syntax, and optional pinyin initials as a low-authority auxiliary field.

Message granularity SHOULD be field/block level so a changed paragraph does not stale an unrelated title. Placeholder schemas MUST be validated across locales. Fallback UI MUST visibly identify source text and stale status rather than silently mixing languages.

## Updates, Deployment, and Observability

The source snapshot can promote with allowed stale explanatory translations only under the configured release policy. Essential navigation/diagnosis message gaps MAY block a locale release even when command facts are valid. Locale artifacts use the same snapshot hash and MUST NOT be mixed across snapshots.

Metrics include current/stale/unreviewed/missing counts by locale and field class, median stale age, fallback rate, placeholder failures, search coverage, and review throughput. Client telemetry SHOULD record locale/status/fallback events only, not message contents.

## Errors and Verification

- `LOCALE_SOURCE_HASH_MISMATCH`: mark stale before publish.
- `LOCALE_PLACEHOLDER_MISMATCH`: reject message.
- `LOCALE_UNSAFE_MARKUP`: reject or sanitize according to policy.
- `LOCALE_ORPHAN_KEY`: retain diagnostic; do not ship as current content.
- `LOCALE_BUNDLE_MISMATCH`: client rejects bundle from another snapshot.

Verification MUST change individual source fields and assert only linked messages stale; test placeholder parity and source fallback; search Chinese/English/alias/invocation forms; verify long Chinese text and technical tokens; and replay locale compilation deterministically.

## Evidence

- Guidance requires stable message keys, source hashes, stale display, and multilingual search: `guidance-specification.md:205-217`.
- Design research identifies ComfyUI's `translationSourceHash`/block-hash pattern: `design-research.md:42-64`.
- Maestro's Chinese response guidance preserves technical terms while using simplified Chinese: `maestro-flow/workflows/chinese-response.md:1-7`.
- The product boundary keeps technical names/invocations unchanged: `guidance-specification.md:209-215`.

