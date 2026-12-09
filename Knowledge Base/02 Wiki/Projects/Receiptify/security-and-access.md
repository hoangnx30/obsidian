---
project: Receiptify
type: security
status: local-verification-live-gates-pending
created: 2026-09-28
updated: 2026-10-01
tags: [receiptify, security, authorization]
---
# Security and access

Enforce permissions in the backend, Postgres RLS and Storage, not merely through hidden frontend controls. Household Admin cannot read the wife's personal workspace; Member cannot read the husband's.

| Actor | Own personal workspace | Another user's personal workspace | Household | Group settings |
| --- | --- | --- | --- | --- |
| Provisioned Member | Full transaction management | None | Full transaction management | None |
| Group Admin | Full transaction management | None | Full transaction management | Allowed |
| Anonymous or unprovisioned external account | None | None | None | None |

## Technical requirements

Static-SPA session persistence is implemented in [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry UX]] (ADR-005, superseding ADR-003). Supabase browser PKCE stores the refresh credential in JavaScript-readable browser storage, which accepts a larger XSS/shared-device exposure in exchange for no app-owned auth function. CSP, React escaping, dependency discipline and global logout mitigate but do not eliminate credential theft. Access JWTs remain checked by Supabase/RLS, already-issued JWT expiry stays explicit, and persisted authentication never creates grants or workspace access.

Local-development password sign-in is an explicitly requested, tightly guarded exception to production Google-only UI: dev build, opt-in flag and loopback app/API are all required. It uses real Auth and RLS; a browser test proves account switching/private-entry isolation and Member settings denial. No privilege derives from the selected label. Production assets exclude synthetic credentials. See [[02 Wiki/Projects/Receiptify/local-development|Local development]].

Security verification remains mandatory. Actual PostgreSQL plus isolated real Supabase API/Storage tests passed both owners' isolation, Member/Admin shared access, outsider denial, protected RPC writes, private image download/signing and cross-user Edge upload denial. Group Admin is not a private-data superuser. Privileged image confirmation has local Edge/browser evidence. These checks do not certify every attack path or live Google/provider configuration; see [[02 Wiki/Projects/Receiptify/implementation-status|Evidence and limitations]].

- Derive actors from verified credentials; never trust client-supplied user/role/workspace IDs as authorization.
- Apply RLS and constraints to child entities, aggregates, audit records, files and mutations. Service-role handlers must explicitly authorize actions because they bypass RLS.
- Use parameterized SQL against injection; test IDOR and cross-workspace access; never render unsafe OCR HTML.
- Verify Discord raw-body signatures, allowed channels/users, account linking and current membership.
- Configure Google redirect allowlists, rate limits and upload/extraction limits. Omitting a custom CAPTCHA does not remove abuse prevention.
- Use private buckets and short-lived signed URLs. Bearer links may remain valid until expiry after permissions change.
- Forbid arbitrary URL fetching; validate file formats, sizes and attachment-source redirects.
- Partition query caches by user/workspace; cancel/clear on account changes; do not persist private data by default.
- Audit history is server-authored, append-only and workspace-scoped. Soft deletion does not widen read permissions.

Positive and negative tests are required for each actor/resource, including direct API calls. Do not claim verified security or test execution without evidence. Application isolation does not prevent infrastructure access by holders of Supabase service credentials.

## Sources and related pages

Conversation 2026-09-27–28; `docs/spec.md` sections 8, 13, 15 (Draft). [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/product-scope|Scope]] · [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]].
