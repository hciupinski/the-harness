# Optional profile — Cybersecurity

Load for threat modeling, security-sensitive changes, or focused security review.
The mandatory boundaries remain in [security standards](../standards/security.md).

- Model assets, attackers, entry points, trust boundaries, privileges, and abuse
  cases at the scope of the change. Document relevant assumptions and residual risk.
- Check authentication separately from authorization. Test denied access,
  cross-user/tenant/resource access, privilege changes, and fail-closed behavior.
- Minimize sensitive data collection, exposure, access, and retention under approved
  policy. Inspect logs, error responses, exports, backups, and support paths.
- Prefer established reviewed security mechanisms; cryptographic changes and key
  lifecycle decisions require appropriate human expertise and explicit control.
- Inspect defaults, attack-surface growth, dependency provenance, and configuration
  that can undermine otherwise correct code.
- Use authorized, bounded negative tests. Do not perform live exploitation, broad
  scanning, data extraction, or production mutation simply because review is requested.
- Explain coverage limits: absence of a scanner finding is not proof of security,
  and a checklist does not establish that a trust boundary was tested.
