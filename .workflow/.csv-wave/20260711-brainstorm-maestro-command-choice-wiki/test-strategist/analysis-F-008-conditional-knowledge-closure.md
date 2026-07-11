# F-008 Test Strategy: Conditional Knowledge Closure

## 1 Quality Objective

F-008 MUST evaluate knowledge closure as a versioned pure policy over terminal/task signals and CLI availability. It MUST NOT rewrite graph topology or append a universal tail. The terminal remains complete whether the result is `spec-add`, `manage-learn`, `manage-harvest` or no recommendation, and every recommendation MUST explain the triggering signals and available variant.

## 2 Decision Table

| Case | Required inputs | Expected policy result | Critical negative assertion |
|---|---|---|---|
| Stable project rule | task complete; one stable architecture/convention/quality rule; user confirms category/scope; compatible `spec-add` variant | `spec-add` | MUST NOT route to one-insight or bulk-harvest merely because a file exists. |
| One reusable insight | active/completed work; exactly one reusable but still evolving insight; Codex `manage-learn` available | `manage-learn` | MUST NOT call `maestro-learn`; MUST NOT fabricate Claude `/manage-learn`. |
| Multi-artifact recovery | task complete; multiple artifacts/fragments; dedup/routing needed; compatible `manage-harvest` variant | `manage-harvest` | MUST NOT collapse multiple fragments into one spec entry without review. |
| No closure | task incomplete, no reusable knowledge, insufficient evidence or user skips | no recommendation | MUST NOT show a required tail or imply completion is incomplete. |

Additional fixtures MUST cover conflicting stability signals, unknown artifact count, community-unverified evidence, stale command definitions, unknown CLI, multiple eligible alternatives and explicit user opt-out.

## 3 Policy Contract Tests

The policy input SHOULD contain task/terminal status, artifact count/types, knowledge stability, reuse scope, desired store, evidence/trust status, CLI and snapshot/policy versions. Output MUST contain result kind, eligible command/variant or null, reason codes, excluded options, confidence and evidence.

- Identical input + snapshot + policy MUST produce identical output.
- `terminal.status=success` alone MUST NOT trigger closure.
- `task_complete=false` MUST suppress bulk closure unless a separately defined active-learning case applies.
- A stable single rule SHOULD prefer `spec-add`; lowering stability MUST not keep that recommendation without an explanatory compare state.
- Increasing artifact cardinality from one to many with routing/dedup need SHOULD move toward `manage-harvest`, never away due to keyword order.
- Removing the required CLI variant MUST make the command unavailable or no-match; it MUST NOT copy another platform's invocation.
- Setting source evidence to critical conflict/missing MUST suppress authoritative closure; stale explanatory copy MAY degrade with a warning.
- Selecting “skip” MUST preserve task completion and MUST NOT alter the underlying scenario terminal.

Mutation testing MUST target every branch and default. Any mutant that makes harvest universal, equates terminal success with knowledge completion, or ignores CLI availability MUST be killed.

## 4 Topology Independence and Integration

Use `chains/full-lifecycle.json` and a valid terminal fixture to assert that adding/removing closure policy does not change node IDs, edges, reachability, terminal status or graph digest. Only the policy reference/result MAY differ. Graph and linear views MUST show closure after completion as a secondary, dismissible band.

Catalog integration MUST resolve the exact variant before presentation. At the pinned revision:

- Codex has `manage-learn`, `manage-harvest` and `spec-add` skills.
- Claude commands include `manage-harvest` and `spec-add`, but not `manage-learn`.

Therefore a one-insight Claude fixture MUST show unavailable/no direct variant or a separately evidenced alternative; it MUST NOT label another command as a `manage-learn` variant.

## 5 UI, Accessibility and User Comprehension

- Completion state MUST be announced before optional closure.
- Recommendation copy MUST state the signal: stable rule, one insight, multiple artifacts, or no reusable knowledge.
- Alternatives and “no action” MUST be keyboard reachable; dismissing closure restores focus and keeps completion visible.
- Color MUST NOT encode optional versus required behavior alone.
- Screen-reader output MUST distinguish task completion from optional knowledge capture.
- User tests SHOULD ask participants whether skipping changes task completion, why the recommended command fits, and why the two other commands do not. Any belief that harvest is mandatory is a critical failure.

## 6 Coverage and Release Gates

| Gate | Target |
|---|---|
| Four canonical outcomes | 100% exact |
| Universal-tail negative fixtures | 100% rejection |
| CLI availability filtering | 100% |
| Graph topology unchanged by policy | 100% semantic equality |
| Reason/evidence trace present | 100% |
| Keyboard/screen-reader critical journey | 100% pass |

Repository evidence: `.codex/skills/spec-add/SKILL.md`, `.codex/skills/manage-learn/SKILL.md`, `.codex/skills/manage-harvest/SKILL.md`, `.claude/commands/spec-add.md`, `.claude/commands/manage-harvest.md`, `workflows/harvest.md`, `guide/harvest-guide.md` and `chains/full-lifecycle.json`.
