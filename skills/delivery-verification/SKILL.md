---
name: delivery-verification
description: Use when preparing a delivery claim or checking whether material acceptance criteria have current evidence.
---

# Delivery verification

## Purpose and when to use

Separate implemented behavior from demonstrated results before delivery.
Use at handoff or when a report's evidence is unclear.

## Required context

Acceptance criteria, approved decisions, actual implementation state/revision,
available checks/results, environment constraints, and review findings.

## Procedure

1. Identify material criteria and relevant revision or working state.
2. Match each criterion to checks capable of establishing it. Consider negative,
   boundary, error, regression, integration, compatibility, concurrency, and security
   behavior where relevant; a build alone cannot establish functional correctness.
3. Inspect existing evidence and run missing proportionate checks when authorized
   and practical. After consequential edits, rerun affected checks.
4. For each criterion, record a check/command or observation, environment/state,
   actual result, and safe evidence reference. Use these states exactly:
   **PASS**, **FAIL**, **NOT RUN**, **BLOCKED**, **NOT APPLICABLE**, **INCONCLUSIVE**.
5. Identify skipped tests, attribution uncertainty, stale evidence, and unavailable
   integration/review. Do not weaken checks or convert absence of evidence into a pass.
6. Report implemented behavior, evidence table, deviations, residual risk, required
   human review, and readiness. Mark material gaps as not verified.

## Expected output

A compact criterion/evidence/status table plus material limitations and next action.
Use the [delivery template](../../templates/delivery-report.md) if accessible.
Label manual inspection separately from executed tests and behavioral evaluation.

## Boundaries

Never invent execution, results, approvals, or environment access. A command printed
in a plan is not evidence. Human acceptance and operational authorization remain separate.

## Completion criteria

Every material criterion has current relevant evidence or an explicit gap, and
the delivery status does not conceal failed, blocked, or unexecuted verification.
