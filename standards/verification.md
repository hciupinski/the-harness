# Testing and evidence-based verification

Implementation and verification are separate claims. Every material acceptance
criterion MUST have supporting evidence or an explicit verification gap.

| State | Meaning |
|---|---|
| PASS | A relevant check actually ran and met its stated expectation |
| FAIL | A relevant check ran and did not meet its expectation |
| NOT RUN | The check was not executed |
| BLOCKED | A known missing prerequisite prevented execution; name it |
| NOT APPLICABLE | The check does not apply; justify this judgment |
| INCONCLUSIVE | Execution or evidence cannot establish the expected result |

Choose proportionate checks for expected behavior, negative cases, boundaries,
error handling, and regressions. Consider integration, compatibility, concurrency,
and security-sensitive behavior when relevant. Prefer reproducible existing checks;
add focused tests for meaningful behavior rather than tests mirroring implementation.

For each material criterion, capture the check or command, environment, revision or
working state, actual result, and a concise evidence reference. Manual observation
is valid evidence when labeled with what was inspected and its limits. Evidence
references MUST NOT expose secrets or confidential output.

Do not claim execution from a proposed command, an exit-code assumption, an agent's
confidence, or another agent's uninspected report. A build proves buildability,
not functional correctness; a passing subset does not prove all criteria. If a
runner exits successfully but skips relevant checks, report the skips and coverage gap.

Never weaken/remove/bypass tests merely to obtain a pass. Use baseline evidence
to attribute pre-existing failures; otherwise mark attribution uncertain. Rerun
affected checks after consequential edits and do not present stale evidence as current.

Use [delivery verification](../skills/delivery-verification/SKILL.md) before reporting.
For this documentation repository, structural checks and editorial inspection are
distinct from behavioral evaluation of models using the instructions.
