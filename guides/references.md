# References and research boundaries

Primary sources checked on 2026-11-30. These inform selected practices; the harness
is an original synthesis, not a copied instruction collection or compliance claim.
Operational instructions remain usable without loading these sources.

| Source | Use in this repository |
|---|---|
| [Codex: custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md/) | Manual/global instruction integration; recheck current host behavior before configuration |
| [Claude Code: memory and instruction files](https://code.claude.com/docs/en/memory) | Separate vendor integration notes; explicit loading assumptions and fallback |
| [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf) | Security considered throughout development and verification; no certification implied |
| [OWASP Top 10 for LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Prompt injection, sensitive information, and excessive permissions as relevant threat categories |

Engineering judgments such as concise decision briefs, task-local identifiers,
risk levels, and the retrospective workflow are design choices for this playbook,
not externally validated standards. No claims are made about universal model
capabilities or measured productivity gains. Manual evaluation results must be
recorded separately from structural checks and editorial review.
