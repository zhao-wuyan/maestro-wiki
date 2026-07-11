# F-003 Test Strategy: Initial Command Diagnosis

## 1 Quality Objective

F-003 MUST produce one primary command, no more than two alternatives, reasons, prerequisites, exclusions, CLI availability, confidence state and evidence from a five-dimension Diagnosis Profile. It MUST distinguish candidate generation from authoritative recommendation: `_intent-map.json` and `_router.json` MAY supply evidence, but ordered regex matches and `singles/quick` fallback MUST NOT become an unexplained product answer.

## 2 Benchmark Design

Each benchmark case SHOULD contain:

```yaml
case_id: DX-...
profile:
  task_goal: ...
  project_state: ...
  rigor: quick|standard|formal|multi-role
  time_budget: minutes|session|multi-stage
  cli: codex|claude|unknown
expected:
  primary: command-id|null
  alternatives: [command-id]
  hard_exclusions: [{command_id, reason_code}]
  confidence: high|qualified|compare|no-match
  required_reason_signals: [intent, lifecycle, cli, prerequisite, trust]
snapshot: sha256-...
policy_version: ...
reviewers: [sme, product]
```

Labels MUST be independently reviewed by an SME and Product/UX reviewer. Disagreements SHOULD be stored, adjudicated and used as ambiguity fixtures. The final evaluation set MUST be held out from policy tuning.

## 3 Required Scenario Families

| Family | Example expectation |
|---|---|
| Clear atomic task | Specific review/test/debug/spec command outranks orchestrators when prerequisites are met. |
| Small, bounded implementation | `maestro-quick` or the appropriate atomic path is considered; formal chain cost is explained. |
| Stable multi-stage lifecycle | `maestro`-class coordinator MAY be primary when a credible bounded chain exists. |
| Adaptive sequence | `maestro-ralph`-class route is distinguished from static `maestro`. |
| “What next?” lifecycle | State evidence drives candidates; `_router` and `maestro-next` route domains remain explicit. |
| Unknown CLI | Product enters platform comparison; it MUST NOT select an unverified invocation. |
| Missing prerequisite | Candidate is hard-excluded and listed with the prerequisite reason. |
| Source conflict/stale evidence | Candidate is downgraded or result enters compare; conflict is visible. |
| Close scores/ambiguous goal | `compare` with at most three candidates and a missing-information prompt. |
| No eligible candidate | `no-match` plus filtered catalog/fallback; `quick` is labelled low confidence, not universal best. |
| Closure intent | Stable rule, one insight and multi-artifact harvest route to F-008 policy rather than contaminating normal lifecycle scoring. |

Cases MUST include Chinese, English and mixed technical language, negation (“不要规划，只审查”), similar commands (`grill` versus `brainstorm`, `analyze` versus `plan`), and adversarial keyword stuffing.

## 4 Correctness Tests

### 4.1 Pure Policy Replay

Given profile + snapshot + policy version, the engine MUST return byte-equivalent recommendation traces. The trace MUST list candidate sources, score components, hard exclusions, tie thresholds and final confidence. Changing UI copy MUST NOT change the result.

### 4.2 Hard Invariants

- No primary or alternative without a currently available variant for the chosen CLI.
- No candidate with an unmet hard prerequisite.
- No community-unverified, rejected, incompatible or essential-conflict candidate in authoritative recommendations.
- At most one primary and two alternatives; all IDs unique.
- Every inclusion/exclusion reason resolves to policy and evidence.
- `unknown` CLI MUST lead to comparison or no-match unless one command is proven surface-independent.

These invariants MUST achieve 100% on example, generated and mutation tests.

### 4.3 Metamorphic Properties

1. Switching Codex to Claude MUST remove unsupported variants and MUST NOT fabricate invocation syntax.
2. Adding an unmet prerequisite MUST never improve rank.
3. Marking primary evidence conflicted/stale MUST not increase confidence; an essential conflict MUST force compare/no-match.
4. Reducing time budget MAY shorten a chain but MUST NOT bypass safety, trust or prerequisite gates.
5. Increasing rigor SHOULD not select a less rigorous path when all other inputs are equal, unless time/CLI constraints explain it.
6. Reordering source files or JSON keys MUST not alter ranking.
7. Rephrasing Chinese/English synonyms SHOULD preserve the expected candidate set; negation MUST change it where appropriate.
8. Removing all eligible candidates MUST produce `no-match`, never an unchecked fallback.

Mutation testing SHOULD target every hard filter, score component, tie threshold and confidence transition.

## 5 Accuracy, Calibration and Drift Targets

- Hard exclusions and unavailable-CLI prevention: 100%.
- Reviewed holdout top-1 accuracy: >=90%; top-3 recall: >=98%.
- Ambiguous/conflict/unknown-CLI fixtures entering compare/no-match: 100% recall.
- Every policy/snapshot change MUST replay the entire benchmark and publish per-case semantic diffs.
- Accuracy MUST be segmented by CLI, lifecycle state, language, novice/frequent-user task and confidence state; aggregate accuracy alone is insufficient.
- A fallback-result rate spike or alternative-selection spike SHOULD block promotion pending review even when unit tests pass.

## 6 End-to-End and User Success

Browser journeys MUST cover profile entry, result, alternative comparison, excluded-candidate explanation, evidence drawer and scenario focus while preserving inputs on back navigation. Keyboard and screen-reader users MUST receive the primary, confidence, reasons and alternatives in logical order.

In beta research, participants SHOULD choose a supported first command in <=2 minutes with >=85% unaided success. After choosing, they MUST correctly state why it fits and why one alternative was excluded. Believing a `compare`, stale or community-unverified result is fully verified is a critical comprehension failure.

Repository evidence: `chains/_intent-map.json`, `chains/_router.json`, `src/coordinator/intent-router.ts`, Codex/Claude `maestro-next`, and the SME command-differentiation findings. n8n's task/use-case facets support diagnosis inputs, but ranking MUST remain evidence- and compatibility-first rather than popularity-driven.

