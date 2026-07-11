# F-008 Conditional Knowledge Closure

## Architectural Decision

Closure is a pure, optional recommendation policy evaluated at a scenario terminal. It is separate from chain topology and MUST NOT execute commands. The policy returns `spec-add`, `manage-learn`, `manage-harvest`, multiple explicitly compared choices, or no recommendation, with reasons, prerequisites, evidence, and CLI variants.

This logic is static and versioned with the snapshot/diagnosis policy. No service is required.

## Terminal Signal Contract

`TerminalSignal` contains completion status, artifact count/types, whether work is still active, knowledge unit count, stability (`tentative`/`durable`), reuse scope (`local`/`project`/`cross-project`), routing need, dedup need, evidence sufficiency, CLI environment, and source scenario/terminal IDs.

`ClosureDecision` contains policy version, selected action or none, alternatives, reasons, rejected rules, prerequisites, variant availability, confidence state, and evidence refs. The decision links to command detail/invocation guidance but MUST NOT invoke the target.

## Rule Ordering

1. If the task is incomplete, evidence is insufficient, or no reusable knowledge exists, return no recommendation.
2. One durable insight captured during active work maps to `manage-learn`.
3. One stable project convention, architecture decision, pattern, or quality rule maps to `spec-add`; the user confirms category/stability.
4. Multiple completed artifacts requiring extraction, confidence filtering, deduplication, and routing to wiki/spec/issues map to `manage-harvest`.
5. If stable-rule and multi-artifact signals both hold, show mutually exclusive choices with consequences rather than silently chaining both.
6. CLI availability and prerequisites are hard filters. Missing variants lead to comparison/no action, never invented syntax.

The rule engine SHOULD explain why chain completion alone is not enough. A terminal such as `done` means the operational chain ended; it does not prove that reusable knowledge exists or which persistence store is appropriate.

## Separation from Source Conflicts

`full-lifecycle.json` ends at a terminal after milestone completion, while the Codex `Maestro` catalog lists `manage-harvest --auto` after several chains. The reconciler records this discrepancy. F-004 preserves the structured terminal; F-008 MAY offer harvest only when terminal signals satisfy its rule. This prevents explanatory command catalogs from rewriting graph topology.

## Errors and Observability

- `CLOSURE_INSUFFICIENT_SIGNAL`: return no recommendation and explain missing evidence.
- `CLOSURE_AMBIGUOUS`: enter comparison with rule traces.
- `CLOSURE_VARIANT_UNAVAILABLE`: remove action for the selected CLI.
- `CLOSURE_PREREQUISITE_MISSING`: show prerequisite or no action.
- `CLOSURE_POLICY_MISMATCH`: replay against the current snapshot policy.

Metrics include outcomes by signal class, no-action frequency, ambiguity rate, user-selected alternative, and evidence/prerequisite exclusions. They MUST NOT capture artifact content.

## Verification

- Stable constraint fixture returns `spec-add`.
- Single active reusable insight fixture returns `manage-learn`.
- Multiple completed artifacts needing routing/dedup fixture returns `manage-harvest`.
- Incomplete/no-reusable-knowledge fixture returns no recommendation.
- Ambiguous durable-rule plus multi-artifact fixture exposes alternatives and rule traces.
- Every outcome is replayable and never triggers command execution.
- Platform-missing fixtures filter unavailable variants without cross-platform substitution.

## Evidence

- `spec-add` appends categorized stable spec entries: `maestro-flow/.codex/skills/spec-add/SKILL.md:8-20,26-45,71-89`.
- `manage-learn` captures one timeless insight into an append-only store during active work: `maestro-flow/.codex/skills/manage-learn/SKILL.md:8-17,44-56,81-99`.
- `manage-harvest` extracts from artifacts, filters confidence, deduplicates, and routes to wiki/spec/issues: `maestro-flow/.codex/skills/manage-harvest/SKILL.md:8-13,53-70`.
- The structured lifecycle graph terminates without a harvest node: `maestro-flow/chains/full-lifecycle.json:83-92`.
- The Codex Maestro catalog includes harvest tails: `maestro-flow/.codex/skills/Maestro/SKILL.md:475-487`.
- Guidance requires conditional closure and no universal tail: `guidance-specification.md:256-265`.
