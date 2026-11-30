# Manual improvement process

Observe a meaningful problem → manually invoke Harness Retrospective → identify
the likely cause → propose a focused change → obtain approval → edit approved
documents → manually evaluate relevant scenarios → record the improvement in Git.

Use [the retrospective](../skills/harness-retrospective/SKILL.md) with available
authorized evidence and [a proposal](../templates/improvement-proposal.md) when useful.
The retrospective is read-only by default. A task failure does not automatically
justify a harness rule; an existing rule may already cover it, or the cause may be
project-specific, environmental, or isolated. Use [failure categories](failure-categories.md).

| Destination | Choose when |
|---|---|
| Global | Reusable cross-project behavior; benefit outweighs attention/context cost |
| Technology profile | The cause depends on a language, runtime, data, or deployment model |
| Project | Business behavior, architecture, commands, ownership, or local constraints |
| Tool-specific guide | A documented host capability or limitation changes use |
| No harness change | Evidence is weak, existing guidance is adequate, or the rule overfits an incident |

Prefer the improvement hierarchy in the skill: clarification, deletion/consolidation,
better context/decision/verification boundaries, simpler workflow, adjusted roles,
and only then new instructions. Seek deterministic enforcement in the authorized
project when practical; this does not authorize adding tooling to this repository.

Evaluate relevant scenarios with [the manual guide](manual-evaluation-guide.md).
Review the diff, record actual results and limits, and update the concise changelog
for meaningful behavior changes. Git history is the primary change record; no
separate issue system, telemetry database, or automatic synchronization is needed.

Periodically inspect redundancy, conflicts, outdated assumptions, unnecessary steps,
context burden, and rules with no demonstrated value. Delete or refine them.
Professional lessons must first be generic and authorized for transfer; do not
store task transcripts or assume sanitization resolves confidentiality obligations.
