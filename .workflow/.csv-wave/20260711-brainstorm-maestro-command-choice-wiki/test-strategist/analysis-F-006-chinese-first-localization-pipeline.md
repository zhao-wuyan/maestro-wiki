# F-006 Test Strategy: Chinese-First Localization Pipeline

## 1 Quality Objective

F-006 MUST make `zh-CN` the default explanation layer while preserving technical truth. Every translatable record MUST bind a stable `message_key` to its source field/hash/revision and review state. Source change MUST make the translation stale immediately; the product MUST NOT translate command names, invocation syntax, arguments, paths, schema keys or hashes.

## 2 Locale Contract

Required fields SHOULD include `message_key`, `locale`, `value`, `source_entity_id`, `source_field`, `translation_source_hash`, `source_revision`, `translation_status`, `reviewer` and `reviewed_at`. Tests MUST enforce:

- unique `(message_key, locale)` pairs and stable keys across copy edits;
- source field exists and its current hash can be recomputed;
- `current` only when hash/revision and review policy match;
- explicit states for draft/unreviewed, current, stale, conflicted and missing;
- fallback order does not lose the stale/conflict label;
- locale records are separate from structural command/graph records.

## 3 Test Corpus

| Corpus | Examples | Purpose |
|---|---|---|
| Technical tokens | `maestro-next`, `$maestro-next`, `/spec-add`, `--dry-run`, `C:\path`, `.workflow/state.json`, `source_revision`, SHA-256 | Exact preservation and copy/search behavior. |
| Mixed language | Chinese sentence with English command, CLI name and code span | Segmentation, punctuation and screen-reader output. |
| Long text | Longest command names, long Chinese reason/edge label, unbroken path/hash | Responsive wrapping, node/card stability and drawer overflow. |
| Unicode | NFC/NFD, full-width punctuation, emoji in community author text, surrogate/error bytes | Normalization policy and robust parsing without identity corruption. |
| Search aliases | Chinese title/alias, English canonical name, invocation, optional pinyin initials | Search recall without making pinyin authoritative. |
| Drift mutation | Change one source clause/block while leaving translation unchanged | Immediate stale status and labelled fallback. |

## 4 Drift and Translation Tests

1. Build a current translation, mutate one source behavior clause, rebuild and assert `stale` before UI publication.
2. Change only whitespace or Markdown presentation according to the canonical source-field policy; verify whether the hash intentionally remains stable. Hash granularity MUST be documented and tested.
3. Mark source field `conflicted`; translation MUST NOT present one interpretation as verified current text.
4. Delete or split a source field; affected message keys become missing/stale with migration diagnostics rather than silently rebinding by display text.
5. Add a future locale with partial coverage. Missing strings fall back predictably and retain source/trust state.
6. Rebuild on Windows/Linux with CRLF/LF source material. Semantic source hash MUST be stable for equivalent content, while raw blob provenance remains exact.
7. Update reviewer or review timestamp only; semantic product digest changes only if policy declares that metadata authoritative.

The ComfyUI Chinese documentation's `translationSourceHash` and `translationBlockHashes` pattern supports block-level drift detection. This product SHOULD adapt that idea to stable resolved-field or clause hashes, not copy ComfyUI's content model wholesale.

## 5 Search and UI Tests

- Every published command MUST be retrievable by Chinese title/alias, English canonical name and exact invocation.
- Search ranking SHOULD prioritize exact technical token matches and MUST NOT normalize away hyphens, `$`, `/` or case where invocation meaning changes.
- Stale results MUST show status in result rows and details; a stale translation MUST NOT be the only displayed current explanation.
- Commands, paths and arguments use code semantics and remain copyable; screen readers SHOULD announce code tokens intelligibly without duplicated punctuation.
- Desktop and mobile tests MUST cover long Chinese, English fallback, mixed CLI badges, 200% text zoom and 400% page zoom without overlap or control movement.
- Locale switching MUST preserve route, filters, selected graph node and evidence drawer target.
- Automated a11y MUST be supplemented by NVDA/VoiceOver reading-order checks for mixed Chinese/English and status announcements.

## 6 Coverage and Release Gates

| Gate | Target |
|---|---|
| Technical token preservation | 100% exact |
| Source-hash drift detection | 100% on mutation suite |
| Duplicate message keys | 0 |
| Current translation with mismatched source hash | 0 |
| Search recall by Chinese/English/invocation | 100% for published commands |
| Critical/serious accessibility issues | 0 |
| Long-string layout overlap | 0 on defined viewport matrix |

Repository evidence: `workflows/chinese-response.md`, mixed-language Codex/Claude definitions, `guide/*.md`, and the pinned CRLF/no-BOM source corpus. External evidence: [ComfyUI Chinese template documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx).

