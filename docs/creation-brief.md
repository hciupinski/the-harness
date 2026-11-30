# Harness creation decision brief

## Intent and findings

Create an English, vendor-neutral engineering playbook for trustworthy delegation,
human understanding, and evidence-based delivery. Discovery found an empty local
directory and an empty GitHub repository owned by the authenticated account.
The supplied repository is public. The user explicitly approved public publication
on 2026-11-30, replacing the original private-publication requirement.

## Decisions

- **D-001 — Destination:** use the supplied `the-harness` repository. The latest
  explicit destination supersedes the illustrative `engineering-harness` name.
- **D-002 — Entry point:** make `AGENTS.md` self-contained, with a routing table.
  Supporting documents are optional context, never prerequisites for safeguards.
- **D-003 — Structure:** use core rules, standards, workflows, conceptual roles,
  six skills, templates, profiles, improvement guidance, examples, and usage guides.
  Consolidate testing into verification, token efficiency into context management,
  and documentation/performance guidance into implementation standards.
- **D-004 — Format:** Markdown only. Skills are manually usable procedures;
  minimal name/description metadata may help compatible tools discover them.
- **D-005 — Validation:** check local references and document structure, inspect
  all documents for consistency, and provide manual behavioral scenarios.
  Static checks and editorial review do not establish model adherence.
- **D-006 — Visibility:** retain public visibility and publish to the supplied
  repository, explicitly authorized by the user on 2026-11-30.

## Alternatives and consequences

One large instruction file would reduce navigation but inflate every task's context.
The full illustrative file tree would increase maintenance and repeated guidance.
Use a compact entry point with distinct supporting responsibilities instead.
No framework, model, installation mechanism, or agent orchestration is required.

## Boundaries and risks

- **R-001:** public publication exposes all committed content. Include only the
  reviewed generic guidance and synthetic examples; privacy boundaries still apply.
- **R-002:** Markdown cannot enforce permissions or guarantee agent behavior.
  Document host enforcement and label behavioral evaluation limits explicitly.
- Include only generic guidance and synthetic examples. Exclude project records,
  confidential material, executable tooling, telemetry, and global config changes.

## Acceptance

- **AC-001:** concise standalone global rules and selective context routing.
- **AC-002:** human decisions, risk levels, approval boundaries, and evidence states.
- **AC-003:** six usable skills, including a read-only retrospective by default.
- **AC-004:** optional profiles, practical templates/examples, and manual scenarios.
- **AC-005:** English Markdown, valid internal references, complete consistency review.
- **AC-006:** meaningful Git commit and publication at the authorized visibility,
  or exact remaining commands if publication is unavailable.

## Resolved decision

**Q-001 — Resolved:** the user explicitly selected public publication on 2026-11-30.
No material decisions remain unresolved for publication.
