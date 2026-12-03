---
description: User-facing docs after a clean validation — English README + guides with Mermaid, then zh-TW translations.
argument-hint: <slug>
---
User-facing documentation step for feature `$1`. Run this AFTER `/feat-validate $1` is clean.
The per-slug artifacts stay where they are, as the pipeline's record.

1. Read `docsDir` (default `docs`) and the optional `docsTest` from `.claude/factory/project.json`.
2. Write `userdocs $1` to `.claude/factory/.active`.
3. Use the **doc-writer** subagent for slug `$1`. It is done when its report lists every doc
   it wrote in both languages.
4. Docs test: when `docsTest` is set, run it from the repo root and paste its summary lines (the totals and any failing test names). A red result goes back to the doc-writer once, with the failing assertion; a second red stays in your report. With no `docsTest`, print `docs test: (none configured, skipped)`.
5. Docs criteria: for each `[D]` criterion in `story.md`, name the doc file and heading that meets it and change its `DEFERRED-TO-DOCS` row in `verification.md` to `PASS` with that evidence. A criterion the docs do not meet keeps its row and goes in your report.
6. Update `state.json` step to `docs`, then set it to `done`.
7. Remove `.claude/factory/.active` (re-enable normal editing). Tell the user the docs are
   written (list the files created), ready for their own review/commit. Suggest
   `/feat-distill $1` as the closing step, to bank this feature's verified lessons into
   MEMORY.md while the artifacts are fresh.
