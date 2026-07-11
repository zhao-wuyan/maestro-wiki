# F-008 Conditional Knowledge Closure - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-003](analysis-F-003-initial-command-diagnosis.md), [F-004](analysis-F-004-bounded-scenario-graph-explorer.md)

## Data Outcome

Represent knowledge closure as an optional policy evaluated at a terminal state, never as a universal appended command node. The policy MUST distinguish one active-work insight, one stable specification item, multiple completed artifacts needing extraction/routing, and no justified closure. It MUST preserve the signals and evidence that led to the recommendation.

## Source Semantics

The three commands are not synonyms:

| Command | Concrete source evidence | Data interpretation |
|---|---|---|
| `manage-learn` | `.codex/skills/manage-learn/SKILL.md:9`, `:45`, `:96-97` says one timeless insight during active work, appended to `.workflow/specs/learnings.md` with fields including source, category, tags, phase, confidence | Single durable insight; append-only capture; task can still be active. |
| `spec-add` | `.codex/skills/spec-add/SKILL.md:9`, `:43`, `:52-76` maps a stable categorized entry to one spec file and uses a closed `<spec-entry>` contract | Stable convention, architecture decision, pattern, rule, or quality constraint requiring category confirmation. |
| `manage-harvest` | `.codex/skills/manage-harvest/SKILL.md:40-68` and `workflows/harvest.md:157-266` extract multiple source artifacts, assign confidence/category, route to wiki/spec/issue, retain provenance, and deduplicate | Batch closure over completed artifacts with routing and deduplication. |

A graph terminal only means that graph execution path ended. `chains/full-lifecycle.json:89-91` has `status: success` but no evidence that knowledge should always be harvested. Closure is a separate policy result.

## Terminal Signal Contract

```yaml
terminal_context:
  scenario_id: scenario_<id>
  terminal_node_id: node_<id>
  terminal_status: success | failure | blocked | paused | delegated
  task_completed: true | false | unknown
  reusable_knowledge:
    present: true | false | unknown
    item_count: <integer-or-null>
    stability: transient | candidate | stable | unknown
    kind: insight | convention | architecture-decision | pattern | rule | artifact-set | mixed | unknown
  artifacts:
    count: <integer>
    refs: [<portable-artifact-ref>, ...]
  desired_store: learning | spec | auto-route | none | unknown
  evidence_refs: [ev_<id>, ...]
```

Signals MAY be collected from user confirmation, scenario outputs, or trusted artifact metadata. The wiki MUST NOT inspect private artifact contents by default. Unknown or insufficient signals result in no recommendation or a request for one clarifying choice, not a forced command.

## Policy Contract

```yaml
closure_policy:
  policy_id: closure.<stable-id>
  version: "1.0.0"
  precedence: <integer>
  when: <typed predicate over TerminalContext>
  recommendation:
    command_id: cmd_<id> | null
    required_variant_surfaces: [codex_skill, claude_command]
    argument_template: <template-or-null>
    reason_key: closure.reason.<id>
  optional: true
  evidence_refs: [ev_<id>, ...]
  status: active | retired
```

Normative rules:

1. If `task_completed != true`, the result MUST be no closure recommendation.
2. One reusable insight with `stability in {transient,candidate}` during active work SHOULD recommend `manage-learn`.
3. One stable convention/decision/pattern/rule SHOULD recommend `spec-add` and MUST require category/stability confirmation.
4. Multiple completed artifacts or mixed fragments requiring extraction, confidence scoring, deduplication, and routing SHOULD recommend `manage-harvest`.
5. No reusable knowledge, unknown evidence, or an unsupported CLI variant MUST produce no direct command recommendation.
6. Competing valid policies MUST return a compare result with mutually exclusive options; they MUST NOT append multiple commands automatically.
7. Every recommendation MUST remain optional and MUST NOT modify scenario topology.

## Evaluation Record

```yaml
closure_evaluation:
  snapshot_id: sha256:<digest>
  policy_set_version: "1.0.0"
  terminal_context_hash: sha256:<redacted-context>
  matched_policy_ids: [closure.<id>, ...]
  excluded:
    - { policy_id: closure.<id>, reason: insufficient-stability }
  result:
    mode: recommend | compare | none
    command_id: cmd_<id-or-null>
    alternatives: [cmd_<id>, ...]
    reason_key: <message-key-or-null>
    evidence_refs: [ev_<id>, ...]
    optional: true
```

This record supports explanation and tests without storing artifact content. The context hash SHOULD cover normalized, non-sensitive signals only. CLI availability comes from F-002; a missing or reference-only variant changes the result to `none` or platform comparison.

## Scenario and Community Integration

A terminal node MAY reference a `closure_policy_id`, but the policy is evaluated only after reaching that terminal and receiving enough signals. It is not an outgoing edge. Linear and graph views show the same optional closure result.

Community packages MAY reference only public active policy IDs or define namespaced policies that pass the same validator. They MUST NOT redefine built-in closure rules. Promotion of a community policy requires SME review and fixtures proving it does not create a universal tail.

## Acceptance Contract

- Fixtures MUST cover stable constraint -> `spec-add`, single active insight -> `manage-learn`, multiple artifacts -> `manage-harvest`, and no justified closure -> none.
- Additional fixtures MUST cover incomplete task, unknown stability, conflicting policy matches, missing CLI variant, blocked terminal, and community policy namespace.
- No normalized graph may gain a closure command edge during policy evaluation.
- Replaying identical terminal signals against the same policy set and snapshot MUST produce the same result.
- Every recommendation MUST show command availability, reason, optionality, and source evidence.

## Open Decisions

- Define the smallest terminal question set that distinguishes stability and cardinality without burdening users.
- Map exact `spec-add` categories to closure knowledge kinds.
- Decide whether `manage-learn` is recommended when the task is complete but only one insight exists; source semantics allow active work, not exclusively active work.
- Define privacy-safe artifact metadata sufficient for `manage-harvest` eligibility.

