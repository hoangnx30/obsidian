# AgentMemory — Persistent Memory for Coding Agents

## Purpose

[[AgentMemory]] is a local memory server for coding agents. It captures supported agent-session events, stores decisions and fixes, and lets agents search and recall that history across sessions and across different tools.

## What it provides

- Automatic capture through agent hooks/plugins, with secret scrubbing and offline replay.
- Keyword recall through BM25 without an API key.
- Optional semantic recall using local or remote embeddings.
- MCP and REST interfaces so multiple agents share one memory store.
- A local viewer to inspect, edit, export, forget, and replay memories.
- Project-scoped history, lessons, and session handoffs for continuity between agents.

## Operational shape

The default install runs locally, stores data outside the repository, exposes REST/MCP on port 3111 and a viewer on port 3113, and can connect agents with `agentmemory connect <agent>`. The default keyless mode does not require a cloud account or model API key; local embeddings are an explicit opt-in.

## Fit for M6

This complements the repository's Markdown/OpenWiki knowledge base: AgentMemory is optimized for searchable, session-level operational memory, while OpenWiki remains the curated, human-readable architecture and domain record. It should be evaluated carefully before enabling automatic capture because prompts, tool calls, and results may contain sensitive project information.

## Capability comparison

| Capability | AgentMemory | M6 Knowledge Base |
|---|---|---|
| Capture | Automatically captures supported agent activity | Maintainer must synthesize and write notes |
| Primary unit | Session, observation, lesson, handoff | Curated Markdown page and project index |
| Search | BM25, optional embeddings, structural graph search | Obsidian links and text/file search |
| Linking | Memory relationships/graph support | Explicit `[[WikiLinks]]` and index categories |
| Reliability | Useful recall, but raw observations may be noisy | Deliberately reviewed, source-backed record |
| Auditability | Replay captured sessions and inspect source events | Readable history plus append-only activity log |
| Best use | Fast continuity between agents and sessions | Stable architecture, domain decisions, and operational knowledge |

AgentMemory therefore cannot fully replace the M6 Knowledge Base by itself. A practical design is to use AgentMemory as the capture/recall layer and promote verified conclusions, decisions, and incident summaries into the curated M6 pages.

## Sources

- [AgentMemory repository](https://github.com/rohitg00/agentmemory)
- [AgentMemory README](https://raw.githubusercontent.com/rohitg00/agentmemory/main/README.md)
