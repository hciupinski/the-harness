# Implementation, documentation, and performance

Implement the agreed behavior within authorized scope. Prefer appropriate project
patterns, readable local changes, explicit responsibilities, and testable boundaries.
Correctness and maintainability outweigh cosmetic consistency with a faulty pattern.

- Preserve unrelated work. Do not add incidental refactoring or speculative abstractions.
- Handle errors at meaningful boundaries; preserve useful diagnostic context without
  leaking sensitive data. Avoid swallowed failures and misleading success states.
- Justify new dependencies and inspect maintenance, compatibility, provenance, and
  security implications. Use the project's dependency and lockfile conventions.
- Preserve public contracts or obtain the required decision approval for change.
- Make operationally significant failures observable using existing authorized
  logging/metrics/tracing practices; do not introduce telemetry without authorization.
- Consider resource bounds and realistic workloads. Measure a suspected bottleneck
  before adding complexity; compare equivalent baselines and disclose measurement limits.
- Update documentation when behavior, contracts, configuration, operations, or
  verification commands change. Explain decisions and usage, not every code edit.
- Keep project-specific information in the project. Remove obsolete instructions
  when the change makes them wrong; avoid duplicating authoritative documentation.

Use [verification](verification.md) for proof of behavior, [architecture](architecture.md)
for structural trade-offs, and [security](security.md) for security boundaries.
