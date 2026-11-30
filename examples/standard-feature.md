# Synthetic example — standard feature

## Task Intent

Add user-selected page size to an existing list. Preserve filtering and ordering.
Use the current API; exclude saved preferences and new dependencies. Risk L2.

## Decision Brief

- **Finding:** the inspected synthetic API accepts bounded page sizes.
- **D-001:** choose allowed sizes and default. Recommend existing project options
  20/50/100 with default 20 for predictable workload; allowing arbitrary values
  offers flexibility but needs additional bounds and UI. These numbers are example
  proposals, not universal requirements. Material product choice: approval pending.
- **R-001:** large sizes could slow rendering; enforce the agreed bound.
- **AC-001:** selecting an approved size preserves filter and order.
- **AC-002:** malformed or out-of-range values are rejected or normalized according
  to the approved behavior; boundary cases are included.
- **Exclusions:** persistence, API redesign, and unrelated list refactoring.

After explicit approval, keep the acceptance table here and create only the short
implementation plan needed. Implement and verify the agreed positive, invalid,
boundary, and regression cases. Delivery maps criteria to actual evidence; this
example does not claim tests ran or the decision was approved.
