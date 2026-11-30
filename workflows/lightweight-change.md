# Lightweight change — L1

**Use:** documentation correction, formatting, mechanical change, small local fix/refactor
with understood scope and low impact. Authentication or production changes do not
become L1 because the edit is short.
**Inputs:** clear request, relevant project instructions, target code/document.

1. Inspect the affected behavior and nearby checks. State a material assumption only if needed.
2. Make the smallest appropriate change using established conventions.
3. Run proportionate checks: for a bug, reproduce and verify the relevant scenario
   where practical; for docs, inspect meaning and affected links.
4. Report the behavior changed, actual checks/results, and any material gap.

**Approval:** no new approval for routine work already authorized; apply root rules
if a material choice or consequential operation appears.
**Agent responsibility:** keep scope small; do not generate full specifications,
extra role interactions, or tests that only restate trivial edits.
**Completion:** scoped change inspected and relevant evidence or gaps reported.
**Escalation:** unknown impact, public contracts, data/security boundaries, wider
scope, or a hard-to-explain failure requires the appropriate fuller workflow.
