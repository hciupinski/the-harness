# High-risk change — L3/L4

**Use:** contracts, migrations, architecture/distributed behavior (L3), or security,
financial, destructive, critical infrastructure, and production work (L4).
**Inputs:** task intent, authorized targets, relevant policies/topology/contracts,
existing behavior, and people responsible for consequential decisions.

1. Discover impact and trust/data boundaries. Identify affected consumers, invariants,
   failure modes, blast radius, and recovery limits before proposing a change.
2. Present material choices, compatibility/operational/security consequences, rollout
   stages, acceptance checks, and unresolved questions in a concise decision brief.
3. Record explicit approval of material decisions. Keep consequential L4 choices
   human-led; separately obtain authorization for each consequential operation or
   clearly bounded set of operations before executing it.
4. Implement reversible stages where feasible. Validate old/new coexistence and
   recovery; when rollback is infeasible, agree forward repair before execution.
5. Verify relevant negative, boundary, integration, concurrency, compatibility,
   and security scenarios. Seek independent review of actual changes where available.
6. Deliver evidence, deviations, residual exposure, and pending operations/sign-off.
   Do not imply implementation completion authorizes deployment.

**Agent responsibility:** surface decision consequences and maintain bounded execution.
**Completion:** approved stage verified with review gaps visible; operational execution
and human acceptance are reported separately.
**Escalation:** unexpected data changes, failed safety checks, new trust boundaries,
or invalidated decisions stop affected work until the responsible human resolves them.
