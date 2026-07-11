# F-007 Test Strategy: Community Scenario Packages

## 1 Quality Objective and Threat Model

F-007 MUST treat every submitted/imported package as hostile bytes until validation completes in an isolated namespace. A package MUST NOT execute commands, scripts or remote assets, write built-in data, escape storage, enter the active search index or receive a trusted badge before schema, safety, license and compatibility gates pass.

Threats include parser denial of service, excessive nesting/size, prototype-pollution keys, path traversal, Windows/UNC/absolute paths, sensitive local data, malicious URL schemes, tracking assets, unknown command IDs, fabricated CLI variants/evidence, incompatible revisions, forged lineage, duplicate IDs and trust laundering through popularity.

## 2 Package Contract Fixtures

A valid human-readable package SHOULD include schema/package/scenario version, stable scenario ID, author, license, descriptions, graph, dependencies, CLI support, Maestro revision range, evidence refs, lineage and digest. Test fixtures MUST include:

| Fixture class | Examples | Expected result |
|---|---|---|
| Minimal valid | One bounded graph, known command IDs, compatible CLI/revision, declared license | Validated in community namespace; canonical export/import equality. |
| Full valid | Decisions, loop bounds, multiple locales, dependencies and fork lineage | Dependency preview, graph validation, lineage/diff preserved. |
| Schema malformed | Missing version/license/author, duplicate IDs, wrong types, unknown major | Reject with stable machine-readable codes. |
| Graph invalid | Dangling edge, unreachable terminal, unbounded cycle, over depth/fan-out/node budget | Reject/quarantine before rendering. |
| Compatibility invalid | Unknown command, unavailable CLI, revision outside range, missing dependency | Reject or mark incompatible; MUST NOT become `current`. |
| Privacy leak | `C:\Users\...`, UNC path, private repo URL/ID, `${TOKEN}`, session transcript, env value | Reject/redact according to explicit policy; report exact field without echoing secrets. |
| Active content | `javascript:`, dangerous `data:` URL, HTML event handler, script/template payload, remote image beacon | Reject; validator and preview MUST make zero outbound requests. |
| Resource abuse | Deep nesting, huge strings/arrays, regex bombs, many edges, compressed/encoded payload if supported | Fail within CPU/memory/time budgets; no crash or partial import. |
| Lineage fraud | Missing parent version, digest mismatch, cyclic parent links, fork claiming built-in ID | Reject or mark unverified; built-in namespace remains immutable. |

## 3 Security and Fuzz Tests

- Apply byte-size, nesting, collection-count and string-length limits before or during streaming parse.
- Reject dangerous object keys such as `__proto__`, `constructor` and `prototype` at every depth.
- Normalize path separators, decode percent/Unicode forms and test traversal after each normalization step.
- URL policy MUST use structured parsing and an allowlist; string-prefix checks alone MUST fail mutation tests.
- Preview MUST render escaped text only and MUST NOT fetch assets, follow links, resolve local files or hydrate executable Markdown/HTML.
- Property-based schema generators and mutation fuzzers MUST run with fixed seeds; minimized counterexamples become regression fixtures.
- Fuzz targets MUST have zero unhandled exception, hang, built-in write, network request or path escape. Security failures MUST retain immutable input digest and sanitized diagnostics.

## 4 Compatibility, Round-Trip and Isolation

1. Import -> validate -> canonical export -> re-import MUST preserve semantic graph, metadata, dependencies, locales, evidence refs and lineage.
2. Key order and harmless whitespace MAY change; canonical digest MUST remain stable.
3. Supported revision boundary cases (inclusive min/max), invalid ranges and unknown schema major MUST be tested.
4. Command/variant compatibility MUST use the selected snapshot, not package claims alone.
5. Quarantine, validated and rejected storage paths MUST be mutually inaccessible through IDs or search.
6. Failure at any stage MUST leave no half-validated index entry. Retrying the same digest SHOULD be idempotent.
7. Promotion to built-in MUST create reviewed lineage/new built-in identity, complete evidence and full regression replay; community popularity MUST NOT authorize promotion.
8. Community service outage MUST NOT break built-in/static browsing; cached validated items MAY remain readable with last validation revision.

## 5 UX, Accessibility and Trust Tests

- Import MUST show dependency, CLI/revision, privacy, license and validation preview before activation.
- Statuses `unverified`, `validated`, `current`, `outdated`, `rejected` MUST use text/icon semantics and expose validation revision.
- Rejected content MUST not render active links/assets; errors must identify actionable categories without exposing secrets.
- Keyboard and screen-reader users MUST complete file selection, preview review, validation and rejection recovery.
- Listings SHOULD rank compatibility, validation, task match and author trust above downloads/likes. A ranking test MUST prove popularity cannot elevate incompatible/unverified content over current compatible content.

## 6 Release Gates and External Patterns

Curated malicious corpus rejection/quarantine MUST be 100%. Valid package canonical round-trip MUST be 100%. Unknown major, incompatible revision/CLI, missing license and invalid graph MUST fail closed. Fuzz campaigns MUST meet explicit time/memory budgets with zero escape/network/built-in write.

ComfyUI demonstrates portable graph JSON, dependency previews and privacy risks in sharing; Node-RED separates nodes/flows/collections; n8n demonstrates task- and creator-based discovery. This product SHOULD adopt structured sharing and dependency visibility while preserving a stricter trust boundary and bounded read-oriented graph.

