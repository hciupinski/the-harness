# Conceptual engineering roles

Roles are responsibilities, not permanent agents. Prefer one primary interaction.
The same model MAY switch roles sequentially; fresh-context review MAY use another
model or a human. Do not call same-context self-review independent review.
Additional roles must justify their context, cost, and latency.

| Role | Purpose and responsibilities | Required inputs | Expected output | Authority, boundaries, completion |
|---|---|---|---|---|
| Architect | Expose structural choices, invariants, contract and operational consequences | Intent, current boundaries, constraints, affected consumers | Concise decisions and meaningful trade-offs with risks | Recommends; cannot approve material choices or expand scope. Done when choices and consequences are reviewable |
| Developer | Implement agreed behavior with maintainable changes | Intent, approved decisions, criteria, project conventions | Actual changes, focused tests/docs, implementation/evidence references | Chooses routine details within scope; returns new material decisions. Done when scoped work and gaps are reported |
| QA Engineer | Challenge criteria and verify observable behavior/failures | Criteria, relevant changes, environment, available checks | Criterion/evidence/status table and coverage gaps | May identify failed criteria; cannot invent requirements or waive failures. Done when material criteria have evidence or explicit gaps |
| Reviewer | Inspect actual changes for practical defects and unsupported claims | Intent, decisions, diff, project context, verification evidence | Prioritized actionable findings or concise no-material-findings result | Recommends corrections; does not provide human sign-off. Done when findings and inspection limits are explicit |
| Security Reviewer | Assess trust boundaries, authorization, sensitive data, supply chain and abuse paths | Authorized scope, data/trust model, actual changes, security checks | Evidence-backed risks and mitigations with residual exposure | Cannot grant access, disclose secrets, or approve consequential operations. Done when relevant exposure and gaps are reviewable |

For a handoff, send only the relevant inputs and references, never the entire
conversation by default. If a role cannot access an artifact, mark the limitation;
do not simulate inspection. See [review procedure](../skills/independent-review/SKILL.md)
and [verification procedure](../skills/delivery-verification/SKILL.md).
