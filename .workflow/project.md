# Project: maestro-wiki

## What This Is

maestro-wiki is a documentation and knowledge workspace for the Maestro Flow project. It is intended for maintainers and users who need a structured, searchable view of Maestro Flow concepts, workflows, and operating guidance.

## Core Value

Provide accurate, navigable knowledge that stays aligned with the `maestro-flow` submodule.

## Requirements

### Validated

(None yet - ship to validate)

### Active

- [ ] Organize Maestro Flow concepts and workflows into a maintainable wiki.
- [ ] Keep documentation traceable to the pinned `maestro-flow` source revision.
- [ ] Support progressive specification, planning, and implementation through Maestro workflow artifacts.

### Out of Scope

- Modifying the `maestro-flow` implementation during wiki initialization - the submodule is a source reference.

## Context

The repository currently contains the `maestro-flow` Git submodule pinned to commit `125c61e8fbc4415a4d96342b0903d55a3ce8428b`. Existing local knowledge-index directories under `.workflow/` are retained and are not overwritten by initialization.

## Constraints

- **Source integrity**: Documentation must identify the source revision it describes to reduce drift.
- **Repository boundary**: Product code belongs to the `maestro-flow` submodule; wiki workflow artifacts belong to this repository.

## Tech Stack

- **Language**: Markdown and JSON
- **Framework**: Maestro Flow workflow tooling
- **Database**: Local Maestro knowledge indexes, where applicable

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Track Maestro Flow as a Git submodule | Preserve an explicit, reproducible source revision | Accepted |
| Keep initialization artifacts under `.workflow/` | Match Maestro conventions and isolate workflow state | Accepted |

## Stakeholders

- Maestro Flow maintainers and users

---
*Last updated: 2026-07-11 after initialization*
