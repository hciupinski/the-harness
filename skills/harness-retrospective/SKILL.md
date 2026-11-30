---
name: harness-retrospective
description: Use when the developer explicitly requests a retrospective after an AI-assisted task, problematic interaction, or periodic harness review.
---

# Harness Retrospective

## Purpose and when to use

Improve this playbook from available engineering experience. **Invoke manually.**
Default to read-only analysis; no telemetry, runtime, external service, persistent
memory, or unavailable historical conversation is required.

## Required context

Available interaction/artifacts, developer feedback, and relevant current harness
instructions. Identify missing evidence; do not invent an incident or infer unseen history.
Use only authorized context. If harness text is unavailable, request the relevant
excerpt before attributing a problem to its wording.

## Procedure

1. Establish the observed outcome and evidence limits. Examine only relevant areas:
   human decision authority, specification size, exposed decisions, unapproved
   assumptions, context efficiency, unnecessary documents/tokens/interactions,
   delegation, verification, report accuracy, understanding, and security/privacy.
2. Identify meaningful failures and their likely causes. Consider requirement
   ambiguity; missing/incorrect/excessive context; instruction conflict/ambiguity;
   missing verification/deterministic enforcement; incorrect autonomy; model/tool
   limitations; unnecessary orchestration; human approval or communication failure.
3. Distinguish a missing/incorrect harness instruction from noncompliance with an
   existing rule, a project issue, a runtime limitation, and an isolated event.
   State confidence and plausible competing explanations when evidence is weak.
4. Consider improvements in order: remove ambiguity; remove redundancy; refine
   existing wording; improve context selection; clarify decision boundaries;
   strengthen verification; simplify workflow; adjust role responsibilities;
   add an instruction only when justified. Prefer deletion/consolidation/refinement.
5. Decide the proper home: global, technology-specific, project-specific, tool-specific,
   or no change. Do not promote one model's isolated failure to a universal rule.
6. If justified, propose at most three prioritized, exact, reviewable text changes.
   For each include observed problem, evidence, likely cause, confidence, affected
   document, current wording if applicable, replacement/addition, expected benefit,
   downside, token/review-effort impact, and a manual regression scenario.
7. Present proposals for human approval. Without explicit authorization, stop at
   proposals. If approved to apply, edit only approved documents, summarize the diff,
   and evaluate the relevant scenario without fabricating a result.

## Expected output

If no meaningful harness change is justified, say so and give the evidence limit
or reason briefly. Otherwise use up to three compact proposals with the fields
above; the [proposal template](../../templates/improvement-proposal.md) is optional.
Do not write a long incident report. A missing evidence record is not proof of failure.

## Boundaries

- MUST NOT automatically modify global instructions, skills, or harness documents.
- MUST NOT copy task transcripts, source, internal logs, confidential material, or
  identifiable professional histories into this repository.
- Abstract professional lessons into generic problems only when organizational
  policy permits transfer. Sanitization does not grant authorization or IP rights.
- MUST NOT expand permissions, install tools, collect telemetry, contact external
  services, or claim a proposed change has been evaluated when it has not.

## Completion criteria

The outcome is either a justified no-change conclusion or concise evidence-backed
proposals with uncertainty, costs, and regression checks. Any application is limited
to explicit approval; record meaningful accepted changes in Git and the changelog.
