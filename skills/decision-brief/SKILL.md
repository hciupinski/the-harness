---
name: decision-brief
description: Use when a task contains material engineering choices that need informed human approval.
---

# Engineering decision brief

## Purpose and when to use

Expose engineering decisions without making the human review implementation detail.
Use for meaningful behavior, architecture, contract, security, data, or operational
choices; skip a full brief for trivial work with no material choice.

## Required context

Intent, relevant discovery and project constraints, confirmed requirements,
known decisions/approval evidence, and acceptance expectations.

## Procedure

1. Separate confirmed requirements from material assumptions and proposals.
2. State the problem, outcome, and findings that change the decision.
3. Assign stable task-local D/AC/R/Q identifiers. For each material decision, state
   what/why, recommendation, meaningful alternatives, and consequences.
4. Show affected boundaries, compatibility, security/operations, criteria,
   exclusions, and unresolved questions only where relevant.
5. Mark which choices require approval and which follow established conventions.
   Request the unresolved material decisions, not blanket approval of hidden details.
6. After approval, preserve the decision record and hand routine execution detail
   to an implementation plan only if useful. New material findings return here.

## Expected output

A decision-oriented brief, normally 30–60 lines, using the
[template](../../templates/decision-brief.md) when accessible. Split decisions
rather than hiding risks to fit a length target.

## Boundaries

Do not manufacture alternatives, expand requirements, treat silence as approval,
or imply that design approval authorizes consequential operations. When supporting
files are unavailable, the procedure above remains usable on its own.

## Completion criteria

The human can understand the consequences and make each required choice; approvals
and unanswered questions are recorded distinctly before dependent implementation.
