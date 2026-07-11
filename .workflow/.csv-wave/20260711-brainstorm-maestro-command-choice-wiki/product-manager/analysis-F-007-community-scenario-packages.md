# F-007 Community Scenario Packages

[Back to product analysis](analysis.md) | Related: [F-004](analysis-F-004-bounded-scenario-graph-explorer.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## Product Outcome

Let people exchange reusable scenario graphs without weakening the built-in catalog’s authority, privacy, or revision guarantees.

## MVP Boundary

MUST support human-readable versioned export, dependency/compatibility preview, isolated import, validation, license/authorship, fork lineage, and explicit community status. Default export MUST exclude absolute paths, environment values, private repository identifiers, session content, and undeclared assets. Valid packages MUST round-trip; malicious/incompatible fixtures MUST fail before entering active storage. ComfyUI sharing and Node-RED collections support the package model; n8n’s 10,000+ marketplace examples show why task fit and compatibility SHOULD outrank popularity.

## Decisions and Metrics

- P2 after built-in provenance and graph validation mature.
- Success: 100% safety fixtures rejected, 100% valid fixtures losslessly round-trip, every listing shows validation revision and compatibility.
- Community content MUST NOT receive built-in status without maintainer review and regression evidence.

## Dependencies and Risks

Depends on F-004 graph schema and F-005 status/evidence. Largest risks are supply-chain abuse, privacy leakage, moderation load, and version drift. Public publishing MAY begin as curated submission rather than open upload.

