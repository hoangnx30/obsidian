# M6 AEFS Acceptance Letter Ticket 1423280

## Summary

Azure Boards bug 1423280 covers AEFS acceptance letter defects in [[M6 Project Workflows]] and the `ops-fm-doc` document service: short date formatting, missing `cc`/`bcc`, APFS wording leaking into AEFS output, incomplete covenant clause text, DFS-required timely-submission wording, extra non-DFS paragraphs, and conditional management-letter wording.

## Current Evidence

- The work item is still in Azure Boards state `New` as of 2026-08-25, so it has not been administratively closed.
- It has fixed-code links to commit `224154d3acfff3d5062530bf9142fe9fc766c193` and merge commit `e53c880c72b4c3031f8ab0b520f44741ef5ae957` in `ops-fm-doc`.
- PR 99057 was completed into `main` on 2026-08-25 and includes work item 1423280.
- The relevant regression test is `src/documents/services/__tests__/aefs-audit-acceptance-letter.service.spec.ts`.

## Verification

The focused `ops-fm-doc` test command passed:

```bash
npm test -- aefs-audit-acceptance-letter.service.spec.ts --runInBand
```

The test asserts full month date rendering, AEFS wording, `cc`/`bcc`, covenant clause inclusion, removal of APFS wording, removal of non-DFS paragraphs, and conditional management-letter text.

## Related

- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Project Workflows]]
