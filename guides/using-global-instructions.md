# Manual and global integration

Use the content of root `AGENTS.md` as portable personal defaults. Before applying
it, inspect existing instructions and organizational policy. Merge deliberately;
do not overwrite existing configuration or weaken higher-priority requirements.
This repository does not perform configuration changes for you.

Keep repository commands, architecture, and business constraints in that project.
Provide supporting harness documents selectively. Relative paths in the routing
table refer to the harness checkout; copying `AGENTS.md` elsewhere does not make
its sibling files available. Replace references with your authorized checkout path
when useful, or paste the selected document content into the task.

## Codex

Codex documents global instructions through `AGENTS.md` in its configuration home
(normally `~/.codex/AGENTS.md`) and project instructions through repository files.
Manually merge the root content into the appropriate existing instruction source.
Consult the current discovery/override rules before relying on file precedence.
Ask the tool to identify the instructions actually loaded; do not assume Markdown
links load their targets. [Official Codex guidance](https://developers.openai.com/codex/guides/agents-md/).

## Claude Code

Claude Code documents user instructions in `~/.claude/CLAUDE.md` and project
instructions in `CLAUDE.md` or `.claude/CLAUDE.md`. Manually merge portable rules
into the applicable source. Direct `AGENTS.md` loading depends on version and
settings; do not assume it is universal. Use the documented file mechanism or
supply Markdown explicitly, and confirm loaded context.
[Official Claude Code guidance](https://code.claude.com/docs/en/memory).

## Other assistants and manual fallback

Use the tool's documented instruction mechanism or paste the root rules at task
start. Supply one relevant workflow/skill and necessary project facts when needed.
If the model cannot access files, paste their contents instead of sending paths alone.
If native skills are supported, reuse the same `SKILL.md` content through the
documented mechanism; no executable adapter is required.

No native skills, automatic discovery, link traversal, subagents, or persistent
memory are prerequisites. Do not invent configuration keys. Model-specific
instructions never grant permissions beyond host/organizational authorization.

Tool-specific sources were checked on 2026-11-30; versions and behavior can change.
