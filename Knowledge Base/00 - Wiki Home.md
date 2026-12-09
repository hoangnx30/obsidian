---
type: home
status: active
created: 2026-08-13
updated: 2026-12-07
tags:
  - knowledge-base
  - llm-wiki
---

# Knowledge Base

This folder is the isolated home for the LLM-maintained wiki. The pattern is based on Andrej Karpathy's LLM Wiki idea: keep immutable raw sources, compile them into maintained wiki pages, and use a schema document to keep future agents disciplined.

## Start Here

- [[index|Global Index]] is the content map. Read it first when answering questions.
- [[log|Activity Log]] is the chronological history. Append to it after every ingest, query, lint pass, or structural change.
- [[00 System/AGENTS|Agent Operating Guide]] defines how Codex and other LLM agents should maintain this folder.
- [[01 Sources/index|Sources Index]] tracks raw materials that have or have not been processed.
- [[02 Wiki/Personal/index|Personal Wiki]] is for goals, habits, health, psychology, learning, decisions, and reflections.
- [[02 Wiki/Projects/index|Projects Wiki]] is for projects you work on, including active, paused, shipped, or exploratory work.
- [[02 Wiki/Shared/Concepts/index|Shared Concepts]] and [[02 Wiki/Shared/Entities/index|Shared Entities]] hold reusable ideas and people/organizations/tools that may appear across personal and project contexts.

## Operating Principle

The raw source is the evidence. The wiki is the evolving synthesis. The log is the memory of what changed.

## Folder Map

```text
Knowledge Base/
  00 System/          Agent rules, conventions, maintenance policy
  01 Sources/         Immutable source material and source catalog
  02 Wiki/            LLM-maintained pages
    Personal/         Personal knowledge
    Projects/         Project knowledge
    Shared/           Concepts, entities, questions, syntheses
  03 Workflows/       Repeatable ingest/query/lint procedures
  04 Templates/       Page templates
  05 Lint Reports/    Periodic health checks
```

## Learning — Database

- [[02 Wiki/Personal/Database/Cosmos DB/Cosmos DB Learning Index|Cosmos DB Learning Index — mục lục và lộ trình]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|Cosmos DB vs PostgreSQL]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Choosing Cosmos DB or PostgreSQL|Khi nên dùng và khi nên chọn giải pháp khác]]

## Current Priorities

- Keep personal and project knowledge separate when the context is private or project-specific.
- Promote repeated ideas into shared concept pages.
- Capture project decisions and open questions early, even before a project is fully formed.
- Prefer small, linked pages over giant catch-all documents.

