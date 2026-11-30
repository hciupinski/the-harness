# Refactoring

**Use:** improve structure while preserving agreed observable behavior.
**Inputs:** reason for change, behavior/contract boundaries, current checks and baseline.

1. Define the structure problem and invariants that must remain unchanged.
2. Inspect callers and tests; establish proportionate before-change evidence.
3. Make bounded structural edits using suitable project patterns. Keep behavioral
   fixes separate unless explicitly included and traceable to approved criteria.
4. Verify invariants and relevant consumers; for performance-motivated work,
   compare equivalent workloads rather than asserting an optimization.
5. Report the maintenance benefit, preserved behavior evidence, and coverage gaps.

**Approval:** routine local refactoring may be L1; architecture, public contracts,
data ownership, and operational changes require the appropriate material decision.
**Agent responsibility:** avoid stylistic rewrites and abstractions justified only
by hypothetical future needs.
**Completion:** stated structural goal met and preservation supported by evidence.
**Escalation:** a discovered behavior change becomes a separate decision or task,
and unknown consumer impact requires compatibility discovery before proceeding.
