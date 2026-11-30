# Optional profile — .NET

Load only for relevant .NET work; project versions and conventions decide specifics.
This profile supplements [implementation](../standards/implementation.md) and
[verification](../standards/verification.md), without mandating an architecture/library.

- Keep domain/application/infrastructure responsibilities aligned with actual
  project boundaries; avoid adding layers solely to match a pattern.
- Match dependency-injection lifetimes to ownership. Check scoped dependencies
  used by singletons/background work, resource disposal, and test substitutions.
- Use asynchronous I/O end to end where supported. Avoid blocking on tasks;
  propagate cancellation through request, data, and outbound-call boundaries.
  Distinguish cancellation from faults and define cleanup behavior.
- Preserve meaningful exception context and map errors at appropriate API/job
  boundaries. Do not expose implementation details or sensitive data in responses.
- For EF Core, inspect tracking intent, query shape, bounded results, transaction
  boundaries, concurrency, and database/provider behavior rather than assuming LINQ
  semantics alone prove correctness.
- Treat migrations as data/operational decisions: compatibility across versions,
  locks, data volume, backups, irreversible steps, and forward repair matter.
- Use integration tests for relevant serialization, routing, authorization,
  persistence, and provider-specific behavior. In-memory substitutes may hide defects.
- Check API wire contracts and error behavior as well as C# type compatibility.
  Confirm security checks at trusted boundaries and apply organizational defaults.
