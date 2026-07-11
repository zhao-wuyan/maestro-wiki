# F-006 UX Analysis: Chinese-first Localization Pipeline

[Back to UX index](analysis.md)

## UX Decision

Chinese is the default explanation layer, while command names, invocations, flags, file paths, schema keys, and CLI labels remain original technical text. The UI MUST NOT translate protected tokens or hide source-language content when a Chinese translation is stale.

## Language Layers

Each visible fact SHOULD compose:

- Chinese task explanation.
- Original command or entity name.
- Selected CLI invocation.
- Locale review status when not current.
- Source text fallback when translation is missing or stale.

For example, a command row may show “选择最合适的下一条原子命令” beside $maestro-next, not a translated command alias. A variant switch changes the invocation while keeping the shared Chinese purpose stable.

The language switch MUST retain route, command, variant, diagnosis profile, scenario node, filters, and branch choices. Guided and Compact modes use the same message keys.

## Search and Input

Search MUST index:

- Reviewed Chinese explanation and synonyms.
- Source-language name and description.
- Canonical name and aliases.
- Exact invocation and argument tokens.
- Scenario goal and lifecycle labels.

Exact technical matches SHOULD outrank fuzzy translated matches. Search results SHOULD highlight which field matched without rewriting the query. Pinyin support MAY be added later but MUST NOT replace Chinese-character indexing.

Natural-language diagnosis accepts Chinese or English. The original task text remains visible in the profile summary. The product MUST preserve unmatched text as evidence of user intent rather than silently reducing it to a known tag.

## Drift and Fallback

When translation_source_hash changes:

1. The translated field becomes “译文已过期.”
2. The interface shows the marked source content or a reviewed previous translation plus a stale warning according to policy.
3. Search MAY retain the stale translation for discoverability but MUST label the result and SHOULD rank current content first.
4. A stale translation MUST NOT be displayed as current in diagnosis reasoning.

The hash model in [ComfyUI Chinese template documentation](https://raw.githubusercontent.com/Comfy-Org/docs/main/zh/interface/features/template.mdx) provides external evidence for binding translations to source and block hashes. This product should apply the same principle at normalized field level.

## Layout and Accessibility

Mixed Chinese and technical English MUST wrap without clipping. Command rows and graph nodes use stable dimensions; long descriptions move to detail instead of expanding every item. Technical strings SHOULD use a command font, while explanatory copy remains in the UI font.

Use lang=zh-CN for Chinese regions and lang=en for English phrases when it improves pronunciation. Code-like invocations MUST remain selectable as one coherent string. Screen-reader labels SHOULD expand unclear status abbreviations but preserve literal CLI names.

At 200% zoom and 320 CSS pixel reflow, language switching MUST NOT move the current command out of context. Mobile detail sheets SHOULD place the invocation near the top and keep translation status adjacent to the affected field.

## Evidence and Handoff

- Guidance section 8.3 defines stable locale keys, source-field hashes, protected tokens, review states, and stale behavior.
- design-research.md records ComfyUI translationSourceHash and translationBlockHashes as a relevant external pattern.
- F-002 supplies bilingual catalog indexing; F-003 uses localized profile labels; F-004 localizes branch conditions without changing graph semantics; F-005 displays translation trust separately.
- Acceptance MUST cover Chinese query, English name query, exact invocation query, stale translation, missing translation, locale switch during a graph path, and long mixed-language strings.
