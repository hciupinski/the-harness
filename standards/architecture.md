# Architecture and compatibility

Before a structural or contract change, inspect the existing implementation and
identify affected boundaries, callers, consumers, data ownership, and operational
dependencies. Describe actual behavior rather than inferring it from folder names.

SHOULD make the following explicit where relevant:

- Invariants and responsibilities across components; why an existing pattern is insufficient.
- Public/API/schema/event/configuration compatibility, including mixed-version operation.
- Data migration, ownership, retention, recovery, and failure handling.
- Rollout order, detection of failure, rollback feasibility, and forward-repair options.
- Security/trust boundaries and material performance or observability effects.

Compare only meaningful alternatives. Prefer the least complex approach meeting
current requirements. A new service, persistence model, framework, or abstraction
needs demonstrated value and the appropriate decision approval.

For contract evolution, identify who consumes old behavior and how compatibility
will be demonstrated. Additive changes can still break strict consumers. Do not
assume all repositories deploy together or that a database migration is reversible.
Use the [cross-repository workflow](../workflows/cross-repository-change.md) or
[high-risk workflow](../workflows/high-risk-change.md) as appropriate.
