# Bug fixing

**Use:** incorrect behavior, crashes, regressions, or failed tests.
**Inputs:** symptom, expected behavior, available reproduction/evidence, relevant revision.

1. Establish expected versus actual behavior. Reproduce in an authorized environment
   where practical; record what is known if reproduction is unavailable.
2. Inspect the relevant execution path and recent changes. Form a testable cause,
   distinguishing evidence from inference. Avoid changing multiple unrelated variables.
3. Use a focused regression scenario that fails for the defect when practical.
   If a test cannot be added/run, state the limitation and alternative evidence.
4. Fix the demonstrated cause with the smallest maintainable change. Verify the
   original symptom, nearby negative/boundary behavior, and relevant regressions.
5. Report cause confidence, changed behavior, actual checks, and remaining gaps.

**Approval:** apply [root decision boundaries](../AGENTS.md); a bug report does not
authorize altered business semantics, security bypasses, or destructive recovery.
**Agent responsibility:** investigate before proposing fixes; bound repeated attempts
as described in [context management](../core/context-management.md).
**Completion:** reproduction addressed with evidence, or explicit unverified/blocked status.
**Escalation:** uncertain intended behavior needs clarification; higher impact uses
[high-risk](high-risk-change.md), and a straightforward low-risk fix uses
[lightweight](lightweight-change.md) without duplicate ceremony.
