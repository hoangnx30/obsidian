# M6 AEFS Stale APFS Checklist Row

## Diagnosis

An AEFS Review page can continue to show the APFS-only question “Final APFS. The APFS ADB disbursement is matched/reconciled with LFIS data, and no further transactions are expected.” after that question has been removed from the current AEFS checklist and mock fixtures.

The Angular `AefsReviewService` loads two sources:

- persisted `core:aefs-review` rows for the monitoring ID;
- the versioned AEFS checklist from `GET /api/aefs/review-checklist/{version}`.

`mapApiItemToRow` uses the current checklist question when the persisted row's `subSection` exists in that checklist. When a stale subsection is no longer present, it falls back to the persisted row's own `question`. The UI does not filter persisted rows merely because their subsection was removed from the current checklist.

For local monitoring `b19b9023-392c-49d4-9496-960ba7cf818d`, the Core API returned a stale row with ID `b19b9023-392c-49d4-9496-960ba7cf818d:E.1.i:v1`, subsection `E.1.i`, sort order `26`, and the APFS-only question. Its Cosmos timestamp was `2026-09-07 16:31:37 +07`, matching the page's Last updated time. The uncommitted source removal had a filesystem modification time of `16:32:12 +07`, so this row was persisted about 35 seconds before the question was removed from the worker's AEFS checklist.

## Implication

Removing the question from source controls future seeding and checklist responses, but does not migrate or delete rows already persisted in Cosmos/Redis. Existing bad AEFS rows require targeted data cleanup, or the read path must explicitly ignore persisted subsections absent from the AEFS checklist. Cleanup should be scoped by monitoring ID and subsection and coordinated with cache invalidation.

## Checklist-Driven Guard

On 2026-09-07, the initial component-specific `E.1.i` exclusion was replaced with a general reconciliation rule in `AefsReviewService`. After fetching the versioned backend checklist, the service builds the valid subsection set and maps only persisted rows whose subsection is present in that checklist. `AefsReviewComponent` remains generic and contains no subsection hardcode.

This keeps the backend checklist authoritative for which rows are rendered while preserving matching persisted responses. A focused service regression test covers a stale `E.1.i` row and confirms that a valid row uses the current checklist question. The production Angular build passed, and live-browser verification confirmed that the conclusion section displayed E.1 through E.5 without the stale APFS question.

The implementation is commit `a110234d` on `fix/aefs-checklist-filter` and is proposed to `dev` in [m6 PR 101543](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101543). The PR was active and mergeable when created.

## Related

- [[M6 Project Workflows]]
- [[M6 AEFS Audit Genie Retry]]
- [[M6 APFS Audit Genie Retry]]
