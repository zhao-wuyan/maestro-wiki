# F-003 Initial Command Diagnosis

[Back to product analysis](analysis.md) | Related: [F-002](analysis-F-002-command-catalog-cli-variants.md), [F-004](analysis-F-004-bounded-scenario-graph-explorer.md)

## Product Outcome

Deliver the product’s core success moment: a defensible initial command for the user’s current goal and state, with a bounded continuation rather than comprehensive training. See guidance D9 and section 9.1.

## MVP Boundary

MUST use the five Diagnosis Profile dimensions and return one primary plus no more than two alternatives, with rationale, exclusions, prerequisites, outputs, complexity, CLI support, confidence, and evidence state. It MUST preserve unmatched input. Low-confidence or conflicting fixtures MUST enter comparison instead of manufacturing certainty. `_intent-map.json` has 50 patterns and a `singles/quick` fallback, but guidance explicitly prevents treating that fallback as universal best choice.

## Decisions and Metrics

- P0 core experience; default entry for novices, not a gate for catalog users.
- Success: >=90% top-choice agreement on curated scenarios, 100% ambiguous fixtures compare, median answer <=60 seconds.
- The questionnaire SHOULD progressively ask only dimensions that change ranking.

## Dependencies and Risks

Depends on F-001, F-002, and F-005. Feeds F-004. Risk: recreating an opaque router. Mitigate with visible exclusions and evidence-linked scoring; confidence MUST be calibrated against fixture outcomes.

