# F-003 Initial Command Diagnosis - Data Architecture

[Back to data architecture](analysis.md) | Related: [F-002](analysis-F-002-command-catalog-cli-variants.md), [F-005](analysis-F-005-provenance-conflict-freshness.md)

## Data Outcome

Represent every diagnosis as an auditable decision record over five explicit input dimensions: goal, project state, rigor, time budget, and CLI environment. The data contract MUST preserve original user text, matched signals, candidate generation, exclusions, score contributions, evidence, and uncertainty. It MUST NOT collapse the upstream intent regex map into a user-facing oracle.

## Evidence Inputs

- `chains/_intent-map.json` contains 50 ordered `patterns[]` with `type`, `regex`, `flags`, and `route`; its explicit fallback is `singles/quick` (`:283-306`). These rules MAY generate initial scenario/command candidates.
- `chains/_router.json` uses lifecycle fields including `ctx.project.initialized`, `milestones_total`, `accumulated_context`, `latest_artifact_type`, `has_pending_plans`, `review_verdict`, `uat_status`, and `all_phases_executed` (`:14-145`). These SHOULD become normalized state facts with user-facing labels.
- Codex and Claude `maestro-next` definitions include their own ranking and availability behavior, but differ in candidate discovery and invocation. Diagnosis MUST apply the selected CLI variant contract rather than a cross-platform union.
- The guide `guide/maestro-workflow-diagnosis.md:17-20` documents contradictory routing layers. Guide findings MAY inform test cases and conflict warnings, but MUST NOT override current platform definitions.

## Diagnosis Record

```yaml
diagnosis_record:
  diagnosis_schema_version: "1.0.0"
  snapshot_id: sha256:<digest>
  profile:
    goal:
      raw_text: <user-text>
      normalized_intents: [<intent-id>]
    project_state:
      label: uninitialized | no-roadmap | analyzed | planned | executed | quality-blocked | milestone-complete | unknown
      observed_facts: [{ key: latest_artifact_type, value: plan, evidence: <runtime-or-user-ref> }]
    rigor: quick | standard | formal | multi-role
    time_budget: minutes | session | multi-stage
    cli_environment: codex | claude | unknown
  candidates:
    - command_id: cmd_<id>
      variant_ids: [variant_<id>]
      score: 0.0
      contributions:
        - { feature: intent-pattern, delta: 0.35, evidence: ev_<id> }
        - { feature: lifecycle-fit, delta: 0.30, evidence: ev_<id> }
        - { feature: rigor-fit, delta: 0.15, rule_id: rule_<id> }
        - { feature: time-fit, delta: 0.10, rule_id: rule_<id> }
        - { feature: cli-availability, delta: 0.10, variant_id: variant_<id> }
      prerequisites: [<requirement-status>]
      expected_effects: [<effect-ref>]
      exclusions: []
      evidence_status: verified
  result:
    mode: selected | compare | fallback
    primary: cmd_<id-or-null>
    alternatives: [cmd_<id>, cmd_<id>]
    confidence: { value: 0.0, band: high | medium | low }
    missing_information: [<dimension-or-fact>]
    scenario_entry_refs: [scenario_<id>]
```

The recommendation output MUST have exactly one primary when `mode: selected`, at most two alternatives, and a reason trace. `mode: compare` is mandatory when top candidates are within the configured margin, required state facts are unknown, the relevant field is conflicted/stale, or CLI environment is unknown and platforms differ materially.

## Candidate and Exclusion Semantics

Candidate generation and ranking are separate stages:

1. Intent patterns propose candidates and preserve pattern ID/order/evidence.
2. Lifecycle state adds or removes candidates using normalized prerequisites.
3. Rigor and time adjust atomic command versus bounded-chain preference; time MUST NOT bypass safety prerequisites.
4. CLI environment filters to variants with `invocation_status: verified`. Unknown CLI retains platform comparison.
5. Conflict/freshness state caps confidence and MAY force compare mode.

Every exclusion MUST have a machine-readable reason such as `prerequisite-unsatisfied`, `variant-unavailable`, `platform-unknown`, `evidence-conflicted`, `time-incompatible`, or `superseded-command`. Excluded high-scoring candidates SHOULD be visible in the explanation so the user can understand why a literal intent match did not win.

The upstream `fallback.graph = singles/quick` MUST be recorded as `fallback-evidence`, not a universal best command. Product fallback SHOULD first offer catalog search or a low-risk entry, mark confidence low, and show the missing information that prevented selection.

## Diagnosis Rules as Authored Data

Rules live outside command facts and reference stable IDs:

```yaml
diagnosis_rule:
  rule_id: diag-rule_<id>
  version: "1.0.0"
  applies_when: <typed predicate over DiagnosisProfile>
  candidate_refs: [cmd_<id>, scenario_<id>]
  score_delta: <number>
  exclusion: <reason-or-null>
  explanation_key: diagnosis.reason.<id>
  evidence_refs: [ev_<id>]
  reviewer: <identity>
  status: draft | active | retired
```

Rules MUST reference source evidence for Maestro-specific claims. Product judgments such as preferred graph size or time-fit MAY cite the guidance decision rather than an upstream command file. A rule change changes the authored-data hash and therefore the snapshot semantic digest.

## Availability and Freshness Gates

- A candidate with no matching variant for the selected CLI MUST be excluded.
- A reference-only variant MUST NOT be recommended as directly invocable.
- A blocking conflict in invocation, prerequisite, effect, or identity MUST force exclusion or compare mode.
- Stale explanatory copy MAY be shown with source fallback, but stale prerequisite or availability data MUST block confident selection.
- Tombstoned commands MUST NOT be new recommendations; redirects MAY be followed only when unambiguous and recorded in the decision trace.

## Acceptance Contract

- Golden cases MUST assert primary, up to two alternatives, excluded candidates, contribution trace, CLI variant, and evidence refs.
- Fixtures MUST cover literal intent versus lifecycle conflict, unknown CLI, unavailable top variant, close scores, missing state, stale evidence, and the `singles/quick` fallback.
- Replaying a diagnosis against the same snapshot and profile MUST produce the same candidate ordering and explanation IDs.
- Replaying against a newer snapshot SHOULD produce an inspectable diff of changed source observations, rules, variants, and outcome.
- The record MUST avoid storing secrets or repository content beyond explicitly supplied normalized state facts.

## Open Decisions

- Define confidence calibration and compare-mode margin from a labeled corpus.
- Define the minimal runtime state adapter and whether users can override detected facts.
- Decide whether diagnosis records are ephemeral client state or optionally exportable audit artifacts.
- Define how orchestration entry commands and atomic commands share score space without conflating `maestro` and `maestro-next` semantics.

