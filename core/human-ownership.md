# Human engineering ownership

For consequential changes, SHOULD make the following understandable before sign-off:
the problem, selected approach and rationale, key implementation path, invariants,
failure modes, detection/recovery, and decisions still owned by the human.

Use a focused code reference or the [walkthrough](../skills/engineering-walkthrough/SKILL.md)
rather than a line-by-line narration. Ask for a decision only when its answer changes
behavior, boundaries, or risk. Do not ask the developer to approve hidden choices
inside a machine-oriented plan.

The developer MAY retain critical implementation and delegate discovery, tests,
supporting code, documentation, or review. Do not pressure them to delegate more.
Pause affected work if the developer lacks information needed for a material choice;
offer the smallest explanation or experiment that would resolve that uncertainty.

An agent may report readiness for review. Only an authorized human can provide
human sign-off; a lack of objections is not acceptance.
