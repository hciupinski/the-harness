# Adapting to models and capabilities

Keep the engineering contract stable: scope, decision authority, acceptance
criteria, security boundaries, evidence, and honest reporting. Adapt the amount
and format of context to demonstrated capabilities, not provider branding.

- With small context windows, use root rules plus narrow project excerpts and one
  relevant procedure. Replace stale detail with a compact state handoff.
- Without file access, paste selected Markdown and necessary source/test excerpts.
  An unavailable reference is a gap, not evidence that the file was read.
- Without execution tools, ask for a proposed patch/check procedure and label
  checks NOT RUN. Have the developer execute authorized checks and supply results.
- Without subagents, switch conceptual roles sequentially or use a human reviewer.
  Label same-context self-review; it is not independent validation.
- Without memory, restate compact approved decisions and current verification
  state at resumption. Do not claim access to previous conversations.
- When structured output is unreliable, use a small plain table or short labeled
  list. Preserve important distinctions rather than requiring a special syntax.

Use [manual scenarios](../improvement/regression-scenarios.md) to compare behavior
with the same inputs and capabilities, repeating where practical. Do not infer
general superiority from a single result or fabricate measured adherence.
Adjust clarity/context selection before expanding universal rules.
