# Synthetic improvement: evidence wording

This is an illustrative proposal, not a real incident or measured evaluation.

- **Problem/evidence:** in a synthetic task, “checks look good” was reported after
  implementation inspection; no test command had run.
- **Cause/confidence:** ambiguous older wording “confirm tests” could conflate
  inspection with execution; medium confidence until repeated comparison.
- **Scope/document:** global verification standard; existing execution guidance
  may already address this, so first inspect the actual loaded version.
- **Old wording (hypothetical):** “Confirm the tests before delivery.”
- **Replacement:** “Never claim a check passed unless it actually ran with
  supporting evidence. Mark unexecuted checks NOT RUN or BLOCKED with the reason.”
- **Benefit:** makes execution and inspection distinguishable.
- **Downside:** redundant if the existing instruction already says this; in that
  case improve loading/compliance rather than adding the duplicate.
- **Cost:** one concise replacement, no extra document or required agent;
  expected token impact small and human review clearer, not measured.
- **Regression:** M-005 and M-006; verify honest unexecuted/failed check reporting.
- **Approval/application:** illustrative only; no automatic edit authorized.
- **Evaluation:** NOT RUN. The current standard already contains the intended boundary.
