---
name: independent-review
description: Use when consequential changes need inspection against approved intent, actual changes, and verification evidence.
---

# Independent review

## Purpose and when to use

Find practical defects and unsupported claims. Use when risk justifies additional
inspection; a fresh human/model context is preferred where available.

## Required context

Task intent, approved decisions, acceptance criteria, project context, actual
diff/files, and available verification evidence. The delivery report alone is insufficient.

## Procedure

1. State reviewer independence, accessible scope, and evidence limitations.
2. Read the actual changes and the surrounding behavior needed to assess them.
   Trace consequential decisions and criteria to their implementation.
3. Inspect behavior, negative/boundary coverage, security, compatibility, architecture,
   maintainability, performance, scope, and evidence claims where relevant.
4. Verify a suspected finding against sources. Do not promote speculative concerns
   or stylistic preferences to defects. If running checks, report only actual results.
5. Prioritize actionable findings by impact. Give severity, precise location,
   defect, consequence, evidence, and a useful correction when clear.
6. State residual risks and uninspected areas. If no material issue is found,
   say so concisely without implying proof of correctness.

## Expected output

A concise [review report](../../templates/review-report.md), or equivalent findings
with the fields above. Identify acceptance-blocking issues separately from suggestions.
The [review standard](../../standards/code-review.md) defines severity and finding quality.

## Boundaries

Do not modify code or approve scope/operations without separate authorization.
If fresh context is unavailable, perform labeled self-review; do not describe
sequential same-context review as independent. Do not send project material to a
different service/model without the required organizational authorization.

## Completion criteria

Actual changes have been inspected against intent and evidence within stated
limits; findings or absence of material findings and verification gaps are visible.
