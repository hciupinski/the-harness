# Engineering principles

The operational essentials are in [AGENTS.md](../AGENTS.md); this document explains
how to choose between competing engineering goals.

- Prefer a decision the developer can assess over a plan they cannot meaningfully review.
- Prefer reproducible evidence over confident language or a second agent's agreement.
- Prefer an existing deterministic check over another behavioral rule where practical.
- Prefer a simple design justified by current requirements over speculative extensibility.
- Prefer a small, relevant context set over an exhaustive instruction collection.
- Match autonomy and verification to impact, uncertainty, reversibility, and exposure.
- Preserve correctness, security, and maintainability when speed or token savings conflict.
- Keep documentation that supports decisions, operation, or maintenance; remove effort logs.
- Use significant failures to improve the process, without adding global rules for every incident.

Human attention and engineering understanding are delivery constraints. Apply
[ownership guidance](human-ownership.md) when delegation would obscure either.
Use [communication guidance](communication.md) to expose decisions with minimal review effort.
