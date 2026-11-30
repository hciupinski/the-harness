# Optional profile — Infrastructure

Load for infrastructure/configuration/container/deployment changes. Infrastructure
modifications and production operations require the authorization in the root rules.

- Use the project's infrastructure-as-code source of truth. Inspect plan/diff,
  state ownership, drift, target environment, and blast radius before application.
- For containers, check image provenance, reproducibility, runtime permissions,
  resource limits, health behavior, and secret/config injection.
- For Kubernetes, inspect namespace/service-account permissions, scheduling/resource
  assumptions, probes, rollout availability, disruption, and persistent state.
- Distinguish configuration from secrets and validate required settings early.
  Keep environment-specific values in the authorized project environment.
- Stage deployments with suitable health checks and explicit stop conditions.
  Define rollback or forward repair; code rollback may not undo data/state changes.
- Verify syntax/plan, relevant policy checks, and behavior in an authorized environment.
  A successful plan is not a successful apply; an apply is not application health.
- Record actual target and outcome without exposing state files, credentials,
  sensitive configuration, or operational logs in the personal harness.

Use [high-risk work](../workflows/high-risk-change.md) for consequential decisions.
