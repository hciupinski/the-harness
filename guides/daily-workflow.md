# Daily workflow

Start with root instructions and the project's relevant context. State the problem,
desired result, constraints, and exclusions. Select risk by impact rather than diff size.

| Need | Use |
|---|---|
| Small understood correction | [Lightweight workflow](../workflows/lightweight-change.md) |
| Ordinary feature | [Standard workflow](../workflows/standard-development.md) |
| Consequential contract/data/security work | [High-risk workflow](../workflows/high-risk-change.md) |
| Understand existing behavior | [Discovery skill](../skills/discovery/SKILL.md) |
| Approve important choices | [Decision brief skill](../skills/decision-brief/SKILL.md) |
| Inspect actual changes | [Independent review skill](../skills/independent-review/SKILL.md) |
| Check delivery claims | [Delivery verification skill](../skills/delivery-verification/SKILL.md) |
| Build a mental model or retain critical work | [Engineering walkthrough](../skills/engineering-walkthrough/SKILL.md) |
| Improve agent workflow from evidence | Manually invoke [Harness Retrospective](../skills/harness-retrospective/SKILL.md) |

Before approving a material choice, understand its consequences, remaining
assumptions, and acceptance criteria. Request the missing explanation rather than
reading machine execution detail. Keep critical implementation human-led if useful.

At delivery, inspect criterion evidence and gaps, then decide acceptance separately
from deployment. A small task can complete entirely in the conversation. Do not
create all templates, activate all roles, or run a retrospective on every task.

If a real process problem appears, invoke the retrospective explicitly with only
authorized available evidence. Review proposed wording and regression scenarios
before approving edits. Use Git history for maintenance, not a copied task archive.
