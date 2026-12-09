---
name: m6-settings-admin-impersonation
description: Use T0A to inspect admin Settings locally
type: project
modified: 2026-11-24T09:58:19.161Z
---

For local M6 admin Settings, use `http://localhost:4200/settings?user=T0A`. User supplied this identity, and browser verification on 2026-11-24 confirms access to Regional Focals, Country Focals, Sectors and Assessment Module. MKL/ANB and the tested non-impersonated session redirected to Tasks under the existing access guard. **Why:** those redirects were an identity/permission limitation, not a broken Settings route. **How to apply:** use the authorized T0A impersonation for local Settings UI checks; never loosen guards or grant roles to make verification pass. Navigate tabs without changing configuration fields or submitting saves. Do not infer production permissions from local access. See [[M6 Angular Route Layout Audit]] and [[M6 Frontend Layout and Scroll Ownership]].
