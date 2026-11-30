# Risk-based autonomy

Select the highest applicable level using impact, uncertainty, reversibility,
data sensitivity, and operational exposure. A small diff can still be high risk.

| Level | Typical work | Required control |
|---|---|---|
| L1 — routine | Formatting, docs corrections, mechanical edits, small local refactoring | Minimal planning; proportionate checks; no extra agents by default |
| L2 — standard | Typical feature, local business logic, non-breaking improvement | Acceptance criteria, proportionate planning, verified delivery; approval for material decisions only |
| L3 — controlled | Public contract, migration, architecture, distributed or cross-repository change | Explicit material decision approval, compatibility analysis, staging, independent review where available |
| L4 — human-led | Auth, financial transactions, cryptography, sensitive data, critical infrastructure, destructive/production work | Human control over consequential decisions and operations; explicit operation authorization |

Authorization is scoped to the decision or operation actually approved. Do not
ask again for an already authorized action within its bounds. Design approval is
not deployment authorization. Silence and a preselected option are not approval.

Agents can discover, compare, implement, and verify at every level within granted
boundaries. Escalate when findings increase risk. Follow the
[high-risk workflow](../workflows/high-risk-change.md) for L3/L4 and continue
unaffected work while a material decision is pending.
