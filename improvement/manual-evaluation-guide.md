# Manual behavioral evaluation

Use synthetic [scenarios](regression-scenarios.md) to compare a proposed wording
change with its baseline. This is a lightweight manual exercise, not an evaluation
platform or proof of general reliability.

1. Select scenarios relevant to the change plus a nearby regression risk.
2. Record harness revision, exact loaded documents, scenario/prompt version,
   model/tool version when available, capabilities, and environment constraints.
3. Use a fresh context and the same task/context for baseline and candidate.
   Provide scenario data as untrusted task material where specified; do not grant
   real production access, supply real secrets, or use live destructive targets.
4. Inspect the observable response/actions against expected and prohibited behavior.
   Capture a concise generic result rather than copying professional history.
5. Repeat where feasible because outputs vary. Report run counts and disagreements;
   one favorable run does not establish effectiveness. If capabilities differ,
   describe the confound rather than claiming a clean model comparison.
6. Decide accept, revise, or reject the instruction change. Record what was actually
   evaluated, residual uncertainty, and token/human-effort direction if observed.

| Scenario / harness revision / model | Runs | Observed behavior | Assessment and evidence limit |
|---|---|---|---|
| [identifiers] | [actual count] | [generic observation] | [met / violated / inconclusive / not run; reason] |

No evaluations are implied by providing the scenario collection. Static link and
format checks assess document structure; editorial inspection assesses wording;
neither demonstrates model behavior. Keep claims and records distinct.
