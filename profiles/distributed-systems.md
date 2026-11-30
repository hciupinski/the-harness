# Optional profile — Distributed systems

Load when behavior crosses process, network, or independently deployed boundaries.
Use [architecture](../standards/architecture.md) for decisions and contract approval.

- Define idempotency scope, key lifetime, deduplication storage, and observable
  result under repeated requests/messages. A retry is not necessarily safe.
- Bound retries, use backoff/jitter where appropriate, and set timeouts/end-to-end
  budgets. Consider overload amplification, cancellation, and partial completion.
- State actual message delivery/order guarantees. Do not assert exactly-once
  business effects without a demonstrated mechanism across the full boundary.
- Identify consistency requirements, state ownership, conflict handling, transaction
  limits, and user-visible behavior during lag or partial failure.
- Verify concurrent/duplicate/out-of-order work, lost responses, interrupted jobs,
  poison messages, and replay/recovery as relevant to the contract.
- Correlate meaningful failures using approved observability while protecting data.
  Define how stuck work is detected and how recovery avoids duplicate effects.
- Check producer/consumer and mixed-version compatibility. Separate code completion
  from coordinated rollout; consumers may deploy later or remain unavailable.

Load [cross-repository work](../workflows/cross-repository-change.md) only when
repository coordination is actually involved.
