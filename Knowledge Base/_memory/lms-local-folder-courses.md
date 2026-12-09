---
name: lms-local-folder-courses
description: Dependency-free local LMS and actual CCAR-P folder quirks
type: project
modified: 2026-11-20T09:59:54.675Z
---

`/Users/hoangnguyen/personal/dosmt/lms` implements **Learn**, a dependency-free Node.js 22+ HTTP server with vanilla HTML/CSS/JS UI. Start with `npm start`; optional first argument imports a course folder. Bind only `127.0.0.1:3210`. Progress and catalog persist atomically in `.local-data/state.json` (override `LMS_DATA_DIR`); `PORT` changes the port. **Why:** user wanted a simple local Udemy-like workspace, no accounts/cloud/content uploads. **How to apply:** keep folder content read-only and in place; do not add framework/build dependencies without a concrete need. Astryx is visual reference only, not an installed dependency.

A course root contains naturally numbered immediate section folders. Videos, standalone HTML quizzes, PDFs and text are lesson rows; subtitles are matched to exact video stems (`_vi`, `.en_US`) and deduplicated by language with VTT priority. The supplied CCAR-P course has 17 sections, 111 videos, 17 HTML quizzes and 10 PDFs. Its Vietnamese VTT files include duplicate `WEBVTT` headers; normalize these and SRT timestamps when serving. The real MP4 uses browser-compatible H.264/AAC. **How to apply:** test with the real formats, do not assume all course items are videos or that VTT is already valid.

Course/lesson IDs derive from canonical folder path and relative file path; moves/renames change identity. Progress PATCH fields merge independently; only `visited:true` changes the last lesson so an old video's save cannot steal selection. Video ending marks completion; quiz scores/answers are not persisted. HTML runs sandboxed with inline scripts but without same-origin/network access. **How to apply:** preserve this isolation and validate Host/Origin plus allowlisted file paths/symlinks. Tests use native `node:test` with isolated temporary data directories.

The user requested English app content. All UI copy, accessibility labels, subtitle language names and server messages use English; original course titles, files and captions remain untouched. Previously saved generated labels are rendered in English without resetting or rewriting learning progress. **How to apply:** keep new app-facing strings in English, and never translate imported learning material as part of UI localization.
