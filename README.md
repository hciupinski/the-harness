# The Harness

A personal, vendor-neutral engineering playbook for AI-assisted development.
It supports informed human decisions, bounded delegation, concise communication,
and delivery backed by evidence. It is a Markdown knowledge collection, not an
application, agent runtime, installer, or permission enforcement system.

## Quick start

1. Clone or copy this repository into an authorized environment.
2. Read [AGENTS.md](AGENTS.md). Manually merge its essential rules into your tool's
   global instructions, preserving organizational policies and existing configuration.
3. Keep architecture, commands, repository paths, and business rules in the project.
   Use [project context](templates/project-context.md) if a compact record helps.
4. Provide only the supporting documents selected by the root routing table.
   If links cannot be read, paste their contents; do not paste the whole library.
5. State the task and acceptance criteria. For a small correction, work directly;
   for material choices, review a concise decision brief before implementation.
6. Inspect delivery evidence, make the acceptance decision, and optionally request
   a read-only Harness Retrospective. Maintain improvements through reviewed Git changes.

Nothing here installs itself or modifies global AI configuration.

## Use in a normal task

Start with a [task intent](templates/task-intent.md). Follow the
[standard workflow](workflows/standard-development.md), or its lightweight/high-risk
variant. A [decision brief](templates/decision-brief.md) exposes the important choices;
an implementation plan is supporting detail after those choices are settled.
Approve decisions you understand, not a document merely because it looks complete.

Read a decision brief for confirmed requirements, material assumptions, alternatives,
consequences, acceptance criteria, and unanswered questions. Ask for the missing
decision rather than reviewing every implementation step. For consequential work,
request a short walkthrough or retain implementation of critical parts yourself.

A [delivery report](templates/delivery-report.md) separates implemented behavior
from verified results. Read the criterion/evidence/status table and gaps before
deciding acceptance. `NOT RUN` is not a passing result. See the
[missing-evidence example](examples/missing-verification.md).

## Find the right context

| Area | Responsibility |
|---|---|
| [Core](core/engineering-principles.md) | Ownership, precedence, attention, context, autonomy |
| [Standards](standards/definition-of-done.md) | Decisions, implementation, review, security, verification |
| [Workflows](workflows/standard-development.md) | Proportionate task execution and escalation |
| [Roles](roles/README.md) | Conceptual responsibilities, not running agents |
| [Skills](guides/daily-workflow.md) | Six focused procedures, supplied manually when useful |
| [Templates](templates/task-intent.md) | Small task artifacts; omit irrelevant sections |
| [Profiles](profiles/dotnet.md) | Optional technology-specific considerations |
| [Improvement](improvement/improvement-process.md) | Reviewed changes and manual behavioral comparison |
| [Examples](examples/standard-feature.md) | Synthetic demonstrations, never real project histories |

Optional profiles: [.NET](profiles/dotnet.md), [TypeScript](profiles/typescript.md),
[distributed systems](profiles/distributed-systems.md),
[infrastructure](profiles/infrastructure.md), [cybersecurity](profiles/cybersecurity.md).
For focused maintenance, use [bug fixing](workflows/bug-fixing.md) or
[refactoring](workflows/refactoring.md). See the
[multiple-repository guide](guides/working-with-multiple-repositories.md) for workspace use.

Synthetic examples: [small bug](examples/small-bug-fix.md),
[standard feature](examples/standard-feature.md),
[cross-repository change](examples/cross-repository-change.md),
[security-sensitive change](examples/security-sensitive-change.md),
[missing verification](examples/missing-verification.md),
and [retrospective](examples/harness-retrospective.md).

## Invoke a skill manually

Provide the relevant `SKILL.md` and the minimum authorized task context, then say:

> Follow this procedure for the current task. State missing evidence explicitly.

For improvement, provide [Harness Retrospective](skills/harness-retrospective/SKILL.md):

> Run Harness Retrospective on the available interaction and my feedback.
> Keep it read-only; propose at most three focused changes if justified.

Native skill discovery is optional; the same Markdown works without it. A model
without subagents can perform roles sequentially, with self-review labeled accurately.
See [model adaptation](guides/adapting-to-different-models.md) and
[manual/global integration](guides/using-global-instructions.md) for Codex, Claude
Code, and other assistants. Tool-specific notes are sourced separately.

## Maintain the playbook

Use the [improvement process](improvement/improvement-process.md). Prefer clarifying,
consolidating, or deleting a rule over adding another. Compare relevant
[manual scenarios](improvement/regression-scenarios.md) before and after a change;
do not infer reliability from one favorable run. Record meaningful behavior changes
in [CHANGELOG.md](CHANGELOG.md). Do not collect transcripts or synchronize projects.

[SECURITY.md](SECURITY.md) defines repository information boundaries.
[References](guides/references.md) give the small set of primary sources used.
[Creation brief](docs/creation-brief.md) records initial choices and acceptance criteria.
[Validation record](docs/validation.md) separates checks, review, and remaining gaps.
