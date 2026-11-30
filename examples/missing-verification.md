# Synthetic example — delivery with missing evidence

The table below is illustrative; it records no execution from a real project.

**Status:** implemented; not ready for acceptance because a material integration
criterion is unverified.
**Behavior:** the request handler and focused checks have been added.
**State:** a real report must name the actual revision/working state and environment.

| Criterion | Evidence | Status |
|---|---|---|
| AC-001 Valid input | Unit tests were written, but no runner was available | NOT RUN |
| AC-002 Persistence round trip | Required test database/access unavailable | BLOCKED |
| AC-003 Review of error mapping | Source inspection only; no execution proof | INCONCLUSIVE |

**Deviation:** none identified from inspection.
**Limits:** build, runtime behavior, integration, and independent review are unverified.
**Human action:** arrange the authorized environment and inspect consequential logic.
**Sign-off:** pending. The report does not call written tests passing tests.
