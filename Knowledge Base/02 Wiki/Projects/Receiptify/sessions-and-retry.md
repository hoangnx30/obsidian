---
project: Receiptify
type: architecture
status: local-verified-hosted-pending
created: 2026-09-28
updated: 2026-10-01
tags: [receiptify, authentication, static-spa, ux]
---
# Browser sessions and explicit retry UX

The user selected a simple static SPA on 2026-10-01. Supabase browser PKCE now provides reload-safe login without an app-owned authentication endpoint. This supersedes the locally tested HttpOnly-cookie architecture from 2026-09-28; repository ADR-003 retains that history and ADR-005 records the new accepted decision.

## Authentication decision

Google login uses Supabase Auth PKCE directly from the React application. The SDK detects the callback, persists the session in browser storage, refreshes access tokens and restores identity after reload. There is no `/api/auth/*`, Vite auth middleware, Pages Function, `SESSION_SECRET` or custom refresh protocol. The browser receives only the public Supabase URL/key; service-role, Google, Gemini, Discord and worker secrets remain backend-only.

The refresh credential is JavaScript-readable. A successful XSS can exfiltrate it and keep using the session until revocation or expiry; this is the explicit tradeoff accepted for static-only hosting. React escaping, no unsafe HTML, restrictive Vercel/Cloudflare CSP, dependency discipline, global Supabase logout and backend RLS/grant checks reduce but do not remove the risk. Users must sign out on shared devices and clear site data if a device is lost or compromised.

Identity change/logout cancels and clears fetched caches and resets sensitive Zustand state. Global sign-out requests Supabase refresh-token revocation and clears browser persistence; already-issued JWTs still follow their normal expiry. Authentication never creates app authorization: active grants, private ownership, household membership, RLS, Storage policies and privileged handler checks remain authoritative.

## Receipt status decision

Queued, running, scheduled retry, due retry, failed and ready states have distinct labels. Show attempts and safe last error; scheduled retries show next time in Asia/Ho_Chi_Minh and minutes remaining. Retry-related controls remain visible disabled during queue/running/backoff, with an explanation; failed active drafts retain the existing authorized/quota-controlled Retry action.

Migration 0015 adds next_attempt_at and lease_until to the workspace-authorized status RPC, never lease token/private error details. Existing queue retry/backoff policy is unchanged. The UI change does not fix Gemini provider availability, billing or invalid-request causes.

## Evidence and handoff

Static migration verification passed TypeScript, Biome, 18 test files/41 tests, 12 local configuration tests and the production build. An isolated Chrome fixture proved PKCE challenge/exchange, browser-storage persistence across reload, explicit retry states at 320/768/1024/1440px, global Supabase logout and storage clearing. External services were blocked and no local database rows were inserted. Sensitive configured values and obsolete cookie-auth markers were absent from the build.

`vercel.json` follows Vercel's documented Vite SPA rewrite and adds build/output settings plus security headers. Actual Vercel deployment, delivered-header inspection, deep links and hosted Google OAuth remain external verification gates. No deployment, commit or push was performed for this migration.

## Sources and related pages

User decision 2026-10-01; repository docs/spec.md, docs/sessions-and-retry.md, ADR-003/ADR-005, Supabase client/Providers/login/logout, Vercel config, static-host and Chrome regressions, and verification output.

Official Vercel references accessed 2026-10-01: Vite SPA hosting and `vercel.json` project configuration. Supabase browser behavior was verified against installed SDK 2.117.2 and local fixtures; no hosted provider behavior is claimed from mocks.

[[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]] · [[02 Wiki/Projects/Receiptify/local-development|Local setup]] · [[02 Wiki/Projects/Receiptify/architecture|Architecture]].
