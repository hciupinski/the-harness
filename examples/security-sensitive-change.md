# Synthetic example — tenant authorization

**Intent:** prevent one tenant from accessing another tenant's record. Risk L4
even if the fix is a small predicate. Keep the deny behavior and ownership model
human-led; UI filtering is insufficient evidence of trusted-side authorization.

Discovery traces identity, resource ownership, authorization enforcement, and error
handling. The decision brief exposes existing assumptions and proposed policy.
Negative checks cover anonymous, wrong-tenant, and insufficient-role requests;
positive checks cover authorized access without leaking record existence/details.

Implement only the authorized policy. Verify with synthetic identities in an
authorized test environment, and seek relevant security/independent review.
Do not inspect customer records or perform production probing to prove the fix.

Delivery separates actual test evidence, review limits, remaining risks, and human
acceptance. Production rollout requires separate explicit authorization; approving
the policy does not grant deployment permission.
