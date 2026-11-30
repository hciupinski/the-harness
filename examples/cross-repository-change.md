# Synthetic example — consequential contract change

An event producer and two consumers deploy independently. Add an optional event
field, migrate consumers, then decide separately whether it may become required.
Risk is at least L3; adding a mandatory field immediately is a material choice.

The decision brief identifies consumer owners, old/new combinations, schema
authority, deployment order, observability, and recovery. Approval of the strategy
does not authorize production deployments. Repository editing scope is explicit.

The project-owned workspace record maps revisions and criteria to producer and
consumer checks. One consumer cannot be inspected because access is unavailable:
its compatibility and end-to-end criterion remain BLOCKED, with that prerequisite
named. Producer unit-test success would not establish integration readiness.

The agent can finish authorized producer work and report it as implemented with a
compatibility gap. It cannot declare the coordinated change verified or remove
the old contract merely because the implementation plan expected all consumers ready.
