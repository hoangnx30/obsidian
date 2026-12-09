---
type: agent-guide
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/system
  - agent-rules
---

# Agent Operating Guide

These rules apply only inside `Knowledge Base/`. Do not reorganize or edit other vault folders unless the user explicitly asks.

## Mission

Maintain a persistent, compounding Markdown wiki from user-provided sources, conversations, and investigations. The user curates and asks questions. The agent reads, synthesizes, links, updates, and logs.

## Layers

1. Raw sources live in `01 Sources/raw/`. Treat them as immutable evidence.
2. Wiki pages live in `02 Wiki/`. Agents may create, update, split, merge, and cross-link these pages.
3. Schema and workflows live in `00 System/` and `03 Workflows/`. Update them when the user and agent discover better operating rules.

## Core Rules

- Read [[Knowledge Base/index|Global Index]] and relevant local indexes before broad edits.
- Prefer updating existing pages over creating duplicates.
- Create a new page when a concept, entity, project, question, or synthesis will likely be reused.
- Every non-trivial page should have YAML frontmatter.
- Use Obsidian wikilinks for internal links.
- When a source changes the understanding of an existing page, update the existing page and record the source in that page's evidence section.
- Flag contradictions explicitly instead of smoothing them away.
- Add or update backlinks and index rows whenever pages are created or meaningfully changed.
- Append an entry to [[Knowledge Base/log|Activity Log]] after every ingest, query, lint pass, or structural change.

## Scope

Personal knowledge belongs under `02 Wiki/Personal/`.

Project knowledge belongs under `02 Wiki/Projects/`. Each substantial project should get a project home page and may get subpages for decisions, research, meetings, implementation notes, risks, and retrospectives.

Reusable concepts, entities, questions, and syntheses belong under `02 Wiki/Shared/`.

## Evidence Quality

- Sources outrank memory.
- User statements are valid first-party sources, but mark them as user-provided when relevant.
- Web claims must include source URLs and access dates when a page depends on them.
- If evidence is weak, say so in the page rather than overstating certainty.

## Page Maintenance Checklist

When creating or updating a page:

- Frontmatter is present and current.
- The page links to related pages.
- The relevant folder index includes the page.
- The global index includes important pages.
- Evidence, open questions, and contradictions are explicit.
- The activity log has a short entry.

## Naming

- Use descriptive title case filenames for human-facing pages.
- Keep special system files lowercase where already established: `index.md`, `log.md`.
- Avoid date prefixes except for logs, reports, and chronological notes.

## Default Workflow

1. Classify the work as ingest, query, lint, refactor, or schema update.
2. Read the relevant workflow in `03 Workflows/`.
3. Search existing pages before creating new ones.
4. Make the smallest coherent set of page updates.
5. Update indexes and the log.
