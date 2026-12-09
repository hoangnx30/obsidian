# M6 Figma Design Inventory

## Source

- Figma file: [M6 - Financial Management](https://www.figma.com/design/uWdDPjSseMiSylRXae2jY8/M6---Financial-Management)
- File key: `uWdDPjSseMiSylRXae2jY8`
- Scan date: 2026-09-08
- Method: read-only Figma MCP structural scan, one page context per call

This inventory complements [[M6 Sovereign Operations Management]], [[M6 Project Workflows]], [[M6 Frontend Layout Contract]], and [[M6 Country and Reporting Flows]].

## Project MCP configuration

- The repository `.codex/config.toml` exposes Figma as a project-scoped remote MCP server at `https://mcp.figma.com/mcp`.
- Codex detects the server as enabled and requires one-time OAuth login with `codex mcp login figma`.
- The shared config contains no Figma token; authentication remains client-local.
- Scoped read verification2026-11-10: when this harness did not mount Figma tools, `codex app-server --stdio` reused the existing OAuth connection. Generated experimental protocol schemas documented `mcpServer/tool/call` and `mcpServer/resource/read`; a temporary thread supplied context without starting a model turn. No credential material or browser login was needed.
- That read retrieved context/screenshots/metadata for Reassessment nodes31598:285760/285780/286142. Ignore optional Code Connect setup prompts unless explicitly requested; no mappings were written. The bridge was closed afterward. This scoped read does not refresh the September full-file inventory below. See [[M6 FM Reassessment Revamp Ticket 1535931]].
- Follow-up node31624:489004 defines the document table's clean filename links and delete-only20px icon/blank action header. Its original FMA document-type examples do not replace approved Reassessment types. Read full context/screenshot on2026-11-10; static delete uses the matching existing Material Icons Outlined library asset.
- Follow-up31555:305707: full multi-country Inherent context/screenshot read2026-11-10. Reuse FMA country rowspan/config and shared-rating12px dynamic indicators, not sample country data or static rating SVG text. Sample final-row labels do not redefine canonical Entity/Project Specific source semantics.


## Coverage

- 42 pages scanned; 33 contain design nodes and 9 are empty organizational dividers.
- 592,056 descendant nodes across all pages.
- 936 top-level nodes.
- 204,807 component instances.
- 406 local components and 108 component sets.
- 122,999 text nodes.

This is a complete page-level structural inventory, not yet a semantic review of every screen, state, interaction, or prototype connection. Page names and node counts show scope and density; a deeper pass should analyze one workflow family at a time.

## Page Groups

### Project workflows

The file has dedicated pages for FM Team Nomination, Overview, Preliminary Assessment, FMA, FA, Cost Estimates, FM Setup, Use of Country Systems, FM Readiness Assessment, FM Action Plans, FM Reassessment, and PPR. These correspond broadly to [[M6 Project Workflows]] and [[M6 Country and Reporting Flows]].

### Supporting screens

Dedicated pages cover M3 Specific Area, Tasks, Notifications, Admin, OIC/AOB, Audit Trail, Document, and Not Required states.

### Work in progress and prototypes

The `Draft` page contains 62,215 nodes and 173 top-level items. Prototype pages cover Preliminary, FMA, FA, FM Action Plans, Covenants, APFS/AEFS, Reassessment, and Use of Country Systems.

### Design library

The `Library` page contains 23,363 nodes, 163 components, and 49 component sets. It is the largest concentration of reusable component definitions in the file and should be the starting point for design-system mapping against the Angular implementation described in [[M6 Frontend Layout Contract]].

## Largest Pages

| Page | Nodes | Top-level | Instances |
|---|---:|---:|---:|
| APFS / AEFS prototype | 100,375 | 68 | 34,743 |
| FMA prototype | 63,295 | 71 | 20,652 |
| Draft | 62,215 | 173 | 21,789 |
| Covenants prototype | 57,118 | 260 | 18,720 |
| FM Setup | 34,656 | 25 | 12,452 |
| Review Checklist | 33,143 | 22 | 13,841 |
| Financial Management Assessment | 26,029 | 5 | 8,303 |
| Library | 23,363 | 53 | 7,373 |
| FA prototype | 21,608 | 41 | 6,682 |
| FM Action Plans prototype | 20,048 | 21 | 7,123 |

## Component-definition Hotspots

| Page | Components | Component sets |
|---|---:|---:|
| Library | 163 | 49 |
| Review Checklist | 77 | 27 |
| FM Setup | 51 | 12 |
| FM Action Plans | 31 | 6 |
| APFS / AEFS prototype | 31 | 4 |

## Empty Organizational Pages

`HAND-OFF`, `PROJECT`, `OTHERS`, `WIP`, `PROTOTYPES`, and four separator pages contain no descendant nodes. They organize the page list rather than hold screens.

## Recommended Deep-scan Order

1. `Library` to extract reusable components, variants, variables, and naming conventions.
2. `FM Setup`, `FMA`, and `FA` because they are central workflow surfaces with substantial component reuse.
3. `APFS / AEFS`, `Covenants`, and `FM Action Plans` prototypes because they contain the densest state coverage.
4. `Use of Country Systems`, Reassessment, Tasks, Notifications, Admin, Audit Trail, and Document.
5. `Draft` and Archive last, separating active candidates from abandoned explorations.

## Follow-up Questions

- Which frames represent canonical production screens versus alternatives or historical states?
- Which prototype pages are approved, and what do the green/orange status markers mean?
- Which Library components map directly to Angular shared components?
- Which top-level frames are duplicates representing state variants, and which are separate user journeys?
- Which Figma variables and styles are authoritative for implementation tokens?

## Notification requirement scoped read — 2026-11-20

User explicitly requested Figma MCP rather than web/browser reading. Authenticated codex app-server MCP bridge read exact notification node34168:554767 and page34168:554649 with context, screenshot and metadata; no model turn, OAuth/config change, mapping or remote design write. Static URL403 was not used as design evidence; owned bridge/fallback tab were closed.

The New Notifications page has one frame: All/FYA/FYI tabs, All selected, visually off Unread toggle, Mark all as read and three generic rows. No sibling filter/read-state frame or executable read-transition connection was established. Notifications v2 component documentation distinguishes background clicks (no buttons) from button-only actions (with buttons); it does not settle read timing. Do not infer product defaults or retention from the static toggle appearance.

Source review and open requirements: [[M6 Notification Tabs and Read State Ticket 1558449]], linked to [[M6 Inactive Task Notifications Ticket 1526724]]. This scoped read does not refresh the whole-file September inventory.
