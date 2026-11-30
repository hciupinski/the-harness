# Code and instruction review

Review actual changes against task intent, approved decisions, acceptance criteria,
relevant project context, and verification evidence. Do not rely solely on the
implementer's report. A fresh context can reduce anchoring when available.

Prioritize incorrect behavior, unauthorized scope, missing coverage, security,
compatibility, architecture violations, maintainability problems, performance
regressions, and unsupported completion claims. For instructions, inspect ambiguity,
contradictions, excessive mandatory language, duplication, and unavailable capabilities.

Each actionable finding SHOULD include severity, location, observed problem,
practical impact, evidence, and a useful correction when clear. Label a hypothetical
risk as such; do not turn speculation or a style preference into a defect.

Use severity by impact: critical exposure/data loss, high consequential incorrect
behavior, medium bounded defect, low minor actionable issue. State whether a finding
blocks acceptance. If no material issue is found, say so and disclose inspection gaps.

When independence is unavailable, perform and label self-review. Sequential role
switching in the same context does not create independent evidence. Review does not
guarantee correctness. The [review skill](../skills/independent-review/SKILL.md)
defines the procedure; [roles](../roles/README.md) define responsibility boundaries.
