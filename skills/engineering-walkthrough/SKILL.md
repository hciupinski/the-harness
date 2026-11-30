---
name: engineering-walkthrough
description: Use when the developer wants a focused mental model of consequential implementation or prefers to retain critical engineering work.
---

# Engineering walkthrough

## Purpose and when to use

Help the developer understand behavior and retain ownership without a large
generated narrative. Use on request or as a proposed aid for a material decision.

## Required context

Developer's focus, intent/decisions, actual implementation, relevant invariants,
failure scenarios, and available verification evidence.

## Procedure

1. Select the smallest useful behavior path and a few code references.
2. Explain the entry point, important data flow/state transitions, key abstraction,
   and why the chosen approach fits the requirements.
3. Identify invariants, failure modes, detection/recovery, and what checks do or do
   not demonstrate. Distinguish observed implementation from inferred behavior.
4. Surface decisions still owned by the developer. Support human implementation
   of critical parts while assisting tests, discovery, or review if preferred.
5. Offer one focused expansion only if useful; do not narrate every line.

## Expected output

A short explanation anchored in actual code, normally one behavior path plus its
invariants and failure cases. Add a diagram only when it improves understanding.

## Boundaries

Do not claim understanding on the human's behalf, substitute explanation for
verification, expose confidential code elsewhere, or pressure increased delegation.

## Completion criteria

The relevant path, rationale, risks, and pending decisions are inspectable.
If evidence/access is missing, identify what cannot be explained reliably.
