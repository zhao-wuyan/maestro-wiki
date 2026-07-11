# F-006 Chinese-First Localization Pipeline

[Back to UI analysis](analysis.md) | Related: [F-002](analysis-F-002-command-catalog-cli-variants.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## UI Decision

Author navigation, explanations, diagnosis reasons, edge labels, empty/error copy, and scenario summaries in `zh-CN`, while rendering command names, invocation syntax, arguments, paths, schema keys, hashes, and CLI labels exactly as source data. Translation freshness MUST be visible when it affects meaning, and stale copy MUST NOT appear as current.

## Typography and Mixed-Language Rules

| Content | Font / layout | Wrapping rule |
|---|---|---|
| Chinese UI and prose | `Inter, "Segoe UI", "Microsoft YaHei UI", system-ui, sans-serif`; 16px body, 14px compact UI, 13px labels | Normal Chinese line breaking; prose max 65-75ch equivalent; no negative letter spacing. |
| Command names | JetBrains Mono/Cascadia Code fallback, 14px/1.4 | Wrap to two lines in cards/nodes using punctuation-aware breaking; full value remains in accessible name/title. |
| Invocation and paths | Monospace code row with copy action | Preserve exact token sequence; horizontally scroll inside the code row rather than splitting flags/paths ambiguously. |
| Hashes/revisions | Monospace, shortened visually | Middle/end ellipsis MAY be used visually; copy and accessible value remain complete. |
| Mixed labels | UI font with technical token in inline code style | Keep Chinese explanation and source token visually distinct without overusing monospace. |

Font size MUST remain fixed by component and MUST NOT scale with viewport width. All layouts MUST tolerate long Chinese labels, English names, CLI prefixes, and 200% zoom. Buttons and tabs wrap to a second line when necessary while preserving stable height constraints; icon-only controls are preferred for familiar actions such as copy/close/zoom.

## Content Model in the Interface

- `message_key` is never exposed to ordinary users; maintainers MAY inspect it in locale diagnostics.
- Search indexes Chinese title/aliases, English canonical name, original invocation, and optional pinyin initials. Match highlighting MUST not break code tokens.
- A future locale switch belongs in settings/utility navigation, not as a dominant page control. Default locale is `zh-CN`.
- Untranslated content displays current source text with `源文` label, source language, and trust/freshness status. It MUST NOT show an empty region.
- Stale translation displays `译文已过期` beside the affected block, followed by the latest source text or a clear switch action. The stale label links to source-hash evidence.
- Technical source text MAY remain English even within Chinese prose; the UI SHOULD explain meaning around it rather than translating the invocation.

## Locale Status Surface

Maintainers receive a localization diagnostics table with message key, surface, locale, source revision/hash, translation hash/status, reviewer, reviewed time, and affected command/scenario. Filters include `缺失`, `待审`, `已验证`, and `已过期`. A source-hash change visually groups all invalidated messages, but each message retains its own review state.

Ordinary users see locale status only when it changes trust or comprehension. A verified Chinese block has no decorative verification badge. Stale, untranslated, or source-fallback blocks receive concise inline notices and the shared evidence drawer.

## States and Accessibility

| State | User-facing treatment |
|---|---|
| Verified translation | Render Chinese normally; no extra badge unless provenance is opened. |
| Stale translation | `译文已过期` icon/text, latest source excerpt, and evidence link. |
| Missing translation | `暂以源文显示` plus source-language label; retain stable layout. |
| Review pending | Maintainer-only by default; ordinary users see source fallback if semantics are not approved. |
| Mixed search result | Highlight Chinese/English match and state which field matched when useful. |
| Locale load failure | Fall back to bundled `zh-CN` or source text; do not mix unrelated snapshot locale shards. |

Screen-reader names MUST read command tokens predictably and keep Chinese labels separate from hashes/paths. Language attributes SHOULD be applied to source-language excerpts and future locales. Tooltips and truncation are never the sole way to access full translated or source text.

## Responsive Acceptance

- At 375px, long command names wrap without pushing CLI/trust labels outside the row; those labels may move below the title.
- Invocation rows scroll internally and retain a visible copy button outside the scrollable text area.
- Chinese buttons, tabs, and segmented options meet 44px touch targets and do not clip at 200% zoom.
- Stale/source fallback blocks remain readable without side-by-side columns on mobile.
- The same message key/state renders consistently in diagnosis, catalog, graph linear view, details, and plaza.

## Evidence

- [Session guidance sections 1.2, 4.7, 5, 8.1, and F-006](../guidance-specification.md) requires `zh-CN`, stable locale keys, source-hash freshness, and exact technical strings.
- [Design research: ComfyUI translation hashes](../design-research.md) provides external evidence for source/block-hash stale detection.
- [DESIGN.md: Typography, Overview, Do/Don't, and responsive test sizes](../../../impeccable/DESIGN.md) sets Inter/monospace roles, fixed type, and long-text validation.
- [Product Manager F-006](../product-manager/analysis-F-006-chinese-first-localization-pipeline.md) treats Chinese content as a trustworthy authored layer, not cosmetic translation.

