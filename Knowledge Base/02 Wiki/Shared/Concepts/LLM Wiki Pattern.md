---
type: concept
status: seed
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/concept
  - llm-wiki
  - obsidian
---

# LLM Wiki Pattern

The LLM Wiki pattern is a way to build a personal or project knowledge base where an LLM incrementally maintains a persistent, interlinked Markdown wiki instead of rediscovering knowledge from raw files for every question.

## Core Idea

Raw sources are preserved as evidence. The LLM reads those sources and compiles their important claims, entities, concepts, contradictions, and syntheses into wiki pages. Future questions start from the wiki, not from an unstructured pile of documents.

## Architecture

1. Raw sources: immutable files, links, articles, PDFs, transcripts, notes, images, and other evidence.
2. Wiki: maintained Markdown pages for summaries, concepts, entities, comparisons, questions, and syntheses.
3. Schema: operating instructions that tell the LLM how to ingest, update, cite, link, and lint the wiki.

## Why It Matters

The value compounds because structure is maintained over time. Cross-references, contradictions, summaries, and evolving conclusions are captured once and then revised as new evidence arrives.

## Local Implementation

This vault implements the pattern under [[Knowledge Base/00 - Wiki Home|Knowledge Base]]:

- `01 Sources/` stores raw evidence and source tracking.
- `02 Wiki/Personal/` stores personal knowledge.
- `02 Wiki/Projects/` stores project knowledge.
- `02 Wiki/Shared/` stores reusable concepts, entities, questions, and syntheses.
- `00 System/` and `03 Workflows/` define the agent operating rules.

## Evidence

- Andrej Karpathy, `llm-wiki.md`, GitHub Gist, created 2026-04-04, accessed 2026-08-13: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## Related

- [[Knowledge Base/02 Wiki/Shared/Entities/Andrej Karpathy]]
- [[Knowledge Base/00 System/AGENTS|Agent Operating Guide]]
- [[Knowledge Base/03 Workflows/Ingest Workflow]]
- [[Knowledge Base/03 Workflows/Query Workflow]]
- [[Knowledge Base/03 Workflows/Lint Workflow]]
