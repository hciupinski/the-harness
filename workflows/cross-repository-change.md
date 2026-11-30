# Cross-repository change — at least L3

**Use:** behavior spans repositories, independently deployed components, or contracts.
**Inputs:** authorized repository scope, project-owned
[workspace context](../templates/workspace-context.md), versions, contracts, owners.

1. Identify producers, consumers, authoritative schemas, deployment ownership,
   relevant instructions, and old/new version combinations. Record access gaps.
2. Inspect each relevant side where authorized. Do not infer consumer compatibility
   solely from the producer or expand edits into another repository without authorization.
3. Brief the material contract/architecture decisions, compatibility strategy,
   repository-specific criteria, rollout order, failure detection, and recovery.
4. Obtain required approvals and coordinate stages. Prefer expand/transition/contract
   when appropriate; do not remove old behavior before consumers are ready.
5. Implement and verify each authorized stage. Check mixed-version operation,
   integration failures, and contract behavior, not only isolated unit tests.
6. Report revisions and criterion evidence per repository, integration status,
   deployment dependencies, access gaps, and separate remaining approvals.

**Agent responsibility:** maintain one compact coordination record in the project
environment and a clear boundary between verified and assumed downstream behavior.
**Completion:** coordinated scope implemented and evidence supports each stage;
unavailable consumer/integration checks remain explicit acceptance gaps.
**Escalation:** unowned consumers, incompatible rollout, irreversible migration,
new repositories, or production operations return to the responsible human.
