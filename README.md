# Feature Factory template (Plan A: per-repo, version-controlled)

**Language 語言:** English · [繁體中文](docs/README_zh-TW.md)

A reusable, language-agnostic Claude Code pipeline. One template, copied into each repo;
behaviour is driven by a per-repo manifest (`.claude/factory/project.json`). Works for
full-stack, frontend-only, or backend-only projects.

## Learn more
- **[Training guide](https://littlenounou.github.io/factory-template/factory-training_en.html)** — one-page walkthrough of the design
  philosophy, the assembly line, and the core and advanced mechanisms (for onboarding).
- **[Cheatsheet](docs/factory-cheatsheet_en.md)** — one-screen quick reference: install,
  command flow, stuck-state table, non-negotiables (for daily use).

## Requirements
- Claude Code (CLI) **2.1.295 or later**. Agents / commands / hooks only take effect there.
  The hooks set `onFailure: "block"`: a hook that cannot run (script missing, `bash` not
  found) blocks the tool call instead of being skipped. The installer warns when it finds
  an older version.
- `bash` and `jq` available on PATH (hooks use them). On Windows, run Claude Code from
  Git Bash or WSL so the hooks execute; install `jq`. Without `jq`, hooks fail safe
  (allow) and print a notice — i.e. enforcement is skipped, nothing breaks. Under Git
  Bash the hooks accept Windows paths (`C:\repo\src\a.ts`, any drive-letter case) and the
  CRLF output of a native `jq.exe`; `.claude/.gitattributes` keeps the hook scripts LF
  when the repo is checked out with `core.autocrlf=true`.

## Install into a repo
```
# macOS / Linux
./install.sh /path/to/your/repo
# Windows PowerShell
./install.ps1 C:\path\to\your\repo
```
The installer copies `.claude/` into the repo and makes hooks executable. If the repo
already has a `CLAUDE.md`, it is NOT modified — the installer drops
`CLAUDE.factory-snippet.md` next to it for you to merge. If there is no `CLAUDE.md`, the
snippet is copied as a starter. Expected counts after install: 8 agents, 20 commands, 3 hooks.

Re-running the installer (to upgrade) refreshes the template's files and keeps the repo's own:
- `.claude/factory/MEMORY.md` is installed only when the repo has none, and never overwritten.
  If `artifactsDir` is not the default, it is not installed at all: memory lives in
  `<artifactsDir>/MEMORY.md`.
- `.claude/settings.json` is merged (`install.sh` uses `jq`): `hooks` comes from the
  template, every other key (`permissions`, `env`, …) is kept. If your `hooks` differed, the
  old file is saved as `.claude/settings.json.bak`; re-add any hooks of your own from it. If it
  cannot be merged (`jq` missing for `install.sh`, or the file is not valid JSON), it is backed
  up to the same `.bak` and replaced, with a warning.

`.claude/.gitattributes` belongs to the template and is overwritten on every install. It
only pins `*.sh` to LF; the repo's root `.gitattributes` is never touched.

## First-time setup in the repo (3 steps)
1. Merge `CLAUDE.factory-snippet.md` into your `CLAUDE.md`: add its two `@import` lines near
   the top (`CONVENTIONS.md` and `terminology-zh-tw.md`). That is the whole merge. Skip if you
   let it be the starter. Upgrading from before 2026-09-20: delete the old "### Feature
   Factory" block under "Project-Specific Rules" — its rules now live in `CONVENTIONS.md`.
   The four companion files under `.claude/factory/` are reached by pointer, never
   imported — leave them unlisted.
2. Open Claude Code in the repo and run `/feat-init` (detects stack or asks; writes
   `project.json` including `docsDir`; does NOT scaffold code).
3. Confirm the manifest. Two optional fields are never written for you: `baseBranch` is the
   branch `/feat-validate` diffs against (default: `develop` when it exists, else `main`);
   `docsTest` is a command, run from the repo root, that checks the user docs (for example
   the tests that pin their wording): `/feat-docs` runs it after the doc-writer and skips it
   when unset.

## Run a feature
```
# Optional, for an effort bigger than one feature — plan above the line first:
/feat-epic <epic> "what you want"  # chart the map: destination + decision tickets
/feat-epic <epic>       # resolve the next ticket; repeat until the map clears into
                        # paste-ready /feat-new lines (one per feature)

/feat-new <slug> "what you want"
/feat-research <slug>
/feat-grill <slug>      # round-by-round interview -> decisions.md (story is gated on it)
/feat-story <slug>      # review story.md, then:
/feat-spec <slug>       # review brief.md, then:
/feat-backend <slug>    # if backend enabled
/feat-frontend <slug>   # if frontend enabled
/feat-ship <slug>       # optional: converge verify→validate→fix under one /goal
/feat-verify <slug>
/feat-validate <slug>
/feat-fix <slug>        # only if findings; bounded by loopMaxRetries
/feat-unblock <slug>    # after `blocked`: human-authorized resume — resets the retry budget
/feat-docs <slug>       # after a clean validate: README + guides/examples (EN, then zh-TW)
/feat-distill <slug>    # closing step: bank verified lessons into MEMORY.md
/feat-status <slug>     # any time (a feature or an epic)

# Maintenance (outside the line — no slug, no state.json)
/feat-recomment [path]  # migrate legacy interleaved bilingual comments to block form
/feat-sweep [path]      # read-only sweep for shallow modules -> sweep-report.md
/feat-retro [session|slug]  # read-only retro on a session's environment -> retro-report.md
```
The design and the reason behind each mechanism (model routing, classifier-refusal
handling, memory layer, convergence loop included) are in `.claude/factory/CLAUDE-rationale.md`.

## What the agent loads, and what it reaches for

`CLAUDE.md` holds the behavioural contract and `@import`s two files, so those three are in
context on every turn — for the main session and again for every factory agent, since each
subagent reloads `CLAUDE.md` and its imports. `CONVENTIONS.md` therefore carries only what
crosses commands (the pipeline, its invariants, evidence & redaction, classifier refusals);
each command and agent file owns its own procedure. Four more files sit beside them and
are reached only when their branch fires:

| File | Reached when |
|---|---|
| `.claude/factory/EXPLORE-MODE.md` | exploratory work opens (`explore mode` / `spike` / POC) |
| `.claude/factory/PHASE-BOUNDARIES.md` | you are at a phase boundary deciding what to do with the context |
| `.claude/factory/WRITING-FOR-AGENTS.md` | anyone edits `CLAUDE.md` or a file under `.claude/` |
| `.claude/factory/CLAUDE-rationale.md` | a human is weighing whether a rule or mechanism still earns its place — the agent never reads this one |

`CLAUDE-rationale.md` is where each rule's and each mechanism's *why* lives. Read it before
changing one; edit it in the same PR when you do.

## Comments, documentation & TW terminology
`.claude/factory/terminology-zh-tw.md` (imported by `CLAUDE.md`) is the single source of truth for:
- **Bilingual comments** — the complete English block first, one empty comment line as a separator,
  then the complete Traditional Chinese (Taiwan) block. Never alternate line by line.
- **Document language policy** — pipeline artifacts under `.claude/factory/<slug>/` are English only;
  user-facing docs (`README.md` + everything under `docsDir`) are English first, then a `_zh-TW`
  translation, each with a language-switch link at the top.
- **TW term dictionary** — Taiwan mainstream terms only (no Mainland China variants).

Code written before the block rule can be migrated in place with
`/feat-recomment [path]`, which drives `.claude/factory/comment-migrate.py`: a deterministic
script that only REORDERS existing comment lines and whole paragraphs, splitting a line that
holds both languages at its sentence boundary into two (it never translates or rewords), and
leaves anything ambiguous for a human, listed in `comment-migration-report.md`. It never
changes code: before writing a file it checks that the code is unchanged, the same comment
lines are present, and every comment still sits above the same code (every language); for
Python, C#, Java, JavaScript and TypeScript a tokenizer or lexer also checks that code and
string literals are unchanged (Python docstrings excepted). A file that fails a check is not
written and goes to the report for a human. The command shows the full diff (`--diff`) and
waits for the human to read it before anything is applied. `--check` exits non-zero while
any block still needs migration or review, for use as a CI guard. Regression fixtures live in
`tests/comment-migrate/` (template repo only; not installed).

`/feat-docs` (the **doc-writer** agent) produces those user-facing docs with **Mermaid** diagrams
(flowchart / sequence / Gantt / mindmap / class / state). It does NOT move or archive the per-slug
artifacts — they stay in place as the pipeline's record.

This template does not auto-commit or open PRs by design. For the PR body, the `pr` skill
from [mattpocock/skills](https://github.com/mattpocock/skills) (Claude Code plugin
`mattpocock-skills`) works beside the line: a summary visual, before/after evidence, and a
merge-danger call. It is not part of the factory and needs no factory changes. The
validator already writes a **Merge danger** section (one-way or two-way door, blast
radius) at the end of `validation.md`, ready to carry into that PR body.

## Template repo checks
These guard the template itself and are not installed. `bash tests/run-all.sh` runs every
check and exits 1 if any fails; CI (`.github/workflows/template-checks.yml`) runs the same
script on each pull request and push to `develop` or `main`. Requires Python 3 (standard
library only), `bash` and `jq`.
- **Cross-references** (`tests/check-refs.py`; the reference forms are listed at its top):
  every section a doc names exists in the named file; links, anchors, `@import`s and
  backticked repo paths exist; each English doc and its zh-TW translation keep the same
  structure. `CHANGES.md` is skipped. `--root DIR` checks another tree, such as an old commit.
- **Regression fixtures** for `comment-migrate.py` (`tests/comment-migrate/`).
- **Syntax** of every `.sh` (`bash -n`) and `.py` file.
- **`install.sh` smoke test** (`tests/install-smoke.sh`): fresh install and reinstall into a
  scratch repo, the executable bits, and the counts both installers expect.
- **Hooks smoke test** (`tests/hooks-smoke.sh`): the same `scope-track.sh`,
  `protect-secrets.sh` and `quality-gate.sh` cases run natively and in a simulated Git Bash
  (backslash paths, CRLF `jq` output), plus a `core.autocrlf=true` checkout of an installed
  repo that must keep the hook scripts LF.

Fix a false positive in the doc or in the checker.
