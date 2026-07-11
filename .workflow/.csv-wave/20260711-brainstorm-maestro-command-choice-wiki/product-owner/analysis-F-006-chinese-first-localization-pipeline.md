# F-006 Product Contract: Chinese-first Localization Pipeline

## Decision

`zh-CN` is the default reading layer, while source facts and technical syntax remain locale-neutral. Every translatable message MUST use a stable message key and bind its review state to the exact source field hash. Translation freshness is therefore data, not editorial memory.

## User Outcome

A Chinese-speaking user receives clear task and decision explanations without losing exact Maestro command names, paths, arguments, or CLI distinctions. A reviewer can see whether a translation is current, stale, unreviewed, or a labelled source fallback.

## MVP Scope

The MVP MUST:

1. Keep structural command, variant, graph, evidence, and package records separate from locale records.
2. Use stable `message_key` values for titles, summaries, diagnosis reasons, edge labels, prerequisites, effects, and terminal explanations.
3. Store locale, translated text, source field hash, source revision, translation status, reviewer, and review time.
4. Set `zh-CN` as default while preserving original command names, invocation syntax, arguments, paths, code, schema keys, and case.
5. Mark only affected translations stale when their bound source field hash changes.
6. Show a labelled latest-source fallback when current Chinese text is unavailable or stale according to policy.
7. Index Chinese title and aliases, English canonical name, exact invocation, and optionally pinyin initials as a non-authoritative aid.
8. Allow a future locale to use the same keys, provenance, review, and freshness rules without changing command IDs or graph data.

The MVP MUST NOT include a machine-translation service, translation-memory platform, reviewer account system, or full-language parity requirement. It MUST NOT present stale text as current or translate technical invocation tokens.

## Backlog Slices

| Slice | Deliverable | Acceptance signal |
|---|---|---|
| F006-A Locale schema | Stable keys and field-hash-bound locale records | Locale changes do not alter structural IDs. |
| F006-B Chinese baseline | `zh-CN` messages for released built-in catalog, diagnosis, and scenarios | Every released built-in path has current Chinese primary copy or labelled fallback. |
| F006-C Drift | Hash comparison and stale transition | Editing one source field stales only its dependent messages. |
| F006-D Fallback/status | Current, stale, unreviewed, missing, and source-fallback presentation | No stale message uses current styling or status. |
| F006-E Search/future locale | Multi-script index and locale-neutral interfaces | Chinese aliases and exact English syntax reach the same stable entity. |

## Acceptance Criteria

- Default locale MUST be `zh-CN`.
- Technical identifiers and invocations MUST match the normalized source exactly.
- Every translated message MUST include `translation_source_hash`, `source_revision`, `translation_status`, `reviewer`, and `reviewed_at`, with nullable review fields allowed for unreviewed content.
- A source field hash change MUST transition dependent current translations to stale before publication.
- Stale content MUST show status and SHOULD fall back to the latest source text with an explicit source-language label.
- Search MUST match Chinese labels, Chinese aliases, English canonical names, and invocation syntax.
- Adding a fixture locale MUST require locale data only, with no change to command, variant, graph, diagnosis, or package identity.
- Desktop and mobile UI MUST verify long Chinese text, longest command names, and mixed Chinese/English strings without overlap or layout movement.

## Evidence

- [ComfyUI Chinese template documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx) carries translation source and block hashes, providing a practical stale-detection pattern.
- `maestro-flow/workflows/chinese-response.md` provides repository-native Chinese technical-writing context.
- `maestro-flow/docs-site/src/client/pages/QuickStartPage.tsx` mixes manually maintained Chinese and English command content, illustrating the drift risk of embedding translations in page code.
- The independent product requirement in `guidance-specification.md` makes Chinese the primary reading layer without changing technical syntax.

## Dependencies And Risks

F-006 depends on F-001 field identities and F-005 hashes/status. The major risk is choosing message granularity that is too coarse, causing unnecessary stale churn, or too fine, creating review overhead. Message keys SHOULD bind to meaningful product fields rather than arbitrary rendered fragments.

## Done

F-006 is Done when `zh-CN` is the default across released built-in journeys, exact syntax is preserved, hash drift produces correct stale states, fallback is labelled, multi-script search works, and a second-locale fixture can be added without structural schema changes.
