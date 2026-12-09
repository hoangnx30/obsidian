---
type: system
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/system
  - sources
---

# Source Policy

## Raw Sources

Raw sources belong in `01 Sources/raw/` and should not be edited after ingestion. If a source needs cleanup, create a cleaned derivative or summary page rather than rewriting the raw file.

## Source Types

Accepted sources include:

- Articles, essays, documentation, papers, and PDFs.
- Meeting notes, transcripts, and project documents.
- Journal entries or personal reflections supplied by the user.
- Images and diagrams, stored in `01 Sources/assets/` when they support the source.
- Chat-derived answers that the user chooses to preserve.

## Ingestion Status

Use these values in [[Knowledge Base/01 Sources/index|Sources Index]]:

- `unprocessed`
- `processing`
- `processed`
- `needs-review`
- `superseded`

## Citation Standard

For web sources, capture:

- Title
- Author or organization
- URL
- Date published or updated, when available
- Access date
- Processing status

For local files, capture:

- File path
- Date added
- Source owner or origin, if known
- Processing status

## Evidence Handling

Do not treat all sources equally. Prefer primary sources, original documents, official docs, and direct user-provided context. Mark weak, speculative, or secondhand claims clearly.
