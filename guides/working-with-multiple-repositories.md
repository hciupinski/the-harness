# Working with multiple repositories

Keep a small [workspace context](../templates/workspace-context.md) in the authorized
project environment. Record repository responsibilities, owners, revisions,
contracts/dependencies, permitted scope, commands, and access/verification gaps.
Do not move this project topology into the personal harness.

Load the relevant repository instructions for each affected target. Follow the
[precedence model](../core/instruction-precedence.md); one repository's conventions
do not silently override another's policies. Explicitly identify who owns shared
contracts and whether components deploy independently.

Use the [cross-repository workflow](../workflows/cross-repository-change.md) for a
coordinated change. Approve material compatibility and rollout decisions, maintain
per-repository evidence, and distinguish isolated checks from integration proof.
Access to one repository does not authorize edits or data transfer involving another.

If a dependent repository is unavailable, state what remains assumed and which
criterion is blocked. Continue authorized independent work without pretending
the whole system is verified. Handoffs use a compact state record, not full histories.
