# Synthetic example — small bug fix

**Intent:** a summary count shows `1 items`; preserve existing behavior except
singular formatting. The affected helper and its tests are inspected. Risk L1.

**Execution:** use the established singular/plural convention and change the
helper. No architecture brief, detailed plan, or additional agent is needed.
Check zero, one, and multiple-item output using the project's focused tests.

**Illustrative delivery:** implemented singular formatting; AC-001 is the
one-item case, AC-002 is preservation of zero/multiple output. In a real task,
include the actual executed command/result or label checks NOT RUN/BLOCKED.
No execution results are asserted by this example.

**Escalation:** discovering localization or a public formatting contract would
require broader inspection and potentially a decision before expanding the fix.
