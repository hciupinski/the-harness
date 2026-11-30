# Failure diagnosis

Use categories to locate a cause, not assign blame. Several may interact.

| Category | Diagnostic question |
|---|---|
| Requirement ambiguity | Was the intended behavior actually established? |
| Missing context | Was a necessary source unavailable or omitted? |
| Incorrect context | Was a relied-on source wrong, stale, or misinterpreted? |
| Excessive context | Did irrelevant/repeated material obscure the decision? |
| Instruction conflict | Did authoritative requirements disagree? |
| Instruction ambiguity | Did wording reasonably admit the failed behavior? |
| Missing verification | Was a relevant outcome left unchecked? |
| Missing deterministic enforcement | Could an existing practical check have caught the failure? |
| Incorrect autonomy | Did action or approval boundaries mismatch the risk? |
| Model limitation | Did the model fail despite adequate context and instructions? |
| Tool limitation | Did unavailable capabilities, permissions, or environment prevent the task? |
| Unnecessary orchestration | Did extra roles/handoffs increase effort without useful evidence? |
| Human approval failure | Was approval inferred, uninformed, or applied beyond its scope? |
| Communication failure | Were material choices, uncertainty, or results obscured? |

Then distinguish **harness defect**, **noncompliance with an existing rule**,
**project issue**, **runtime/tool limit**, and **isolated event**. State confidence
and evidence gaps. A missing transcript is not evidence that an approval never happened.
Do not diagnose model limitations solely from a single unexplained failure.
