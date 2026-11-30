# Optional profile — TypeScript

Load only for TypeScript work. Follow project compiler, runtime, framework, and
package-management conventions; no library is required by this profile.

- Preserve meaningful type safety. Avoid unchecked assertions, broad `any`, and
  suppressed errors as substitutes for understanding the data or control flow.
- Validate external data at runtime at trust boundaries. Static types do not
  validate network payloads, persisted JSON, environment values, or user input.
- Keep API wire contracts and frontend/backend expectations compatible; optional
  fields, nullability, error shapes, and serialization need observable checks.
- Use the project's lockfile and dependency policy. Assess package provenance,
  install scripts, runtime support, and unnecessary dependency growth.
- Test relevant behavior across async failures, boundaries, and browser/runtime
  differences; type-checking alone does not establish behavior.
- Keep authorization and secrets on trusted boundaries. Consider injection/XSS,
  unsafe HTML/URLs, sensitive browser storage, and untrusted data rendered in the UI.
- Keep components/modules focused and async state/error handling explicit. Prefer
  established project patterns over new state layers or speculative generic helpers.

Use the general [verification standard](../standards/verification.md) for reporting.
