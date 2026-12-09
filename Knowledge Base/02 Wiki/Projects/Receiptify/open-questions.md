---
project: Receiptify
type: open-questions
status: unresolved
created: 2026-09-28
updated: 2026-09-29
tags: [receiptify, planning, questions]
---
# Open questions and validation steps

Do not treat these defaults or experiments as approved decisions.

1. Gemini model and actual free quota: evaluate 20–30 representative receipts, measuring corrected items/amounts and token usage.
2. Compression: dimensions/quality/format fallback, long images, orientation, unsupported inputs and mobile memory.
3. Orphan-candidate cleanup rules and audit retention. No automatic expiry for pending originals or soft-deleted transactions/restorable images; successful-confirmation original cleanup remains enabled. Long-term storage management and backup/restore are deferred in [[02 Wiki/Projects/Receiptify/technical-debt|Technical debt]], not v1 planning blockers.
4. Actual hosted scheduling/free limits. Durable queue/leases/retry and expired-final-attempt recovery are implemented/tested locally; Vault/cron operator setup remains unconfigured live.
5. Discord identity linking and real slash-command message archival; button must target a message with a usable image/reference. User confirmed family messages will be retained and the app must not delete them; the technical integration still requires verification.
6. Resolved for current reports: exact integer VND with no hidden tolerance; no-item transaction amounts combine with matching tagged item amounts from itemized receipts, without whole-basket duplication. Separate discount layers and no voucher allocation remain confirmed. A future multi-tag filter UI needs its own union/intersection definition.
7. Future backlog, not a v1 blocker: budgets and refund accounting. Both are explicitly deferred; focus on reporting in v1.
8. Owner provisioning and future group lifecycle; whether transaction workspace moves are permitted.
9. Managed-catalog product questions are resolved and the specification is approved. Review the proposed T40–T55 implementation plan and hybrid relational/JSONB system design before authorizing migrations, prompt/application changes or the guarded local transaction-data reset.

## Repository status and review gate

The user authorized autonomous implementation after planning. Source, migrations, pinned dependencies, setup documents and local checks now exist. Real Google/Gemini/Discord/scheduler configuration and live readiness remain pending; no deployment occurred. Git initialization was rejected by automatic approval review and requires explicit user authorization. See [[02 Wiki/Projects/Receiptify/implementation-status|Actual verification]] and [[02 Wiki/Projects/Receiptify/implementation-plan|Plan]]; do not equate local tests with zero security bugs or completed live checks.

## Sources and related pages

`docs/spec.md` sections 2–6, 10 and 16, Draft updated 2026-09-29; conversations 2026-09-28–29. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/decisions|Decisions]] · [[02 Wiki/Projects/Receiptify/architecture|Architecture]].
