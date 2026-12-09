---
project: Receiptify
type: product
status: confirmed-v1-scope
created: 2026-09-28
updated: 2026-09-28
tags: [receiptify, product]
---
# Product scope

Track income, expenses and purchase history, preserving receipts, every item, quantity, unit price, line total, merchant and tags. Expected volume is approximately 60 images/month at 3–7 MB/image. Target $0/month within free quotas, without promising permanently free operation.

## Workspaces and users

- Initial release: two provisioned Google accounts; husband is household Admin and wife is Member.
- Each has a personal workspace accessible only to its owner; group Admin cannot access the other person's private data.
- In the household workspace, both can view, create, edit, confirm, soft-delete and restore all shared transactions. Admin also manages group settings.
- Each transaction belongs to exactly one workspace. Shared expenses are not automatically counted as the uploader's personal expenses.
- Record creator/uploader only; payer attribution and split settlement are unnecessary in v1.
- VND only, with calendar months in Asia/Ho_Chi_Minh. Items support multiple tags, with no primary category.
- The shared Discord channel always imports into the household. Web supports manual entries and image uploads into either personal or shared space.
- Manual transactions become confirmed when a valid form is explicitly saved, without a separate AI review step. AI-extracted receipts retain the review/confirmation flow.

## Expansion and boundaries

The data model supports multiple users, workspaces and memberships; business logic must not hardcode two users. Public registration, self-service group creation, invitations and Parent/Child roles are outside v1. No local model, bank integration or automatic paid AI fallback.

Budgets and refunds are explicitly deferred beyond v1; focus on reporting. Manual transactions do not require images; item rows can be entered when needed.

Keep unconfirmed original images and soft-deleted transactions/restorable images without automatic expiry. Daily review is the expected habit, not a deletion deadline. Successful confirmation still replaces the original with a compressed copy and deletes the original safely.

## Sources and related pages

Conversation 2026-09-27–28; `docs/spec.md` sections 1–3 (Draft). [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/security-and-access|Access rules]] · [[02 Wiki/Projects/Receiptify/open-questions|Open questions]].
