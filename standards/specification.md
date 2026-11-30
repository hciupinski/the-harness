# Specification and engineering decisions

Use three distinct artifacts when their purpose is needed. They MAY be sections
of one task record; separate files are not mandatory.

## Task Intent

Describe the problem, outcome, confirmed requirements, constraints, and exclusions
in roughly 5–15 lines. Do not silently add requirements. Use the
[intent template](../templates/task-intent.md).

## Engineering Decision Brief

For material choices, write a human-facing brief, usually 30–60 lines. Include
relevant discovery, requirements, material assumptions, decisions, meaningful
alternatives/trade-offs, affected components, compatibility, security/operational
risks, acceptance criteria, exclusions, and unresolved questions. Omit irrelevant
sections; split decisions if review would otherwise become burdensome.

Use task-local stable identifiers: **D-001** decision, **AC-001** acceptance
criterion, **R-001** risk, **Q-001** question. Keep identifiers stable through edits;
do not reuse a removed identifier for a different item.

For each decision explain what is being decided, why it matters, the recommendation,
meaningful alternatives if any, and consequences. Mark human approval needs and
approval evidence explicitly. Routine implementation details follow suitable
existing conventions. Do not manufacture alternatives or seek approval for every choice.

Apply the material-change approval boundary in [AGENTS.md](../AGENTS.md).
If discovery invalidates an approved choice, explain the new finding, why the
choice is insufficient, and the decision needed before continuing affected work.

## Implementation Plan and Acceptance Contract

After relevant decisions are approved, use a machine-oriented
[plan](../templates/implementation-plan.md) only if useful:
steps, files, dependencies/order, tests, and technical details. Trace consequential
steps to D/AC identifiers. New material choices return to the brief; they do not
become approved by appearing in a plan.

The [acceptance contract](../templates/acceptance-contract.md) maps observable
criteria to checks and evidence. It MAY be the brief's acceptance table rather
than a duplicate document. A trivial task needs neither a full brief nor a detailed plan.
