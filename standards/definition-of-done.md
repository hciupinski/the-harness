# Definition of done

Before calling a task ready for human review, check that:

- Agreed behavior is implemented within scope and material choices remain authorized.
- Every material acceptance criterion has current evidence or an explicit gap.
- Relevant failures, skipped checks, and attribution uncertainty are visible.
- Needed contract, usage, configuration, and operational documentation is current.
- Consequential changes received justified review, or its absence is disclosed.
- Security/privacy boundaries and project policies remain satisfied.
- The developer can inspect key decisions and understand consequential behavior.
- A concise [delivery report](../templates/delivery-report.md) identifies deviations,
  residual risks, acceptance blockers, and the review/sign-off still needed.

Use precise status: **implemented**, **verified**, **ready for human review**,
**blocked**, or **not ready for acceptance**. Partial implementation is not complete;
implementation with a material verification gap is not verified. Human acceptance
is a separate recorded decision, never inferred from silence or agent confidence.

For L1, these checks can be a short task response. Do not create a checklist file
or ceremony when the task does not benefit from one.
