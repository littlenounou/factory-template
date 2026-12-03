# v1.2.0 (2026-12-03)

Minor release. The dated entries between this heading and `# v1.1.2` are part of it.
No breaking changes: reinstall over v1.1.2 with the installer (it keeps the repo's
`MEMORY.md` and the non-`hooks` keys of `settings.json`).

## What's new
Three batches from eight `/feat-retro` reports of two production repos (#72, #73, #74).
- **Fewer repeated runs** (#72): under `all`, `quality-gate.sh` runs a shared command once;
  the validator receives the change set and diff from the orchestrator instead of
  searching for it; `MEMORY.md` is read whole only by the steps that need it, and the
  distiller edits it in place. The optional `project.json` field `baseBranch` names the
  diff base.
- **`/feat-ship` converges on every story** (#73): acceptance criteria are tagged `[T]`
  (automated test, the default), `[M]` (human-run) or `[D]` (docs-owned).
  `verification.md` records `PENDING-HUMAN` and `DEFERRED-TO-DOCS` for the last two, and
  the goal accepts them; only the approved story's tag assigns them. `/feat-docs` runs the
  optional `docsTest` command and closes the `[D]` rows. `/feat-ship` waits for
  `Goal set:` before it starts.
- **Edits go through the scope hook** (#74): builders and the test-verifier change repo
  files with Edit and Write, and list any bulk Bash transform in their report.

## Upgrade notes
- Stories written before this release have untagged criteria; the verifier reads each as
  `[T]`, so nothing changes for them.
- Optional `project.json` fields: `baseBranch` (default: `develop`, else `main`) and
  `docsTest` (a command run from the repo root that checks the user docs; unset skips it).
- A repo that lists one command for both tracks now sees the second run skipped.
- Known limit: `/feat-ship <slug> <note>` can mis-read the slug. The run asks which feature
  when `$1` has no folder.

## Requirements
Unchanged: Claude Code 2.1.295 or later; `bash` and `jq` on PATH.

# Retro batch 3: builders and verifier use Edit/Write for repo files (2026-12-03)

Issue #74

Last of three batches from the same eight `/feat-retro` reports (#72, #73, #74).

## Modified
- `.claude/agents/backend-builder.md`, `frontend-builder.md`, `test-verifier.md`: one line
  stating that repo files change through Edit and Write, Bash runs builds, tests and git,
  and a mechanical bulk transform may use Bash and is listed in the report.
- `.claude/factory/CLAUDE-rationale.md`: the reasoning.

## Decisions (grilled with the maintainer)
- **Wording, not a tool-list change.** The agents need `Bash`, and the scope hook only sees
  `Edit` and `Write`; the line steers routine edits to the tools the hook checks.
- Bulk transforms stay allowed and are reported, so the human can see them.

## Upgrade notes
- None. Copy the three agent files.

## Verified
- `bash tests/run-all.sh` passes on the branch.

# Retro batch 2: /feat-ship converges on human-run and docs-owned criteria, /feat-docs runs the docs test (2026-12-03)

Issue #73

Second of three batches from the same eight `/feat-retro` reports (#72, #73, #74). Five of
them recorded `/feat-ship` stalling or being refused on a story that has a criterion no
agent can run, or one the docs step owns; several recorded a docs test going red unseen.

## Modified
- `.claude/agents/story-writer.md`: each acceptance criterion is tagged `[T]` (automated
  test, the default), `[M]` (human-run check) or `[D]` (part of the user-facing docs).
  `feat-story.md` asks the human to check the tags at the ⏸ gate.
- `.claude/agents/test-verifier.md`, `.claude/commands/feat-verify.md`: `verification.md`
  records `PASS` or `FAIL` for `[T]` criteria, `PENDING-HUMAN` for `[M]` and
  `DEFERRED-TO-DOCS` for `[D]`. Only the story's tag assigns those two states.
- `.claude/agents/validator.md`: those two rows are open by design and reported under ❓;
  either state on a `[T]` criterion is a 🟠 finding.
- `.claude/commands/feat-ship.md`: goal condition (1) accepts `PENDING-HUMAN` and
  `DEFERRED-TO-DOCS` as story.md tags them, with no `FAIL`. Step 2 starts only after the
  transcript shows `Goal set:`. Words after the slug are a note; a `$1` with no folder makes
  the run ask which feature. The close-out lists the `PENDING-HUMAN` criteria.
- `.claude/commands/feat-docs.md`: after the doc-writer, the orchestrator runs `docsTest`
  (a red result goes back to the doc-writer once) and closes the `[D]` rows in
  `verification.md` with evidence.
- `README.md`, `docs/README_zh-TW.md`, both training pages, both cheatsheets and
  `CLAUDE-rationale.md` describe the tags, the goal and the docs step.

## Added
- Optional `project.json` field `docsTest`: a command run from the repo root that checks the
  user docs. Unset means `/feat-docs` prints `docs test: (none configured, skipped)`.
  `/feat-init` does not write it and `project.example.json` is unchanged.

## Decisions (grilled with the maintainer)
- **Only the approved story assigns `PENDING-HUMAN` and `DEFERRED-TO-DOCS`.** A builder or
  verifier cannot close the goal by relabelling a criterion.
- **`docsTest` is a new optional field.** The track's full test command was rejected as too
  slow, and doing nothing leaves docs tests red until the next gate.
- **The vocabulary lands together** with the goal condition, so the story, the verification
  record and the goal agree.
- Not changed: the doc-writer keeps its toolset (no shell). Whether the slug expansion bug
  seen in one report comes from the command parser is unconfirmed; the note rule and the
  missing-folder check handle it either way.

## Upgrade notes
- Stories written before this change have untagged criteria; the verifier reads an untagged
  criterion as `[T]`, so nothing changes for them.
- A repo with docs tests sets `"docsTest": "<command>"` in `project.json`.

## Verified
- `bash tests/run-all.sh` passes on the branch, including the EN/zh-TW structure check.

# Retro batch 1: one gate run per shared command, narrower MEMORY reads, validator sees the diff (2026-12-03)

Issue #72

Eight `/feat-retro` reports from two production repos (a C#/MSBuild repo and a
TypeScript/vitest repo) kept finding the same four costs, and none of the earlier reports'
candidates had been applied. This is the first of three batches (#72, #73, #74).

## Modified
- `.claude/hooks/quality-gate.sh`: under `all`, a phase and command pair that an earlier
  track already ran is not run again; the gate prints `(same command as an earlier track,
  not run again)`. Matching is on the exact command string; no bash 4 features are used.
- `.claude/commands/feat-validate.md`: the orchestrator pastes `git status --short` and
  `git diff --stat <base>` into the validator's prompt (a re-validation adds the diff of
  the files the previous report cited, when it is under about 500 lines). `<base>` is the
  merge-base with `baseBranch` from `project.json`, else `develop`, else `main`, else
  `HEAD`. `.claude/agents/validator.md` says what it receives. The validator stays
  shell-free.
- `.claude/factory/CONVENTIONS.md`: the `MEMORY.md` invariant names its readers
  (`/feat-research`, the validator, `/feat-grill`, `/feat-epic`, `/feat-sweep`, the
  distiller); every other step takes its lessons from `research.md`'s Prior knowledge.
  `feat-research.md` reads the file in one Read call of its own; `validator.md` finds its
  two sections by heading and reads only those line ranges.
- `.claude/agents/memory-distiller.md`, `spec-writer.md`, `story-writer.md`: `Edit` added
  to `tools`. The distiller changes `MEMORY.md` with in-place edits and rewrites it whole
  only to restructure.
- `README.md`, `docs/README_zh-TW.md`, `docs/factory-training_en.html`,
  `docs/factory-training_zh-TW.html`: the optional `baseBranch` field, the validate stage,
  the hooks row and the memory-layer row. `CLAUDE-rationale.md`: why, in "Routing,
  refusals, memory and convergence".

## Added
- `tests/hooks-smoke.sh`: a case where two enabled tracks share a typecheck command; the
  gate runs it once and still runs the test command that differs (native and simulated
  Git Bash). The case fails against the old `quality-gate.sh`.

## Decisions (grilled with the maintainer)
- **The validator keeps its read-only tools.** Independence is the point; the orchestrator
  supplies the diff instead of giving the validator a shell.
- **`MEMORY.md` is not split by subsystem** in this change; only the read rules change.
- **`baseBranch` is optional.** Absent means auto-detect; `/feat-init` does not write it.

## Upgrade notes
- Reinstall with the installer. `project.json` needs no change; a repo whose base branch
  is neither `develop` nor `main` adds `"baseBranch": "<name>"`.
- A repo that lists the same command for both tracks now sees the second run skipped. A
  repo whose tracks differ only slightly (for example a test command that also covers the
  other track's project) still runs both; fix those in `project.json`.

## Verified
- `bash tests/run-all.sh` passes on the branch, including the EN/zh-TW structure check.

# v1.1.2 (2026-11-19)

Patch release. The dated entries between this heading and `# v1.1.1` are part of it.
No breaking changes: reinstall over v1.1.1 with the installer (it keeps the repo's
`MEMORY.md` and the non-`hooks` keys of `settings.json`).

## What's new
- **Windows hooks** (#68): `scope-track.sh`, `protect-secrets.sh` and `quality-gate.sh`
  work under Git Bash: backslash paths and drive-letter case are handled, CRLF output from
  a native `jq.exe` is stripped, and the installed `.claude/.gitattributes` keeps the hook
  scripts LF under `core.autocrlf=true`. Linux and macOS behaviour is unchanged;
  `tests/hooks-smoke.sh` runs every case natively and in a simulated Git Bash.
- **Root `.gitattributes`** (#68): the template repo adopts the team standard, adjusted
  (`*.sln` and VBA exports CRLF, `*.csv -text`, more binaries, bilingual comments).
  Template repo only; it is not installed.
- **TW terminology** (#66): 36 more terms in `terminology-zh-tw.md` section 3.

## Upgrade notes
- Windows: refresh an older clone of the template before reinstalling (it may hold CRLF
  hook scripts), and in a target repo already checked out with CRLF hooks, commit
  `.claude/.gitattributes`, run `git add --renormalize .claude/hooks`, then check the hooks
  out again. Details under the Windows hooks entry below.
- `.claude/.gitattributes` is new and template-owned: it is overwritten on every install.
  The repo's root `.gitattributes` is never touched.

## Requirements
Unchanged: Claude Code 2.1.295 or later; `bash` and `jq` on PATH.

# Windows hooks: backslash paths, CRLF jq output, CRLF checkouts (2026-11-19)

Issue #68

On Windows, `scope-track.sh` and `protect-secrets.sh` mis-handled three things, and
`quality-gate.sh` one of them. Reproduced with a simulated Git Bash; Linux and macOS
behaviour is unchanged (the new test runs every case natively too).

## Fixed
- **Backslash paths and drive-letter case** (`scope-track.sh`): Claude passes
  `C:\x\repo\src\a.ts` while git reports `C:/x/repo`, so no repo-relative path was found.
  With a step active every write was blocked, artifacts included; with none,
  `protectedDirs` were never enforced. Under Git Bash, MSYS2 or Cygwin (`uname -s`) paths
  are now compared with `/` separators, `/c/` and `/cygdrive/c/` read as `c:/`, and case
  ignored. Elsewhere the comparison stays exact and case-sensitive.
- **Backslash secret paths** (`protect-secrets.sh`): `SECRET_RE` accepts `/` or `\` before
  a file name, so `C:\repo\.env` and `config\secrets.json` are blocked.
- **CRLF from native `jq.exe`** (all three hooks): every `jq -r` value had a trailing `\r`.
  `scope-track.sh` blocked everything, `protect-secrets.sh` allowed `Write .env` and
  `git add .env`, and `quality-gate.sh` skipped every track and passed. Each `jq -r` now
  goes through `tr -d '\r'`; `scope-track.sh` strips it from `.active` too.
- **CRLF checkouts**: with Git for Windows' default `core.autocrlf=true` the hook scripts
  were checked out CRLF, bash failed on `set -o pipefail\r`, and `onFailure: "block"`
  blocked every Edit, Write and Bash call. A root `.gitattributes` and an installed
  `.claude/.gitattributes` keep `*.sh` LF.

## Root `.gitattributes`
The template repo adopts the team's standard root `.gitattributes` (`* text=auto eol=lf`,
per-extension LF, binaries marked), reviewed and adjusted first:
- `*.sln` moves to the CRLF exceptions: Visual Studio writes CRLF on every save.
- `*.bas`, `*.cls`, `*.frm` (VBA exports) are CRLF: the VBE import expects it.
- `*.csv` is `-text`: line-ending conversion also rewrites line breaks inside quoted
  fields, i.e. the data. `eol=lf`, `eol=crlf` and `text=auto` all convert; only `-text`
  keeps the bytes.
- More binaries: `*.xlsm`, `*.xlsb`, `*.xltm`, `*.xlam`, `*.frx`, `*.accdb`, `*.mdb`,
  `*.pdb`, `*.snk`, `*.jks`, `*.keystore`.

`git add --renormalize .` changes no tracked file. The fixture override in
`tests/comment-migrate/cases/.gitattributes` (`-text`) still wins for the CRLF cases. The
installed `.claude/.gitattributes` stays one line (`*.sh text eol=lf`): a subdirectory file
overrides the target repo's own root rules, so it only pins what bash needs.

## Added
- `tests/hooks-smoke.sh`, run by `tests/run-all.sh`.
- `.gitattributes` (the team standard, adjusted as above), `.claude/.gitattributes`.

## Modified
- `.claude/hooks/scope-track.sh`, `.claude/hooks/protect-secrets.sh`,
  `.claude/hooks/quality-gate.sh`.
- `README.md`, `docs/README_zh-TW.md`: Windows requirement note, hooks smoke test, and a
  note that the installed `.claude/.gitattributes` is template-owned and overwritten.

## Upgrade notes
- Refresh the template checkout first: an older Windows clone may hold CRLF scripts, and
  the installers copy files as they are. Delete its `.claude/hooks/*.sh` and run
  `git checkout -- .claude/hooks` (or clone again), then reinstall.
- In a target repo already checked out with CRLF hooks: commit `.claude/.gitattributes`,
  run `git add --renormalize .claude/hooks`, delete the three `.sh` files and run
  `git checkout -- .claude/hooks`.

# TW terminology: 36 more dictionary terms (2026-11-17)

Issue #66

`.claude/factory/terminology-zh-tw.md` section 3 gains 36 Taiwan terms: the three senses
of Fixture (測試資料 / 共用測試環境 / 治具), Excel terms (活頁簿, 儲存格, 列, 欄, …),
file and system terms (資料夾, 副檔名, 處理序, 控制代碼, …), UI terms (訊息方塊,
對話方塊, 控制項, …) and build / version-control terms (建置, 原始碼, 提交, 版本控制, …).
Existing entries are unchanged. Reinstall to pick it up; nothing else changes.

# v1.1.1 (2026-11-17)

Patch release. The dated entries between this heading and `# v1.1.0` are part of it.
No breaking changes: reinstall over v1.1.0 with the installer (it keeps the repo's
`MEMORY.md` and the non-`hooks` keys of `settings.json`).

## What's new
- **Pocock v1.3.2 sync** (#62): grill questions are worded so that "yes" accepts the
  recommended answer; the validator checks Conventions (and exempts smells) against a
  standards list, root `CLAUDE.md` plus the repo's `CODING_STANDARDS.md` /
  `CONTRIBUTING.md` and other coding-standards files, with root `CLAUDE.md` winning a
  conflict; snippet Rule 6 asks for a forced red to be diffed against a pristine copy.
- **Template repo CI** (#59): `bash tests/run-all.sh` and a required `checks` job guard
  this repo against silently removed content. Template repo only; nothing new is
  installed.

## Upgrade notes
- Add the Rule 6 sentence to your merged `CLAUDE.md` by hand: the installer never edits
  an existing `CLAUDE.md`.

## Requirements
Unchanged: Claude Code 2.1.295 or later; `bash` and `jq` on PATH.

# Pocock v1.3.2 sync: grill "yes" rule, validator standards list, proven forced red (2026-11-13)

Issue #62

Pocock baseline: mattpocock/skills v1.3.2

Upstream mattpocock/skills v1.3.1 → v1.3.2 (tag 2026-10-29) is a patch release with no
breaking changes, renames or removals. Three of its changes apply to the factory.

## Decisions (grilled with the maintainer)
- **"Yes" accepts the recommendation** (`grilling`): each grill question is worded so that
  a bare "yes" takes the recommended answer. `/feat-epic` inherits it through its pointer
  to the grill round shape.
- **Validator standards list** (`code-review`): the validator searches the repo for every
  file that documents how code should be written and checks Conventions against all of
  them. `CODING_STANDARDS.md` and `CONTRIBUTING.md` are on the list whenever they exist.
  Root `CLAUDE.md` wins a conflict. `tools:` is unchanged.
- **Smells guardrail follows the list**: a convention documented on the standards list
  overrides the smells baseline. With the old wording (root `CLAUDE.md` only), Conventions
  and Code smells could rule differently on the same line. The 🟠/⚪ guardrail is unchanged.
- **Forced red is proven** (`diagnosing-bugs`): one sentence in Rule 6 of the snippet, not
  in `test-verifier.md`. Bug reproduction is done by builders and the main session, and
  the test-verifier is hook-limited to test directories.
- **Training pages only**: the EN and zh-TW training pages describe the grill round, so
  they gain the "yes" half-sentence. The cheatsheets do not describe the question shape
  and stay as they are.
- Not taken: "start each subagent in a fresh context window" (Explore and the factory
  agents already do; recorded in `CLAUDE-rationale.md` so the next sync does not reopen
  it); the changes to chief-of-staff, teach, handoff, implement, to-tickets, wayfinder,
  the tracker templates, setup-matt-pocock-skills and wizard; the upstream README's
  install wording (the plugin name `mattpocock-skills` is unchanged).

## Modified
- `.claude/commands/feat-grill.md`: step 3, one sentence after the question shape.
- `.claude/agents/validator.md`: a standards-list paragraph after Inputs; **Conventions**
  and the first smells guardrail point at the list.
- `CLAUDE.factory-snippet.md`: Rule 6 gains the forced-red sentence.
- `.claude/factory/CLAUDE-rationale.md`: Rule 6 reason; "Pocock provenance" v1.3.2 entry.
- `docs/factory-training_en.html`, `docs/factory-training_zh-TW.html`: the `/feat-grill`
  stage.

## Upgrade note
A repo that copied the snippet into its own `CLAUDE.md` adds the Rule 6 sentence by hand;
the installer does not rewrite an existing `CLAUDE.md`.

## Verified
- `bash tests/run-all.sh` passes on the branch, including the EN/zh-TW structure check.

# CI: template repo checks catch silently removed content (2026-11-07)

Issue #59. cd510f7 silently undid unrelated content twice (#53: the comment-migrate
fixes; #55: the model-routing notes, leaving both cheatsheets pointing at the deleted
CONVENTIONS "Known issues") and dropped `install.sh`'s executable bit; no check failed,
because the repo had no CI. Template repo only: nothing new is installed.

## Decisions (grilled with the maintainer)
- **Scope**: doc cross-references, the comment-migrate fixtures, `bash -n` / Python
  compile, an `install.sh` smoke test. shellcheck and a pwsh parse of `install.ps1`
  deferred (neither runs in the local build environment).
- **Cross-reference**: a named section must be a heading or bold label of the named file
  (prefix match; bare stems like `CONVENTIONS` resolve); links, anchors, `@import`s and
  backticked repo paths must exist; EN/zh-TW pairs must keep the same structure.
  `CHANGES.md` is not checked.
- **Python 3 standard library and bash**, no new dependency; one CI action
  (`actions/checkout`).
- **Triggers**: PRs into and pushes to `develop` and `main`, plus manual runs. Every check
  runs; any failure fails the job. Making it a required check is the maintainer's setting.
- **No ignore marker**: a false positive is fixed in the doc or the checker.
- **Recorded in the README only**, not in `CLAUDE-rationale.md` or the cheatsheets, which
  target repos receive without this CI.

## Added
- `tests/run-all.sh`: the single entry for CI and local runs.
- `tests/check-refs.py` with 15 synthetic self-test cases in `tests/check-refs/cases/`
  (one clean tree, one broken tree per reference form).
- `tests/install-smoke.sh`: fresh install and reinstall into a scratch repo, executable
  bits, and the counts both installers expect.
- `.github/workflows/template-checks.yml`.
- README (EN/zh-TW): "Template repo checks".

## Verified
- `bash tests/run-all.sh` passes on the branch.
- Renaming the "Routing overrides" label fails on both cheatsheets; restoring it passes.
- Clearing `install.sh`'s executable bit fails the smoke test; restoring it passes.
- The cd510f7 tree: `check-refs.py --root` reports the cheatsheets' `CONVENTIONS "Known
  issues"` (EN and zh-TW); the fixtures pass 5 of 20 against its `comment-migrate.py`.

# v1.1.0 (2026-11-05)

Second release. The dated entries between this heading and `# v1.0.0` are part of it.
No breaking changes: reinstall over v1.0.0 with the installer (it keeps the repo's
`MEMORY.md` and the non-`hooks` keys of `settings.json`).

## What's new
- **`/feat-retro [session|slug]`** (#44): read-only retrospective on a session transcript;
  writes `retro-report.md` with ranked fixes to the agent's environment. 20 commands now.
- **Validator Merge danger** (#44): every `validation.md` rates the door (one-way or
  two-way) and the blast radius.

## Fixes
- **`comment-migrate.py` / `/feat-recomment`** (#49, #50, #53): a mixed-language line is
  split onto its own line; files keep their line endings; the script verifies before
  writing that only comment lines moved (tokenize/ast for Python, a built-in lexer for
  C#, Java, JS and TS); the 2026-09-16 fixes lost in cd510f7 are restored and locked by
  regression fixtures in `tests/comment-migrate/` (not installed); the command shows the
  full diff for review before applying.
- **Model routing notes** (#55): restored as current facts in `CLAUDE-rationale.md`
  ("Routing overrides"); the cheatsheets' dangling reference is fixed. No env pin.

## Docs
- `CLAUDE.md` snippet: rules Claude 5.x follows by default pruned (#40).
- Training guides served by GitHub Pages (#42).
- Decision recorded: no parallel builds for `/feat-epic` features (#46).

## Upgrade notes
- An `env.CLAUDE_CODE_SUBAGENT_MODEL` left in `.claude/settings.json` by a 2026-07 to
  2026-09 install can stay or go: the agents' frontmatter outranks it.
- Delete the `[2026-07-09 template]` and `[2026-07-17 template]` lines from `MEMORY.md`
  General rules if present.
- Review the snippet changes (#40) against your merged `CLAUDE.md` by hand: the installer
  never edits an existing `CLAUDE.md`.

## Requirements
Unchanged: Claude Code 2.1.295 or later; `bash` and `jq` on PATH.

# Fix: model-routing notes restored as current facts; env pin not restored (2026-11-05)

Issue #55. cd510f7 ("Redact secrets in pasted evidence", 2026-09-19) silently undid
5befcc3 (2026-07-17): the `.claude/settings.json` env pin `CLAUDE_CODE_SUBAGENT_MODEL`,
the CONVENTIONS "Known issues (model routing)" section, two MEMORY.md General rules, the
README install note and the training-page `/usage` row. Both cheatsheets kept pointing at
the missing section. Routing kept working: since Claude Code v2.1.251 an agent's
frontmatter `model:` outranks the env variable.

## Decisions (grilled with the maintainer)
- **No env pin**, reversing the issue body (premise check in the #55 comments): it would
  reach no factory agent, and it cannot stop `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`. Agents
  stay on the frontmatter alias `sonnet`, so no version needs bumping.
- **Facts go to `CLAUDE-rationale.md`**, not CONVENTIONS: no agent needs them on a run.
- **The per-call `model` parameter** is recorded, not guarded, until a run shows it.
- **Provider**: the team uses the Anthropic API and Claude plans, so the cloud alias
  mapping gets one line.
- **Installers unchanged** (`env` stays the repo's key); **no MEMORY.md seed rules**;
  **no README install note**; 5befcc3's pricing, tokenizer and safeguard notes dropped.

## Modified
- **CLAUDE-rationale.md**: Model routing gains "Routing overrides".
- **Cheatsheets (EN/zh-TW)**: the `/usage` row points to "Routing overrides".
- **Training pages (EN/zh-TW)**: the same row is back in the troubleshooting table.

## Verified
- `install.sh` into a scratch repo whose `settings.json` held
  `env.CLAUDE_CODE_SUBAGENT_MODEL` and `permissions`: both kept, hooks added.
- `install.ps1` by reading only (no PowerShell in the build environment): the merge
  replaces `hooks` and adds missing template keys; the template has no `env`.
- No file references `CONVENTIONS "Known issues"` any more.

## Upgrade notes for installed repos
- An `env.CLAUDE_CODE_SUBAGENT_MODEL` in `.claude/settings.json` (installs from 2026-07
  to 2026-09) can stay or go: the frontmatter outranks it.
- Delete the `[2026-07-09 template]` and `[2026-07-17 template]` lines from `MEMORY.md`
  General rules if present: they describe the pre-v2.1.251 order.

# Fix: comment-migrate.py regression restored and locked by fixtures (2026-11-05)

A field report from `/feat-recomment` on a Python repo found 9 bad changes and 37 false
alarms: the same failures the 2026-09-16 fixes (55f2256) had removed. Cause: cd510f7
("Redact secrets in pasted evidence", 2026-09-19) restored `comment-migrate.py` and
`feat-recomment.md` byte for byte to their 2026-08 versions, and nothing re-ran the cases,
so PR #51 was built on the regressed script. The Watchlist entry recording the bug in that
repo had also been pruned, so no reminder was left.

## Decisions (grilled with the maintainer)
- **Restore 55f2256, keep #50/#51.** The restored logic is the base; line-ending handling,
  byte writes, mixed-line splitting and the C#/Java/JS/TS lexer check are carried over.
- **Permanent regression fixtures** in `tests/comment-migrate/` (not installed by
  install.sh). Synthetic: they reproduce the field-report shapes with unrelated text. No
  file supplied for checking (the report's source files, before/after versions) is ever
  committed; those are verified outside the repo.
- **A blank line inside a sentence is reported, never removed.** Moving whole lines is
  safe; deleting a blank line merges two paragraphs when the guess is wrong.
- **Paragraph-level reorder only for single-language paragraphs that alternate in pairs**
  (EN, ZH, EN, ZH). Anything else goes to review. A paragraph holding an English run then
  a Chinese run (the short form, or text a stray blank cut loose) counts as two parts; a
  separator is inserted between them only when the whole block reorders.
- **No temporary `--apply` gate.** The fix and its fixtures land together; the command
  now always shows the full diff and waits for the human to read it.

## Fixed (comment-migrate.py)
- Restored from 55f2256: tokenize/ast scanning for Python (a lone closing `"""` no longer
  opens a fake docstring that swallows code: 5 of the 9 bad changes and most false
  alarms); continuation-aware classification with CJK punctuation counted as Chinese (the
  other 4); multi-line English followed directly by Chinese is flagged, so `--check`
  reports it again.
- The safety check now pins each comment to the code below it: a comment cannot move past
  an `assert` unnoticed (the old check compared comment multisets only).
- Commented-out-code and mixed-language checks ignore identifiers, `code spans` and quoted
  messages; in Python a line must also parse as code and not read as prose.
- The script never scans itself (its docstring shows interleaved comments on purpose,
  which kept `--check` red in every installed repo).

## Added
- Paragraph-level reorder: EN₁ / ZH₁ / EN₂ / ZH₂ becomes EN₁ / EN₂ / separator / ZH₁ / ZH₂;
  line order inside one language never changes.
- Mid-sentence blank line detection (report only).
- `--diff FILE`: the exact patch, in `git apply` form, for review before `--apply`.
- `tests/comment-migrate/run.py`: 19 cases plus 5 direct checks of the safety net. Each
  case checks the rewrite, idempotence, the `--check` exit code, the review count and the
  report. Run it before merging any change to `comment-migrate.py`.

## Modified
- **feat-recomment.md**: dry run writes the diff; a REVIEW step shows the whole diff and
  checks each hunk; apply is done when `git apply -R --check` passes on the reviewed diff;
  the full list of review reasons (lost in cd510f7) is back, plus the two new ones.
- **README.md / README_zh-TW.md / cheatsheets / training pages**: diff review, new
  guarantees and refusal reasons.

## Verified
- Fixtures: 24/24 (develop at bd2c338: 6/20; 55f2256: 12/22).
- Stress runs with a Chinese line injected after every comment line: 154 CPython stdlib
  files (135 rewritten, 2,278 blocks) and 171 npm JS files (166 rewritten): no code, AST
  or comment-line change, and a second run changes nothing. The JS run's 2 unwritten files
  hold `//` lines inside template literals, stopped by the lexer check as designed. The
  stress runs found two bugs, both fixed here: the paragraph reorder needed a second run
  (passes now repeat until stable), and it dropped a rule line (`+===+`) between paragraphs
  (now sent to review; the safety check had already refused the write).
- On the 8 real files from the report (kept out of the repo): the 9 bad changes are gone,
  false alarms drop from 15 to 0, one missed EN/ZH/EN/ZH module docstring is migrated, and
  69 mid-sentence blank lines are reported. The four hand-fixed docstrings from the
  report: #3 and #4 become the hand-fixed versions exactly; #1 and #2 do too, except that
  their stray blank line is kept and reported. All four hand-fixed versions produce 0
  changes.
- The documented workflow end to end in a scratch repo (LF, CRLF, no trailing newline):
  `git apply -R --check` on the reviewed diff passes after `--apply`.

## Follow-ups
- In the affected repo: restore the Watchlist entry as `check pending` until it re-runs
  `/feat-recomment` with this version.

---

# Fix: comment-migrate.py verifies before writing that no code changed (2026-10-20)

Issue #50 · PR #51

`README.md` promised a pre-write check that `comment-migrate.py` never had, and the script
could change code: `--` lines in a Python SQL string and `//` lines in a TS template literal
were reordered as comments, U+2028 inside a string split a code line in two, and on Windows
text-mode writes turned CRLF into `\r\r\n`.

## Decisions (grilled with the maintainer)
- **Two verification layers, run in dry run and `--apply` alike** so dry-run counts are what
  apply writes. Layer 1 (every language): with comment regions taken out, every other line
  is byte-identical; inside them lines only move, gain a separator, or are split (#48).
  Layer 2: comments may move, code and string literals may not (Python docstrings excepted).
- **Layer 2 languages**: Python via `tokenize` + `ast`; C#, Java, JS and TS via one built-in
  lexer, no external tools (Roslyn and JavaParser would need SDKs and downloads). It follows
  C# verbatim/interpolated/raw strings, Java text blocks, template literals with nested
  `${}` and regex literals; anything it cannot follow to the end fails verification.
- **Other languages** are written on layer 1 alone and listed in the report. JSX and TSX are
  in this group: their text and closing tags are not lexable without a JSX-aware lexer.
- **A failed file is not written**; it goes to "Needs human review" with the reason, the
  rest of the run continues, and `--check` exits non-zero.
- **The scanner was not made smarter**: strings it mistakes for comments are caught by
  layer 2 instead.
- A file with mixed line endings goes to review instead of being rewritten.
- Regression tests were written, run and deleted (not committed); the PR lists the cases.

## Modified
- **comment-migrate.py**: lines split on the file's own line ending (not `splitlines()`),
  files written as bytes, both verification layers, two new report metrics and a
  "Verified by line check only" section.
- **feat-recomment.md**: step 2 reports unwritten and line-check-only files; step 4 covers
  a file that failed verification.
- **README.md / docs/README_zh-TW.md**: describe the two checks.

Out of scope, next issue: a single `中文。English… 又是中文` line is not detected by `--check`.

---

# Fix: /feat-recomment splits a mixed-language line onto its own line (2026-10-20)

Issue #49 · PR #48

A comment line holding both languages (a Chinese sentence followed by the start of the next
English sentence) was refused by `comment-migrate.py` and left for a hand fix. With no rule
for splitting a line, the hand fix glued the English tail onto the end of the previous
English line and re-wrapped the lines after it.

## Modified
- **comment-migrate.py**: a mixed line with ONE clean sentence boundary (full-width
  `。！？；` then English, or `. ! ? : ;` then Chinese) is split into two lines that share
  the original prefix; the tail starts its own line, nothing is re-wrapped, text is kept
  word for word. Lines without such a boundary still go to human review, and the review
  sample now shows the whole paragraph (up to 20 lines, was 6) so both languages are visible.
- **feat-recomment.md** (step 4): the same rule for hand fixes: split at the language
  boundary, the moved part starts its own new line, never join or re-wrap.
- **README.md / docs/README_zh-TW.md**: describe the line split.

---

# Decision recorded: no parallel builds for /feat-epic features (2026-10-18)

Issue #46 · PR #47

Evaluated applying `implement-spec`'s frontier to the `/feat-new` lines a cleared
`/feat-epic` hands off. Not adopted; the reasons are in `CLAUDE-rationale.md` so the next
upstream sync does not reopen it.

## Modified
- **CLAUDE-rationale.md**: Pocock provenance gains the decision and when to revisit it.

No behaviour change: agent, command and hook files are untouched.

---

# Pocock v1.3 retro/pr re-read: /feat-retro and Merge danger (2026-10-18)

Issue #44 · PR #45

A second read of upstream `retro` and `pr` (both still in `in-progress/`). The 2026-10-07
sync took `retro`'s mechanical/judgement split into `/feat-distill`; distill reads feature
artifacts only, so `retro`'s environment categories, which need the session transcript,
were still uncovered.

## Decisions (grilled with the maintainer)
- **New maintenance command `/feat-retro [session|slug]`**, shaped like `/feat-sweep`:
  user-invoked, read-only, one overwritten `retro-report.md`, at most 7 candidates by
  severity, each with evidence, the target file and how it loads, and the effect.
- **Categories**: navigation, tool economy, no-ops, information access, and guardrail
  wiring (a configured lint/test command that is broken or that no CI job or pre-commit
  hook runs). Code mistakes are routed to `/feat-distill`, and a blank command stays
  distill's `no guardrail` entry.
- **Default source**: the most recent session in the repo; a session id or a slug narrows it.
- **No Watchlist entries**: MEMORY.md keeps its single writer; the committed report's git
  history is the trend.
- **Reads, never re-runs**: guardrail wiring is judged from the session's
  `quality-gate.sh` output and the CI/pre-commit config.
- **Validator Merge danger**: door (one-way/two-way) and blast radius, from `pr`.
- Not taken: a factory-written PR body (the upstream `pr` skill plus Merge danger is
  enough for now) and plain-language PR/retro variants (reviewers are engineers;
  pipeline artifacts stay English).

## Changed during implementation
The plan put a one-way door at 🟠 by default. An open 🟠 sends `/feat-validate` to
`/feat-fix`, fails the `/feat-ship` goal and stops `/feat-distill`, so every migration
would block a clean feature. Merge danger is therefore a section outside the 🔴/🟠/⚪
scale, and `/feat-validate` repeats a one-way verdict to the user.

## Added
- **.claude/commands/feat-retro.md**.

## Modified
- **validator.md**: closing **Merge danger** section.
- **feat-validate.md**: step 4 repeats a one-way door to the user.
- **CONVENTIONS.md**: `/feat-retro` in the pipeline block's maintenance line.
- **CLAUDE-rationale.md**: Maintenance commands entry for `/feat-retro`, the reason Merge
  danger sits outside the scale, and a Pocock provenance line.
- **install.sh / install.ps1**: expected commands 19 → 20.
- **README.md / docs/README_zh-TW.md**: command count, maintenance list, Merge danger note
  beside the `pr` pointer.
- **factory-cheatsheet_{en,zh-TW}.md**: maintenance list, a `/feat-retro` paragraph, and the
  stuck table: the validate-clean row mentions a one-way door, plus a new row pointing a
  slow or token-heavy session to `/feat-retro`.
- **factory-training_{en,zh-TW}.html**: commands spec 19 → 20, a `/feat-retro` block in
  Maintenance, the `/feat-validate` station describes Merge danger, and the stuck table
  gets the same two changes as the cheatsheets. Station count and house rules unchanged.

## Unchanged, checked
`feat-distill.md`, `memory-distiller.md`, `MEMORY.md` (single writer holds), hooks,
`feat-ship.md` (its goal counts only 🔴/🟠, which Merge danger is not), `feat-status.md`.

---

# Training guides published with GitHub Pages (2026-10-17)

Issue #42 · PR #43

GitHub's file view shows `.html` as source, so the README's training-guide links opened
markup instead of the page. `docs/` is now meant to be served by GitHub Pages.

## Modified
- **docs/.nojekyll** (new, empty): Pages publishes `docs/` as-is, without a Jekyll build.
- **README.md**, **docs/README_zh-TW.md**: the training-guide links point at the Pages URLs
  (`https://littlenounou.github.io/factory-template/factory-training_{en,zh-TW}.html`).

## Kept, deliberately
The cheatsheets still name `docs/factory-training_*.html` by path: they are read in a
checked-out repo, where the file opens in a browser.

## Manual step
Pages is a repo setting: **Settings → Pages → Deploy from a branch → `main` / `/docs`**. The
new links resolve once Pages is on and this change reaches `main`.

# CLAUDE.md snippet: no-op rules pruned (2026-10-17)

Issue #40 · PR #41

The snippet still carried rules that restate what Claude Code and current (5.x) models do
by default. Under `WRITING-FOR-AGENTS.md` (No-ops) such a sentence is deleted whole, and the
saving repeats: the main session and every factory agent reload `CLAUDE.md` on every run.

## Decisions (grilled with the maintainer)
- **Rule 2 (Read Before You Write) retired.** The Edit tool already refuses a file not
  read in the session; reading a caller before changing an interface is default behaviour.
- **Rule 10 (Checkpoint) retired.** The task list shows done and remaining work, Rule 0
  reports what was verified, and inside the factory each `/feat-*` step is the checkpoint.
- **Rule 3 trimmed to one line**: with several reasonable readings, list them and let the
  user choose. This is stricter than the default, which decides low-stakes ambiguity alone.
- **Rule 6 trimmed to one line**: reproduce a bug with a failing test, then fix it. The
  plan template and the weak/strong instruction table are gone.
- **Rule 8 keeps its heading, with the anti-pattern exception only.** Following existing
  conventions is default behaviour.
- **No renumbering.** Retired numbers are never reused; Rules 5, 7 and 9 are cited by
  number in `CONVENTIONS.md`, agents and the cheatsheets.

## Modified
- **CLAUDE.factory-snippet.md**: "How to Read This File" and the opening blockquote
  removed; the closing paragraph is now an HTML comment (human-facing, stripped before
  loading), which also notes the retired numbers; EXPLORE line reads "Rules 0, 1 and 9".
- **.claude/factory/EXPLORE-MODE.md**: Rule 10 row and Rule 2 "still on" line removed;
  the Rule 6 row now reads "Disabled: a fix may skip the reproduction test".
- **.claude/factory/CLAUDE-rationale.md**: Rule 2 and Rule 10 entries replaced by a
  "Retired: Rules 2 and 10" entry; Rules 3, 6 and 8 say what was trimmed and why; "Rules 0,
  1 and 9" in the EXPLORE entry. Its "no pointer reaches it" line is now true: both
  snippet paragraphs that pointed at it were agent-loaded text and are gone.

## Kept, deliberately
Rules 0, 1, 4, 5, 7 and 9, Context Health, the EXPLORE pointer and Project-Specific Rules.
Rule 4 stays because over-engineering was a documented tendency of the 4.5 generation and
there is no evidence yet that 5.x outgrew it. *Tech Stack* is read by `/feat-init` on a
greenfield repo.

## Compatibility
A repo whose `CLAUDE.md` came from an older snippet keeps Rules 2 and 10 until someone
edits it; a reinstall only refreshes `.claude/factory/`. After one, that repo's Rule 10 has
no EXPLORE weakening row and applies at full strength in EXPLORE Mode. Harmless; delete the
two rules from the repo's `CLAUDE.md` to match.

## Follow-ups (not in this pass)
- The no-op test is model-relative: watch the next few features for a behaviour that
  regressed after its rule went, and restore it as a paired guardrail if one did.
- *Test and Build Commands* may duplicate `project.json` (Cache test). Decide separately.

---

# v1.0.0 (2026-10-17)

First release. `main` had never been tagged; v1.0.0 is `develop` as of PR #36, merged to
`main`. Every dated entry below this one predates v1.0.0 and is part of it.

## What ships
- **8 agents**: backend-builder, doc-writer, frontend-builder, memory-distiller, spec-writer,
  story-writer, test-verifier, validator.
- **19 commands**: `/feat-backend`, `/feat-distill`, `/feat-docs`, `/feat-epic`, `/feat-fix`,
  `/feat-frontend`, `/feat-grill`, `/feat-init`, `/feat-new`, `/feat-recomment`,
  `/feat-research`, `/feat-ship`, `/feat-spec`, `/feat-status`, `/feat-story`, `/feat-sweep`,
  `/feat-unblock`, `/feat-validate`, `/feat-verify`.
- **3 hooks**: protect-secrets, quality-gate, scope-track (project-root anchored,
  `onFailure: "block"`).
- **Installers**: `install.sh` and `install.ps1`; reinstalling keeps the repo's `MEMORY.md`
  and merges `settings.json`.
- **Docs**: README (en, zh-TW), cheatsheet and training guide (en, zh-TW).

## Requirements
Claude Code 2.1.295 or later; `bash` and `jq` on PATH.

## Release housekeeping
PR #37 recorded `main`'s #22/#23 history (the `/feat-sweep` merge and its revert, net
effect nothing) in `develop`, so the `develop` -> `main` merge is conflict-free and equals
`develop`.

# Installers keep the repo's MEMORY.md and settings (2026-10-17)

Issue #33 · PR #36

Both installers copied the whole template `.claude/` over the target, so re-running one to
upgrade replaced two files the repo owns: `.claude/factory/MEMORY.md` (the memory layer,
written by `/feat-distill`) was reset to the empty starter, and `.claude/settings.json` lost
the repo's own keys such as `permissions`. Reproduced on `develop` with `install.sh`.

## If a reinstall already wiped your memory
The old content is in git history unless the wiped file was committed and the history
rewritten. From the target repo's root:
```
git log --oneline -- .claude/factory/MEMORY.md     # find the last commit before the reinstall
git checkout <commit> -- .claude/factory/MEMORY.md  # restore it into the working tree
```
If the reinstall is not committed yet, `git checkout -- .claude/factory/MEMORY.md` is enough.
Restore `.claude/settings.json` the same way, then re-run the fixed installer: it keeps your
keys and refreshes `hooks`.

## Decisions (grilled with the maintainer)
- **MEMORY.md is installed only when absent**, and the installer says whether it was kept
  or installed. Every other template file is still overwritten.
- **Non-default `artifactsDir`**: MEMORY.md is not installed at all (memory lives in
  `<artifactsDir>/MEMORY.md`); the installer prints where, and does not create it there.
- **settings.json is merged**: the template owns `hooks`, the repo owns every other key.
  Repo keys are kept, keys only the template has are added, `hooks` is replaced. Rejected:
  overwrite-with-backup (wipes `permissions` on every upgrade) and skip-and-merge-by-hand
  (hook fixes such as `onFailure: "block"` would never reach an upgraded repo).
- **No per-hook merge**: a repo whose `hooks` differ from the template's gets
  `.claude/settings.json.bak` and a note to re-add its own hooks from it.
- **Fallback**: when the file cannot be merged (`install.sh` without `jq`, or not a JSON
  object), it is backed up to `.bak` and replaced, with a warning.
- **No test file in the repo**: the repro (six scenarios) is recorded in the PR.

## Modified
- **install.sh**: copies `.claude/` item by item, skipping `settings.json` and
  `factory/MEMORY.md`; reads `artifactsDir` from `project.json` with `jq` (default
  `.claude/factory`, as the hooks do); merges `settings.json` with `jq` and rewrites it only
  when something changes. Without `jq`, `artifactsDir` cannot be read and the default is
  assumed; an existing MEMORY.md is still kept.
- **install.ps1**: the same, with `ConvertFrom-Json`; the merged file is written as UTF-8
  without a BOM.
- **README.md / docs/README_zh-TW.md**: "Install into a repo" says what a reinstall keeps.

## Unchanged, checked
Which files ship, `CLAUDE.md` handling (still left untouched, snippet dropped beside it),
agent/command/hook counts (8 / 19 / 3), the contract-file check, the Claude Code version
check, MEMORY.md content. The cheatsheets' "re-run the installer" recovery tip stays
correct. The Follow-ups item in the Pocock v1.3.1 sync entry keeps its wording.

---

# Model-neutral wording: the Fable 5 label dropped (2026-10-17)

Issue #34 · PR #35 (same PR as the hook-path fix below)

Model routing, classifier-refusal handling, the memory layer and the `/goal` convergence
loop were labelled `FABLE5` / `FABLE 5` (92 mentions in 25 files, plus 30 violet badge and
highlight marks in the training pages), with a disclaimer that they are "inert-but-harmless
on other models". Every current Claude model (Opus, Sonnet, Fable) now runs them, so the
label and the disclaimer described nothing. Behaviour is
unchanged: no step, gate, state or `model:` value moved.

## Decisions (grilled with the maintainer)
- **Drop the marker** rather than rename it (to "Claude 5" or an "advanced" tag). Where a
  name is needed, the mechanism's own name is used: memory layer, convergence loop,
  classifier guard.
- **Delete the disclaimer.** The one real model dependence moves into the refusal text:
  any model's classifier can refuse; Claude Fable carries extra classifiers (biology,
  cybersecurity, LLM R&D), so it refuses most often.
- **Routing comments name no model** for the orchestrator: "the orchestrating session
  keeps its own model (chosen with /model)". Workers stay `model: sonnet`.
- **History stays.** Earlier entries in this file keep their original wording.

## Modified
- **8 agents**: frontmatter comments read `# Routing: …`; the `FABLE 5:` prefix dropped
  from each classifier-refusal line.
- **feat-fix.md**: step 0 is the `CLASSIFIER GUARD`; **feat-ship.md** refers to it by that
  name, and its `description` no longer starts with the label.
- **feat-backend / feat-frontend / feat-distill / feat-docs / feat-research /
  feat-validate.md**: the inline `FABLE 5:` labels dropped.
- **CONVENTIONS.md**: §Classifier refusals opens model-neutral, with the Fable note.
- **CLAUDE-rationale.md**: "Fable 5 addendum" renamed "Routing, refusals, memory and
  convergence", with a one-line note on the old name for anyone searching it.
- **MEMORY.md**: title line.
- **README.md / docs/README_zh-TW.md**: training-guide line, `/feat-ship` and
  `/feat-distill` comments, disclaimer paragraph removed.
- **factory-cheatsheet_{en,zh-TW}.md**: "(Fable 5 Edition)" title, Path B label, closing
  `<sub>` line (keeps "one template for the whole team; pick the model with `/model`").
- **factory-training_{en,zh-TW}.html**: title and hero; the violet `FABLE5` badges, station
  highlights, belt colour and their CSS removed; §04 "What Fable 5 Changed" is now
  "Advanced Mechanisms" / 「進階機制」 (anchor `#advanced`); the inert box became the
  one-template note; footer edition 2026-09 → 2026-10. Verified: HTMLParser-clean, 14
  stations, 8 rules, 22 table rows, 4 cards, EN/zh-TW at parity; rendered and checked.

## Unchanged, checked
`blocked-classifier`, the `classifier-refusal` token, the ⛔ heading, every `model:` field,
the reference URL (its path contains "fable-5"), and the earlier entries in this file.

---

# Hook paths: project-root anchored, fail closed (2026-10-17)

Issue #34 · PR #35

Field report: every Bash call in a target repo showed
`PreToolUse:Bash hook error` / `Failed with non-blocking status code: bash:
.claude/hooks/protect-secrets.sh: No such file or directory`. The error is non-blocking, so
the tool call ran anyway and **the hook never executed**: secret-staging protection was
silently off for the rest of the session.

## Root cause
`settings.json` called every hook by a path relative to the cwd
(`bash .claude/hooks/protect-secrets.sh`). Claude Code runs a command hook in the shell's
current directory, which follows Claude's `cd`. One `cd src && …` in a Bash call and every
later hook in the session resolves to `src/.claude/hooks/…` and fails. Reproduced: exit 127
with the exact message above.

## Fixed
- **settings.json**: all three hook commands now run
  `bash "${CLAUDE_PROJECT_DIR}/.claude/hooks/<name>.sh"`. `CLAUDE_PROJECT_DIR` is the
  project root Claude Code sets for every hook, independent of the cwd. Shell form is kept
  (not exec form with `args`): exec form needs `bash` to resolve as an executable on PATH,
  which a default Git for Windows install does not provide, and this template supports
  Windows via `install.ps1`. The placeholder is double-quoted, so roots with spaces work.
- **scope-track.sh**: the repo root is still the cwd's `git rev-parse --show-toplevel`
  (this follows Claude into a worktree, where `CLAUDE_PROJECT_DIR` stays on the main
  checkout). When the cwd has left the repo, or its root has no `project.json`, the root
  now falls back to `CLAUDE_PROJECT_DIR`. Before, it fell back to the bare cwd, found no
  manifest and exited 0: an active build step's scope enforcement was silently skipped.
- **quality-gate.sh**: same root resolution, and each manifest command now runs from the
  repo root in its own subshell. Before, commands ran in whatever directory the caller sat
  in, and a `cd` inside one phase (e.g. `cd backend && tsc`) leaked into the next.
- **settings.json: `onFailure: "block"` on all three hooks.** A hook that cannot run
  (script missing, `bash` not found, timeout, exit code other than 0/2) now blocks the tool
  call instead of letting it through unchecked: the root cause above becomes a loud stop
  rather than a silent hole (Fail-Loud). The scripts themselves only ever exit 0 or 2, so
  normal operation is unchanged; the jq-missing path still exits 0 (see below). Requires
  Claude Code 2.1.295+.
- **install.sh / install.ps1**: after copying, read `claude --version` and warn (never
  fail) when it is older than 2.1.295, or say the version could not be checked when
  `claude` is not on PATH in the installer's shell.

## Verified
Scratch repo, hooks driven through `sh -c` with the exact `settings.json` strings, cwd
drifted to `src/` or `/`: `git add .env` blocked (2); `ls` allowed (0); backend step
writing `web/` blocked (2) and `src/` allowed (0), both from `src/` and from outside the
repo; protected `dist/` blocked (2); `Write .env` blocked (2); quality-gate run from `src/`
executes each phase at the root with no `cd` leak; project root containing a space works.
`bash -n` clean on all three scripts; `settings.json` parses.

End to end in real `claude -p` sessions (Claude Code 2.1.302), scratch repo: `cd src && ls`
runs normally with all hooks present; with `protect-secrets.sh` removed, a plain `ls` is
blocked with `failed; blocking because onFailure is "block"`; across two separate Bash
calls (`cd src`, then `git add ../.env`) the second is blocked by `protect-secrets.sh` and
nothing is staged; with `scope-track.sh` removed, every Write is blocked, including a Write
that tries to recreate the hook itself.

Installers: version check run against stubbed `claude` binaries (2.1.29, 2.1.294, 2.0.999,
1.9.999 → warn; 2.1.295, 2.1.296-beta, 2.1.1000, 2.2.0, 3.0 → ok; unparseable output and no
`claude` on PATH → note) and the real 2.1.302. `install.ps1` checked the same way under
PowerShell 7.4.6 on Linux; not run on Windows PowerShell 5.1.

## Modified: human-facing docs
- **factory-cheatsheet_{en,zh-TW}.md**: Install block gains `claude --version` (2.1.295+).
  Stuck table gains two rows: the blocking notice (`failed; blocking because onFailure is
  "block"`), with the lockout recovery spelled out (restore `.claude/` from a terminal with
  `git checkout -- .claude/` or re-run the installer, because a missing
  `protect-secrets.sh` blocks every tool Claude would use to repair it; never
  `disableAllHooks`); and the old non-blocking notice, which now only means a pre-2026-10-17
  `settings.json`. EN/zh-TW at parity.
- **README.md / docs/README_zh-TW.md**: Requirements: Claude Code 2.1.295+, with one line
  on what `onFailure: "block"` does and that the installer warns.

## Upgrading an installed repo
Confirm `claude --version` is 2.1.295 or later on every machine that opens the repo. Copy
the template's `.claude/settings.json` and `.claude/hooks/*.sh` over the repo's copies (or
re-run `install.sh` / `install.ps1`, which overwrite `.claude/`), then restart the Claude
Code session. If the repo's `settings.json` carries local additions, change only the three
hook entries (`command` string plus `"onFailure": "block"`).

## Deliberately not done
- **`protect-secrets.sh` untouched.** It reads only stdin, never a path.
- **jq missing still fails open.** Both hook scripts exit 0 with a notice when `jq` is
  absent, so `onFailure` never sees it as a failure. That is the documented fail-safe
  contract (README, cheatsheet, training guide); making it block is a separate decision.
- **Callers of `quality-gate.sh` unchanged.** The commands and builders (feat-backend, feat-frontend, feat-fix, feat-ship,
  backend-builder, frontend-builder) invoke it as
  `bash .claude/hooks/quality-gate.sh`, including the `/goal` condition users paste
  verbatim from `/feat-ship`. That call runs through the Bash tool, where a drifted cwd
  fails loudly (exit 127 in the transcript) and Claude retries from the root; a hook
  failure was the silent case.
- **The installer warns, never fails, on an old version.** `claude` is often absent from
  the shell the installer runs in, and the template copy itself is harmless.
- Agent/command/hook counts unchanged (8 / 19 / 3).
- `factory-training_{en,zh-TW}.html` stuck table not extended in this pass.

## Follow-ups (not in this pass)
- Unverified on Claude Code older than 2.1.295 (no older build was reachable to test).
  Per the settings docs, a value the schema rejects may make Claude Code skip that hook
  entry or the whole file, which would switch the hooks off entirely. The installer
  warning and the README requirement are the guard; upgrade before installing.
- Unverified on native Windows: Claude's `file_path` there may use `\` while
  `git rev-parse` prints `C:/…`, so `scope-track.sh`'s repo-relative path would never match
  and an active step would block every write. Test on a Windows install before relying on
  scope enforcement there; this predates the current change.
- Mirror the new stuck-table row into `factory-training_{en,zh-TW}.html`.

---

# Pocock v1.3.1 sync: prevention pass, grill separator, command hand-offs (2026-10-07)

Read against mattpocock/skills v1.3.1 (MIT; tagged 2026-10-05; changelog and `SKILL.md`
files read from a clone, since the GitHub Releases page still showed v1.2.3). v1.3.0
added `implement-spec`, `pr` and `retro`, removed `resolving-merge-conflicts`, renamed
`CONTEXT.md` to `GLOSSARY.md`, and swept em-dashes from the repo; v1.3.1 points a fixed
bug at `retro` to ask what would have prevented it.

## Decisions (grilled with the maintainer)
- **Adopt `retro`'s mechanical/judgement split into `/feat-distill`.** A fixed failure is
  asked "what would have caught it earlier?". Mechanical patterns become proposed checks
  (lint rule, `project.json` command or hook) that a human adds; judgement calls stay
  General rules. The distiller cannot edit config, so it only proposes.
- **Validator reads General rules and `check pending` entries** (Q1a, Q1d). Verified facts
  describe the codebase and serve research, not diff review, so they stay out. A
  `check pending` entry is a rule waiting for its check: without it, a mechanical lesson
  sat where no reviewer looked until the human added the check, leaving it less guarded
  than a judgement call. Once the check exists the distiller removes the entry and the
  gate takes over.
- **Proposed checks are tracked** (Q1b): a `check pending: <rule>` Watchlist entry stays
  until the check exists in the repo, so a one-time report cannot drop it.
- **A blank gate command is a finding** (Q1c): `no guardrail: <track> <lint|test>`.
  `quality-gate.sh` prints `(none configured, skipped)` and moves on, so nothing else
  surfaces it.
- **`pr`: point to upstream, do not vendor** (Q2). One README line; the factory still never
  opens PRs.
- **`implement-spec`: declined** (Q3), a non-item rather than a Watchlist entry. Its
  parallel worktrees are merged by a subagent, which conflicts with the rule that the
  human commits, and its implementers would share one `state.json` (`retries`, `step`) and
  one `backend-summary.md`. Large work is already split into features by `/feat-epic`.
- **Em-dashes: new English lines use fewer** (Q4). No repo-wide sweep. Upstream gives no
  stated reason for its ban (PRs #879 and #905 describe only the change); the rule kept
  here is the one with a reason for agents: a colon, comma, period or parentheses names
  the relation a dash leaves open. zh-TW 破折號 is untouched.

## Modified
- **memory-distiller.md**: new step 2 Prevention pass (mechanical / judgement /
  upstream gap); General rules now take only judgement and upstream-gap answers; Watchlist
  gains `check pending` and `no guardrail` entries and their removal conditions; reads
  `project.json`; ❓ lists every Proposed check.
- **validator.md**: reads MEMORY.md's General rules and the Watchlist's `check pending`
  entries; new **Memory rules** check (cite `[date slug]`, root `CLAUDE.md` overrides,
  🟠/⚪ only).
- **feat-distill.md**: step 5 reports every Proposed check.
- **MEMORY.md**: header names the validator as a reader (General rules, `check pending`); General rules and Watchlist
  comments describe the split, with a `check pending` example. Note that `install.sh`
  overwrites this file in a target repo (see Follow-ups).
- **feat-grill.md**: round shape matches upstream: ` - ` after `Q<n>`, a blank line
  before ➡️, and `---` between questions. `/feat-epic` inherits it by pointer.
- **feat-sweep.md / feat-recomment.md**: `argument-hint` quoted. Unquoted, a value
  starting with `[` is invalid YAML (PyYAML rejects both files); the same class of bug as
  upstream #911.
- **feat-spec.md / feat-unblock.md**: the next step is told to the human, matching every
  other command. Upstream v1.3.0 (#880) found that skills telling the agent to invoke a
  user-invoked skill fail silently; these two lines would break the same way once
  `disable-model-invocation` lands on the `/feat-*` commands (the deferred follow-up from
  writing-for-agents pass 2).
- **spec-writer.md**: "slices with no blockers may be built in parallel" replaced by an
  ordering rule (every slice after its blockers; builders work top to bottom). Nothing in
  the factory builds slices in parallel.
- **WRITING-FOR-AGENTS.md**: new section "Punctuation and frontmatter" (dash rule for new
  English lines; quote frontmatter values containing `: ` or starting with `[`, `{`, `*`,
  `&`).
- **CLAUDE-rationale.md**: Fable 5 addendum gains the Prevention pass rationale; Pocock
  provenance gains the v1.3.1 re-sync and the v1.3.x declines (`implement-spec`, `pr` as a
  step, the em-dash sweep) and notes the `GLOSSARY.md` rename.
- **README.md / docs/README_zh-TW.md**: one paragraph pointing to upstream `pr`.
- **factory-cheatsheet_{en,zh-TW}.md**: `/feat-distill` line mentions proposed checks.
- **factory-training_{en,zh-TW}.html**: `/feat-distill` station and Memory-layer row
  describe the prevention pass and what the validator reads. Stations, house
  rules and table row counts unchanged.

## Not taken, no action needed
- `resolving-merge-conflicts` removal: nothing here referenced it.
- #878 "Call the Skill tool with ...": commands delegate with "Use the **X** subagent",
  already explicit, and no command loads a skill.
- `GLOSSARY.md` rename: `CONTEXT.md` was declined on 2026-07-23; provenance notes the new
  name so an upstream search finds it.

## Unchanged, checked
`CONVENTIONS.md` (the always-loaded layer is unchanged: the MEMORY.md single-writer
invariant still holds, the validator only reads), agent and command descriptions, agent
and command counts (8 / 19), `install.sh` / `install.ps1`, `quality-gate.sh`,
`scope-track.sh`, `feat-epic.md`, `feat-ship.md`.

## Follow-ups (not in this pass)
- **`install.sh` / `install.ps1` overwrite `.claude/factory/MEMORY.md`** on reinstall
  (`cp -R` / `Copy-Item -Force` over the whole `.claude/`), so upgrading a repo whose
  `artifactsDir` is the default wipes its memory. Found while checking this change;
  fix as its own issue (copy MEMORY.md only when absent).
- `disable-model-invocation` on `/feat-*` (deferred from pass 2) can now proceed: every
  command hands off by telling the human.
- Watch the first few distills for checks proposed but never added; if `check pending`
  entries pile up, raise them in `/feat-status`.

---

# /feat-epic: delegate, and human-ruled scope drops (2026-09-20)

Follow-up to `/feat-epic`. Two gaps found while walking the WORK loop: a ticket that turns
out to move only one feature had no exit except being answered in the epic or squeezed into
Out of scope, and both scope drops were decided by the agent alone, at the point in the run
where the pull to finish is strongest (upstream's premature completion). CHART is unchanged.

- **Third way to close a ticket: `delegated`.** The question moves one feature only, so
  that feature's `/feat-grill` settles it. Its Decisions-so-far line reads
  `delegated to <feature-slug> — <the open question>`, and step 6 carries it into the
  Feature breakdown as `open: <ticket titles>` beside that feature's `/feat-new` line. A
  question that shapes the split, or that several features depend on, stays with the epic.
- **The human rules on every scope drop.** Out of scope and delegated are now raised in the
  same grilling round as the ticket being resolved (`❓` + `➡️`, no extra round), and step 5
  acts on the answer. The Destination's own Out of scope, agreed while charting, is already
  the human's.
- **Closing report** names every ticket closed without being answered, with its new owner,
  so a drop cannot pass silently.
- Clearing the map is unchanged: no open ticket, no fog. Delegating closes a ticket, so no
  condition had to be relaxed.

## Modified
- **feat-epic.md** — ticket `Status` gains `delegated`; new "Three ways a ticket closes"
  paragraph; WORK steps 3, 5, 6 and the closing report. 1,007 → ~1,140 words.

## writing-for-agents check on the change
- **Step ordering fixed.** Step 4 set `closed` on the ticket in hand before step 5 could
  apply a ruling to it, so dropping the ticket you just resolved contradicted itself. Step 3
  now says the ticket in hand may itself be dropped, and step 4 covers answered tickets.
- **Co-location.** `Decisions so far` was defined as "one line per closed ticket", which
  invited out-of-scope tickets in and needed a "never in Decisions so far" ban in step 5.
  The definition now reads "answered or delegated", and the ban is gone — a boundary stated
  once where the concept is defined, not repeated as a prohibition at the point of use.
- **No-ops cut.** "No separate round" restated "in the same round"; "which step 6 carries
  into the breakdown" restated step 6's own instruction.

---

# writing-for-agents pass 2 — always-loaded layer (2026-09-20)

Second audit against upstream `writing-for-agents` (read on main, 2026-09-20). The finding
that drove it: Claude Code loads `CLAUDE.md` **and its `@import`s into every custom
subagent** (only built-in Explore and Plan skip them), so the always-loaded layer is paid
once per turn in the main session and again on every factory agent run. `CONVENTIONS.md`
had grown into a design document — mostly procedures already owned by command files,
caches of the environment, and history. Measured (HTML comments excluded, as they are
stripped before loading): always-loaded words **5,217 → 2,644 (-49%)**; `CONVENTIONS.md`
2,810 → ~530; snippet 1,619 → 1,391; agent descriptions 238 → 181; command descriptions
382 → 313 (descriptions are always-loaded pointers too).

## Decisions (grilled with the maintainer)
- **`CONVENTIONS.md` stays the imported file, shrunk to the core** — existing repos keep
  their `@import` line; reinstalling upgrades them. Design narrative moved to
  `CLAUDE-rationale.md` (human-only, never loaded).
- **Duplicated procedure is deleted, not moved** — the command/agent file is the single
  source of truth; README, cheatsheets and training carry the human overview.
- **Prompt style disclosed** to `WRITING-FOR-AGENTS.md`, reached by one pointer, and
  re-synced to upstream's current reference.
- **Snippet block 2/2 deleted**; its unique rules folded into the core.
- **Scope includes commands and agents**, at least everything added since the
  2026-08-14 pass (`/feat-recomment`, `/feat-unblock`, `/feat-sweep`, `/feat-epic`) plus
  lines the core change touched.
- **Verification by traceability** (table below) plus a live `/context` check by the
  maintainer.

## New file
- **`.claude/factory/WRITING-FOR-AGENTS.md`** — disclosed reference: the two loads (with
  the per-subagent multiplier), context pointers, information hierarchy and the branching
  test, co-location, sprawl, completion criteria (clarity + demand, premature completion),
  leading words and the positive prompt, and pruning (single source of truth per context,
  cache test, relevance/sediment, no-ops). Contract files 5 → 6.

## Modified
- **CONVENTIONS.md** — rewritten as the core: Pipeline (manifest + diagram), Invariants,
  Evidence & redaction, Classifier refusals (the definition the agents point at), and the
  pointer to `WRITING-FOR-AGENTS.md`. Human notes sit in an HTML comment. Supersedes the
  §Epic planning section added earlier today.
- **CLAUDE-rationale.md** — new "Factory mechanisms" part: why commands + hooks, blocked
  handling, the Fable 5 addendum (routing, refusals, memory layer, convergence loop,
  references), maintenance commands, Pocock provenance.
- **CLAUDE.factory-snippet.md** — block 2/2 removed; merge is now the two `@import` lines;
  header comment lists the fourth companion file and the upgrade step.
- **Agents** — backend/frontend-builder: restated Rules 5/7/9 removed (CLAUDE.md reaches
  them), slice rule and hook line phrased positively, a no-op parenthetical cut.
  test-verifier: description negation cut, redaction restatement → pointer. validator:
  description negation + rationale cut, ⛔ line phrased positively. memory-distiller:
  description trimmed, "never modify" → "you write one file". doc-writer: scope stated
  three times → once, positively; doc-language line (a cache of terminology §2) cut.
  spec-writer: restated Rule 1 cut. Classifier pointers retargeted to the new section.
- **Commands** — feat-recomment: identity trimmed, a duplicate approval ban cut, the
  word-for-word guardrail labelled and paired. feat-unblock: dead pointer to §Blocked
  handling removed. feat-sweep, feat-ship, feat-distill, feat-init: descriptions pruned.
  feat-docs: doc-writer's procedure and the scope-token cache removed (the agent owns
  both); completion criterion added. feat-fix: redaction and refusal restatements →
  pointers. feat-grill: MEMORY single-writer restatement cut. feat-epic: provenance moved
  to rationale; state paragraph tightened.
- **install.sh / install.ps1** — contract list gains `WRITING-FOR-AGENTS.md`; merge
  message now says "add the two @import lines" plus the upgrade step.
- **README.md / docs/README_zh-TW.md, cheatsheets, training HTML (EN/zh-TW)** — merge
  instructions, the loads table (four companions), the per-subagent reload, and pointers
  from "full design in CONVENTIONS.md" to `CLAUDE-rationale.md`.

- **Dangling `CHANGES.md` references fixed** — `CHANGES.md` stays at this repo's root, but
  the installer ships only `.claude/` and the snippet, so a bare "`CHANGES.md`" in an
  installed file pointed at nothing in a target repo (or at that repo's own changelog).
  The snippet's footer (always loaded, since 2026-08-14), the CONVENTIONS header comment,
  and WRITING-FOR-AGENTS' Relevance rule now name the factory template repo's `CHANGES.md`
  explicitly; the Relevance rule also routes a target repo's own adjustments to that
  repo's changelog or commit message.

## Traceability — every removed CONVENTIONS.md line and where it lives now
| Removed section | Single source of truth now |
|---|---|
| Tracks & the manifest | core §Pipeline (condensed) |
| The pipeline (per-step detail) | core diagram + each command file |
| What makes this reliable | CLAUDE-rationale.md; order/Rule 9 line kept in core |
| Grill step | feat-grill.md |
| Epic planning | feat-epic.md; slug namespace kept in core §Invariants |
| Blocked handling | feat-fix.md steps 1–2, feat-unblock.md, feat-status.md; why → rationale |
| Maintenance commands | feat-sweep.md, feat-recomment.md; core diagram line |
| Prompt style | WRITING-FOR-AGENTS.md (superset) |
| Scope enforcement | core §Invariants; token list = scope-track.sh; each command removes `.active` itself |
| User-facing documentation | feat-docs.md + doc-writer.md; terminology-zh-tw.md §2 |
| Legacy comment migration | feat-recomment.md + comment-migrate.py; `--check` rationale → rationale |
| Disclosed reference table | snippet pointers (EXPLORE, PHASE-BOUNDARIES); core pointer (WRITING-FOR-AGENTS) |
| Mode contract | core §Invariants |
| Honesty | CLAUDE.md Rule 0 + each agent's closing line |
| Fable 5: model routing | agent frontmatter `model:` + its comment; why → rationale |
| Fable 5: classifier refusals | core §Classifier refusals, feat-fix.md step 0, validator.md |
| Fable 5: memory layer | feat-distill.md, memory-distiller.md, feat-research.md, MEMORY.md header |
| Fable 5: convergence loop | feat-ship.md; design constraints → rationale |
| References, Pocock provenance | CLAUDE-rationale.md |
| Snippet block 2/2 | core §Pipeline/§Invariants; Fail-Loud = Rule 0; comment rule = terminology-zh-tw.md |
| Builders' Rules 5/7/9, spec-writer's Rule 1 | CLAUDE.md (loaded into every factory agent) |

## Upgrade note
The `/feat-epic` delivery zip placed `README_zh-TW.md` at the repo root by mistake; its home
is `docs/README_zh-TW.md` (the language links in both READMEs point there). If a root copy
exists, delete it — `docs/README_zh-TW.md` in this change carries both updates.
Reinstall. In an existing `CLAUDE.md`, delete the old "### Feature Factory" block under
Project-Specific Rules; keeping it is harmless duplication, not an error.

## Follow-ups
- Run `/context` before and after in a real repo and compare Memory files; then ship one
  small feature to confirm no rule stopped binding (the no-op test is model-relative).
- ❓ Open: mark all 19 commands `disable-model-invocation: true` (they are user-invoked by
  design). Upside: the model can never self-start a pipeline step, and descriptions may
  leave the context. Not applied — reports disagree on whether descriptions actually
  leave the context, and one open bug has the model refusing a user-typed command.

---

# /feat-epic: epic planning layer (2026-09-20)

Resolves the last Watchlist item, the `/wayfinder`-style epic planning layer (parked
2026-07-23). An optional command ABOVE `/feat-new`, for an effort bigger than one feature
whose route is still foggy. Adapted from mattpocock/skills `/wayfinder` (MIT; read on
upstream main, 2026-09-20). Kept: name the Destination first, the map as an index (a
decision lives only in its ticket), decision tickets (plan, don't do), the blocking
frontier, fog of war (Not yet specified), Out of scope, one ticket per session with
research tickets burned down in parallel. NOT taken: the issue tracker, ticket claims,
and the `task` type.

## Decisions (grilled with the maintainer)
- **One command, two modes.** `/feat-epic <epic> "<desc>"` charts; `/feat-epic <epic>
  [ticket]` works the next frontier ticket. Mode is chosen by whether the map exists.
- **Local markdown, no state machinery.** `<artifactsDir>/epics/<epic>/map.md` +
  `tickets/NN-<name>.md`, blocking by a `Blocked by:` line. No `state.json` (the map is
  the state; `state.json` stays per feature), `.active` untouched — artifacts are always
  writable, so it runs safely mid-feature. A tracker would need `gh`, auth, and writes the
  hooks cannot see.
- **Three ticket types.** research (AFK: background Explore, parallel; the main session
  does web lookups when Explore is denied them), grilling (HITL: `/feat-grill`'s round
  shape), prototype (HITL: text inline, code via EXPLORE Mode under `prototype/`, linked).
  `task` dropped — human-only steps are rare here (see the 2026-09-19 triage); they become
  a Notes ❓ item plus `Blocked by: human — …`. Claims dropped: single driver.
- **One HITL ticket per run**; the seam between tickets is a phase boundary.
- **Reference, not inherit or re-grill.** Features carry `[epic: <epic>]` in `idea.md`;
  `/feat-research` copies the epic decisions a feature relies on into `research.md` →
  Epic context, and `/feat-grill` treats them as settled (re-open only with new evidence).
- **Hand-off by paste-ready lines.** A cleared map ends in a Feature breakdown of
  `/feat-new <slug> … [epic: <epic>]` lines in build order (`after:` for dependencies,
  advisory). The command creates no feature folder; no fog at chart time means no map.
- **No MEMORY.md path.** Epic decisions are plans, and MEMORY.md takes only verified
  entries. They reach it the normal way: the child feature's `research.md` carries them,
  and `/feat-distill` banks what shipping confirmed. Single-writer contract unchanged;
  `memory-distiller.md` unchanged (it already reads `research.md`).
- **`/feat-status` shows epics** (status, Destination, decision count, frontier/blocked
  tickets, fog, and each child feature's step once cleared); a child feature shows
  `Epic: <epic>`.
- **One slug namespace.** `/feat-new` and `/feat-epic` each refuse a slug the other uses,
  and `epics` is reserved. `/feat-epic` ends every run by reminding the user of this.

## New file
- **feat-epic.md** — `/feat-epic`. Uses the built-in Explore subagent; no new agent
  (agent count stays 8). Command count 18 → 19.

## Modified
- **feat-new.md** — slug GUARD (shared namespace, `epics` reserved).
- **feat-research.md** — step 2: `[epic: <e>]` → Epic context section, settled decisions.
- **feat-grill.md** — step 3: Epic context decisions are settled.
- **feat-status.md** — epic view; child feature prints its epic.
- **CONVENTIONS.md** — pipeline diagram gains `/feat-epic`; new §Epic planning;
  provenance note records what was kept and dropped from `/wayfinder`.
- **install.sh / install.ps1** — expected commands 18 → 19.
- **README.md / docs/README_zh-TW.md** — count 18 → 19; `/feat-epic` atop the Run-a-feature
  block; `/feat-status` note.
- **factory-cheatsheet_{en,zh-TW}.md** — new "Plan an epic" section; `/feat-status` note.
- **factory-training_{en,zh-TW}.html** — spec box commands 18 → 19; "Plan an epic" terminal
  block before the standard path. Stations, house rules, and table rows unchanged.
- **CHANGES.md** — `/feat-epic` Watchlist lines struck in the 2026-08-14 and 2026-07-23
  entries; the Watchlist is empty.

## Unchanged, checked
`memory-distiller.md`, `feat-story.md`, `PHASE-BOUNDARIES.md` (its ladder already covers
any `/feat-*` seam), `CLAUDE.factory-snippet.md`, `scope-track.sh`.

---

# /feat-sweep: periodic deep-module sweep (2026-09-19)

Resolves the Watchlist item "periodic deep-module sweep" (2026-07-23). New maintenance
command, outside the per-feature pipeline. Shape adapted from mattpocock/skills
`improve-codebase-architecture` (MIT; read at v1.2.3): scope before scanning, weight
recently changed code, deletion test as the filter, three strength tiers, never edits
code. NOT taken from upstream: the HTML report, `CONTEXT.md` / ADR updates, and the
post-pick grilling (`/feat-grill` already owns that once a candidate enters the line).

## Decisions (grilled with the maintainer)
- **A maintenance command, not an EXPLORE-MODE section.** The Watchlist called it an
  "explore-mode tool", but `EXPLORE-MODE.md` is a rule-relaxation table for prototype
  work; a read-only sweep relaxes no rule. `/feat-recomment` is the precedent.
- **Named `/feat-sweep [path]`** — every command carries the `feat-` prefix.
- **One report, overwritten**: `<artifactsDir>/sweep-report.md`, version-controlled, so
  git history is the trend. Each candidate ends in a paste-ready `/feat-new` line; the
  command never creates a feature folder.
- **Shallow modules only.** The 12-smell baseline stays with the validator on per-feature
  diffs; repo-wide it would bury the candidates in ⚪ noise. Cap: 7 candidates, tiers
  Strong / Worth exploring / Speculative, plus a Top recommendation.
- **No reminder mechanism.** Cadence is the human's. A nudge from `/feat-distill` would
  couple an outside-the-line tool into the pipeline.

## New file
- **feat-sweep.md** — `/feat-sweep [path]`. Uses the built-in read-only Explore subagent
  (no new agent; agent count stays 8). Reads root `CLAUDE.md` (documented conventions
  override), MEMORY.md (`[durable]` decisions are not re-litigated), and the previous
  report (candidates marked `new` / `repeat`). Leaves `.active`, `state.json`, and
  MEMORY.md alone, so it needs no GUARD and may run mid-feature. Command count 17 → 18.

## Modified
- **CONVENTIONS.md** — §Maintenance commands describes `/feat-sweep`; the group is now
  "no slug, no `state.json`" (both maintenance commands do write a report file).
- **install.sh / install.ps1** — expected commands 17 → 18.
- **README.md / README_zh-TW.md** — count 17 → 18; `/feat-sweep` in the Maintenance list.
- **factory-cheatsheet_{en,zh-TW}.md** — `/feat-sweep` in the Maintenance block plus one
  paragraph (read-only, report shape, suggested cadence); the existing paragraph is now
  labelled as `/feat-recomment`'s, since the block lists two commands.
- **factory-training_{en,zh-TW}.html** — spec box commands 17 → 18; `/feat-sweep` added
  to the Maintenance terminal block. Stations, house rules, and table rows unchanged.
- **CHANGES.md** — the 2026-07-23 Watchlist line struck through for the sweep half
  (`/feat-epic` remains open).

---

# Upstream standalone skills triage: change summary (2026-09-19)

Closes the "Watchlist candidates" left open by the 2026-08-14 v1.2 sync. Each skill was
read at mattpocock/skills v1.2.3 (latest; released 2026-08-06). All three are declined.
A decline is a non-item, not a deferral: none of these stays on the Watchlist. No template
file changes other than this one.

## Declined
- **`/wait-what`**: re-pitches a message that did not land, in ASD-STE100 Simplified
  Technical English with the vocabulary from `CONTEXT.md`. The factory declined
  `CONTEXT.md` on 2026-07-23 (the glossary lives per feature in `decisions.md`), so half
  the skill has nothing to read. It repairs one chat message and touches no step, gate, or
  artifact. ASD-STE100 is an English register; it does nothing for zh-TW conversations.
- **`/to-questionnaire`**: turns a decision the user cannot answer alone into a Markdown
  questionnaire for the one person who can. Its only contact point is `/feat-grill`, which
  has no exit for a decision only a third party can settle. The maintainer confirmed that
  case does not come up: the person running the grill is the decision-maker. No gap, so
  nothing to adopt. If that changes, the fix is a "parked decision" outcome in
  `/feat-grill` and the `/feat-story` guard, not this skill.
- **`/wizard`**: generates an interactive bash script that walks a human through steps only
  they can perform and writes captured values to `.env` files and GitHub Actions secrets.
  Human-only setup steps are rare in the repos using this template, and the builders'
  ❓ Needs-human-input section covers them. Vendoring would also mean carrying upstream's
  fixed `template.sh` library through every sync (v1.2.3 already changed it) and adding a
  model-invoked skill to a template whose agents are name-invoked by design. A repo that
  needs it can install the upstream skill directly; it runs outside the factory line.

## Modified
- **CHANGES.md**: "Watchlist candidates" in the 2026-08-14 entry struck through with a
  pointer to this entry.

---

# Pocock v1.2.3 sync — evidence redaction (2026-09-18)

Adapted from mattpocock/skills v1.2.3 (MIT), PR #779 "Make `diagnosing-bugs` redact
secrets". One adoption: redaction as the first move on pasted evidence. Upstream applies it
to a diagnosis loop; the transferable part is the ordering, which our Rule 7 evidence
requirement makes load-bearing the same way.

**The gap it closes.** Rule 7 mandates pasted evidence, and that evidence lands in
version-controlled artifacts (`verification.md`, `validation.md`, `decisions.md`,
`MEMORY.md`). The only existing defence, `protect-secrets.sh`, matches secret FILES by name
(`.env*`, `*.key|pem|p12|pfx`, `secrets.*`) and `git add|commit` command strings — it never
inspects content. A token echoed by a failing test or an `Authorization:` header in a
reproduction line was written and committed with nothing firing.

NOT adopted from the same release: PR #781 (dropping Claude Code tool and agent-type names
from subagent dispatch, for Codex portability) — this template is Claude Code only by
design, and cross-harness support is out of scope, not a deferred item; PR #783 (`wizard`
time-estimate removal, skill never adopted); v1.2.2 (`writing-for-agents` Codex metadata —
we borrowed its prose rules, not its packaging). Upstream published no 1.2.1 changelog
section.

## Modified — contract
- **CONVENTIONS.md** — new **Evidence & redaction** section after §Honesty, the single
  source of truth: credential values enter as `<REDACTED>`; reproduction commands reference
  the credential through its environment variable; a captured run is quoted at its
  signal-carrying lines. States plainly that `protect-secrets.sh` covers secret files by
  name and artifact CONTENT is this rule's job, and names Rule 7 as what it serves (the
  house-rule number is deliberately not cross-referenced — it would go stale). Pocock
  provenance note bumped to v1.2.3 / 2026-09 with the non-adoptions recorded.
- **test-verifier.md** — completion criterion for a criterion is now its REDACTED evidence
  in `verification.md`; points at CONVENTIONS.md rather than restating the rationale.
- **feat-fix.md** — step 3 gains a per-track reporting bullet: a fix counts as done when its
  redacted gate/test evidence is shown.
- **validator.md** — Security check extended to the artifacts themselves; a live credential
  in one is a finding graded by impact. Guardrails unchanged (🔴 stays reserved for security
  and failing criteria, so an exposed credential can still reach 🔴 on its own merits).

## Modified — human-facing docs
- **factory-cheatsheet_{en,zh-TW}.md** — new non-negotiable #6 "Redact before you paste";
  Fail-Loud renumbered #6 → #7, keeping it last as in the 2026-08-12 and 2026-08-14 passes.
  Rules #1–#5 unchanged.
- **factory-training_{en,zh-TW}.html** — matching House Rule card inserted before
  "No workarounds, no varnish"; footer edition date 2026-08 → 2026-09. Pipeline belt, stage
  diagram and Under-the-Hood table untouched: this is a contract rule, not a pipeline step.
  Verified: 14 stations, 7 rules, 22 table rows, balanced tags, HTMLParser-clean, EN/zh-TW
  at parity.

## Deliberately not done
- **No CI gate.** No content scan in `quality-gate.sh`, on the same reasoning as
  `comment-migrate.py --check`: a high-false-positive check that can leave a repo
  permanently red does not belong in the build.
- **`protect-secrets.sh` untouched.** Its filename/command contract is a different defence;
  the two are complementary and neither subsumes the other.
- Agent/command/hook counts, the `.active` scope mechanism, and the MEMORY.md single-writer
  contract are unchanged, so `install.sh` / `install.ps1` need no edit.

## Follow-ups (not in this pass)
- The rule is enforced by reading, not by tooling. Watch the next few features for evidence
  that landed unredacted; if it recurs, the cheap next step is a PostToolUse hook that warns
  (never blocks) on high-entropy strings written into `artifactsDir`, not a gate.
- `README.md` / `README_zh-TW.md` were not touched: they summarise commands and counts, and
  neither changed. Revisit only if the redaction rule gets a line in the setup steps.

---

# comment-migrate.py — correctness fixes (2026-09-16)

Field report from `/feat-recomment --apply` on a Python repo: all 9 changed blocks were
wrong. Code lines moved, two asserts swapped, docstrings split mid-sentence. **If you applied
the 2026-08-12 script, revert that commit** (or `git checkout -- .` if uncommitted) and
re-run with this version.

## Root causes
1. **Closing `"""` read as an opener.** The docstring detector matched any line that was
   only `"""`. After a docstring opening with text (`"""Summary.`), its closing quotes were
   taken as a new opener, so every code line up to the next bare `"""` became "docstring
   body" and was reordered. This caused the displaced comments and the swapped asserts
   (a Chinese string literal counted as a Chinese line).
2. **Full-width punctuation not counted as Chinese.** `（COLUMN_NAME | …）。` has no CJK
   ideograph, so it was classified English and pulled away from its own sentence.
3. **Line-by-line judgement.** Classification ignored the previous line, so a wrapped
   sentence could be split across the two blocks.

## Fixed (comment-migrate.py)
- Python is scanned with `tokenize` + `ast`: only lines whose sole token is a comment, and
  only real module/class/function docstrings, are candidates. String literals, SQL or test
  data in triple-quoted strings, and trailing comments after code are never touched.
- A comment run ends at the first line that is not a pure comment line (all languages).
- CJK detection now includes CJK punctuation, Bopomofo and full-width forms.
- Continuation-aware classification: a no-CJK line after an unfinished Chinese sentence
  stays Chinese when it holds only code / identifiers / symbols; if it holds any English
  word it is flagged as ambiguous instead of guessed.
- New review flags: multi-line English followed by Chinese with no separator; text on a
  docstring's quote line that regrouping would move; ambiguous language split.
- Pre-write safety net: each rewritten file is compared with the original (Python: full
  token stream plus comment/docstring line multisets; others: non-comment lines in order
  plus comment line multiset). On any mismatch the file is not written and is flagged.
- `assert` and doctest prompts (`>>>`) count as commented-out code.
- JSDoc blocks are handled only when `*/` stands alone on its line.
- Writes preserve the file's own line endings.

Verified on reproductions of all four reported failures, edge cases (quote-line docstrings,
CRLF JSDoc, trailing comments, `--check` exit code, forced safety-net failure), and a stress
run on 574 CPython stdlib files with injected interleaved Chinese: 356 files / 3,643 blocks
rewritten, 0 AST changes, 0 non-comment line changes, second run changes nothing.

## Modified
- **feat-recomment.md** — step 3 adds a whole-diff check that only comment lines changed;
  step 4 lists every review reason and the wrapped-sentence rule.
- **CONVENTIONS.md** — "Legacy comment migration" describes the new guarantees.
- **README.md / README_zh-TW.md** — one sentence on the no-code-change guarantee.
- **factory-cheatsheet_{en,zh-TW}.md** — refusal list updated; no-code-change guarantee added.

---

# Unblock command — recovered and applied (2026-08-14, designed 2026-07-31)

**This work was designed on 2026-07-31 and never landed in the repo.** It was delivered as
an overlay zip that was evidently not extracted: `feat-unblock.md` is absent, no
2026-07-31 entry existed in this file, and the command count stayed at 16. As a knock-on,
the 2026-08-12 entry below records "Command count 15 → 16" for `/feat-recomment` against a
base that should already have been 16. **Correct count is now 17** (8 agents, 17 commands,
3 hooks). The design below is the one agreed in that session, re-applied to the files as
they stand today and rephrased where it collided with the writing-for-agents negation rule.

## The gap it closes
`retries` is persisted in `state.json` and nothing reset it. After a `blocked` stop and a
manual fix, the next `/feat-fix` would compute `retries = 4 > 3` and re-block immediately —
the line had no supported way back on.

## New file
- **feat-unblock.md** — `/feat-unblock <slug>`: main-session, human-only resume after
  `blocked` / `blocked-classifier` (and `distilled`-after-block, because `/feat-distill`
  overwrites `step` and a guard accepting only `blocked` would lock the recommended
  distill-first order out of its own path). Shows the open findings and the retry count,
  asks how the block was handled (fixed manually / story-spec revised / accepted as risk /
  classifier route) and branches the next step on the answer, recommends distill first,
  warns on a second block for the same feature (upstream problem — revise the ⏸ gates or
  split the slug), appends an audit entry to `<slug>/unblock.md`, resets `retries` to 0 and
  sets `step` to `validate`. Findings are never edited away; the command never runs inside
  an active `/goal` loop.

## Modified
- **feat-fix.md** — both endings (retry cap, and the classifier-only `blocked-classifier`
  path) now name `/feat-unblock` as the way back, with `state.json` changed by that command
  rather than by hand.
- **feat-ship.md** — 2d names the resume path (`/goal clear` → human → unblock → fresh
  ship); a non-negotiable added: a blocked state ends the goal, and both unblocking and the
  retry budget stay with the human, outside the loop.
- **feat-status.md** — blocked states also print `retries` and the distill → human →
  unblock flow.
- **CONVENTIONS.md** — pipeline diagram gains `/feat-unblock`; the reliability bullet notes
  that re-entry is a command rather than a silent state edit; `.active` removal list
  updated; new section **Blocked handling (/feat-unblock)** covering cap semantics
  (increment-then-check: three real fixes, the fourth call stops), what happens at the cap,
  the four-step handling flow, and the hard guardrails.
- **README.md / README_zh-TW.md / install.sh / install.ps1** — pipeline lists and expected
  counts, 16 → 17.
- **factory-cheatsheet_{en,zh-TW}.md / factory-training_{en,zh-TW}.html** — command flow,
  loopnote, fix stage and stuck tables carry the resume path, including a "blocks a second
  time" row. One stale stage number missed by this session's earlier renumber
  (`回到 06 重驗` in the zh-TW file) was caught and fixed here.

## Conflict review before re-adding (this pass)
Checked against the current architecture and the `/writing-for-agents` standard before the
command went back in. Four fixes, two confirmations:

- **Confirmed — hook scope.** `scope-track.sh` exits 0 for anything under `artifactsDir`
  regardless of `.active`, so `unblock.md` and `state.json` writes are never blocked.
- **Confirmed — `step: validate` still fits.** `/feat-ship`'s precondition accepts
  `validate`, so the 2026-07-31 decision to reuse it rather than invent an `unblocked`
  state holds against today's `feat-ship.md`. Inventing a state would have required editing
  that precondition list.
- **Fixed — stale grill analogy.** The draft cited `/feat-grill` as precedent for asking
  one question at a time. Grill became round-by-round in the v1.2 sync, so the citation now
  covers only what still holds: the interview runs in the main session because a subagent
  cannot hold one. (Unblock asking a single question stays correct — one question *is* the
  whole frontier.)
- **Fixed — negation in the pointer.** The description ended "never invoked by an
  autonomous loop"; rephrased to state where it does run. Body negations: zero.
- **Fixed — duplication between steps 2 and 7.** The four handling answers and their four
  next-steps were stated twice, forcing the agent to hold a cross-reference. Merged into one
  branch table in step 2; step 7 runs the branch. With the rationale preamble pruned (it
  lives in CONVENTIONS' Blocked handling), the command went 549 → 464 words — from the
  longest command file in the repo to mid-pack.
- **Fixed — memory-distiller integration.** `unblock.md` now appears in the distiller's
  "especially" input list. It contains the human's verbatim diagnosis of why the loop
  stalled, which is the highest-value lesson in the folder, and the generic "everything
  under `<slug>/`" was leaving it to chance.

Considered and rejected: adding a phase-boundary pointer to the command. `/feat-unblock` is
a boundary, but `CLAUDE.md`'s Context Health already covers every `/feat-*` seam — repeating
it here would be a cache of that rule.

## Also: /feat-recomment discoverability
`/feat-recomment` was already documented in eight files, but was absent from the two places
people actually look for a command: the pipeline block in `CONVENTIONS.md` and the
"Run a feature" list in both READMEs — it had been kept out deliberately, since it is not a
pipeline step. It now appears in both as an explicitly labelled **Maintenance** entry
(no slug, no artifacts), and `CONVENTIONS.md` gained a short "Maintenance commands" section
pointing at the existing detail section.

---

# writing-for-agents pass — change summary (2026-08-14)

Audited every agent-read document against upstream's `/writing-for-agents` (v1.2, renamed
from `writing-great-skills`; its scope now explicitly covers `CLAUDE.md`). Six findings,
all applied. Measured effect on the always-loaded budget: `CLAUDE.md` 2639 → ~1740 words
(-34%); negations across the template 28 → single digits.

## New files (disclosed reference — pointer-reached, never `@import`ed)
- **`.claude/factory/CLAUDE-rationale.md`** — every rule's *Why* note, extracted from
  `CLAUDE.md`. Human reading only: no pointer reaches it, so it costs no context load.
  Includes the three-generation history of the Context Health section.
- **`.claude/factory/EXPLORE-MODE.md`** — the EXPLORE Mode table and exit procedure. Only
  some runs branch into exploration, so it moved behind a pointer; Rules 0/1/2/9 stay
  inline because every branch needs them.
- **`.claude/factory/PHASE-BOUNDARIES.md`** — the five-option ladder (continue → `/clear`
  → hand off → subagent → `/compact`). Reached at a boundary; the mid-phase signals stay
  inline in `CLAUDE.md` because the agent acts on them continuously.

## Modified
- **CLAUDE.factory-snippet.md** — (1) every soft prohibition rephrased as its positive
  target, per upstream's **negation** failure mode: banning a behaviour drags it into
  context and makes it more available. Rule 1 retitled "Pick a Side, Flag the Other",
  Rule 8 "Match Conventions, Surface Anti-Patterns"; Rule 9's "Do NOT use AI for" list
  became "Write plain deterministic code for" with the same items. Hard guardrails that
  cannot be phrased positively were kept and paired with a positive target. (2) All
  *Why* notes, EXPLORE Mode and the phase-boundary ladder moved to the files above.
  (3) The changelog table moved into this file. (4) Duplication with the imported
  `terminology-zh-tw.md` (comment rule, document-language policy, TW terms — three
  bullets) collapsed to one bullet naming that file as the single source of truth.
- **CONVENTIONS.md** — §Prompt style gains **Prompt the positive** (the negation lever);
  new §Disclosed reference table mapping each companion file to the branch that reaches
  it; one negation rephrased in §Scope enforcement.
- **backend-builder.md / frontend-builder.md** — the `typecheck → lint → test` prose was a
  **cache** of `quality-gate.sh` (which loops exactly those three phases) and was restated
  again by the calling command; reduced to the one command. The `Don't: touch frontend /
  backend files` bullet duplicated the positive hook-enforced scope line directly above it
  and was cut. backend-builder's closing "never report tests pass while hiding skipped
  ones" was Rule 0 stated a third time; cut.
- **story-writer.md / spec-writer.md** — "Do not write or modify any source code" is a
  no-op: neither agent has Edit or Bash in its `tools:`. Cut from both.
- **validator.md** — "(You have no Edit/Bash tools…)" was a cache of its own frontmatter;
  cut. Two negations rephrased; the smells guardrail now states what 🔴 is reserved for.
- **test-verifier.md / memory-distiller.md** — negations rephrased positively; the
  guardrail on never paraphrasing refused content kept and labelled as a hard guardrail.
- **doc-writer.md** — description trimmed (the trailing "Does not touch source, tests…"
  was negation plus identity the body already carries). Step 2's fuzzy bound "as needed"
  — an invitation to premature completion — replaced with a demand: docs continue until
  every acceptance criterion in `story.md` is reachable from one.
- **feat-grill.md** — the two remaining negations rephrased.
- **All five agents carrying it** — the `classifier-refusal` definition was duplicated
  near-verbatim (~180 words). The definition now lives once in CONVENTIONS.md's Fable 5
  addendum; agents repeat the token and the action only. (Repeating a token is what a
  leading word is for; repeating the meaning is duplication.)

## Downstream docs (same pass)
- **README.md** — `/feat-grill` line now reads "round-by-round interview"; setup step 1
  notes that the three companion files are pointer-reached, never `@import`ed; new
  section "What the agent loads, and what it reaches for" carrying the same branch table
  as CONVENTIONS.md, aimed at the human installing the template.
- **docs/README_zh-TW.md** — retranslated in full against the updated English source, per
  the document language policy. This is a wholesale replacement, not a diff.
- **install.sh / install.ps1** — the completeness check now also verifies the five
  contract files under `.claude/factory/` (the two imported plus the three pointer-reached
  ones), and the post-install summary lists them ok/MISSING. A pointer whose target did
  not ship is a silent failure: the agent simply never reaches the material, and nothing
  errors. Agent/command/hook counts are unchanged at 8 / 16 / 3.

- **docs/factory-cheatsheet_{en,zh-TW}.md** — grill line now "round-by-round interview";
  new **Contract files** paragraph under Install (which three load every turn, which three
  are pointer-reached); new stuck-table row for a bloated context pointing at the ladder;
  new non-negotiable #5 "Decide context at boundaries" (Fail-Loud → #6).
- **docs/factory-training_{en,zh-TW}.html** — **`/feat-grill` was missing from both files
  entirely**, a gap left over from the 2026-07-23 Pocock pass that the 2026-08-12 pass
  explicitly did not close. Added as station 03 (interview badge, round-by-round frontier
  description), inserted into the scrolling belt, and added to the run-a-feature terminal;
  stations 03–10 renumbered to 04–11 and the two `06→08` loop references retargeted to
  `07→09`. New Under-the-Hood row "Contract file layout" covering the two `@import`s and
  the three pointer-reached companions, with progressive disclosure as the stated reason.
  New stuck-table row and new House Rule, both mirroring the cheatsheet. Verified: 14
  stations, 6 rules, 22 table rows, balanced tags, HTMLParser-clean, EN/zh-TW at parity.

## Follow-ups (not in this pass)
- The no-op test is model-relative and settled by running the document, not by reading it.
  This pass was static analysis: watch the next few features for a rule that stopped
  binding because its prohibition was removed, and restore it as a paired guardrail.
- Cheatsheet / training HTML regeneration (already pending from the v1.2 sync) should pick
  up the new file layout.

---

# Pocock v1.2 sync — change summary (2026-08-14)

Adapted from mattpocock/skills v1.2.0 (MIT; released 2026-08-05). Four adoptions:
round-by-round grilling + phase-boundary context rules + the "cache" prompt-pruning term
+ validator smells 8 → 12. NOT adopted: plugin/Codex/docs-site packaging (distribution
channel only), `/wizard` / `/to-questionnaire` / `/wait-what` (standalone skills,
~~Watchlist candidates~~ all declined 2026-09-19, PR #__), `/prototype` branch
retention (EXPLORE Mode is outside the
factory), ~~`/wayfinder` decision tickets (stays a Watchlist item — upstream now offers a
mature model to copy when `/feat-epic` is built)~~ — built 2026-09-20 as `/feat-epic` (PR #__).

## Modified
- **feat-grill.md** — step 3 rewritten: map decisions as a design tree and ask the whole
  FRONTIER (every question whose prerequisites are settled) as one numbered round, then
  recompute; fixed `❓ Q<n> / ➡️ recommendation` shape so the user answers by number;
  codebase-answerable fact-finding dispatched to background read-only Explore subagents
  so it never blocks a round. In-session opt-out back to one-at-a-time honoured; no
  config surface added. decisions.md format, the story gate, and the MEMORY.md
  single-writer contract unchanged.
- **CLAUDE.factory-snippet.md** — Context Health replaced by "Phase Boundaries": the
  context decision moves to the seams between `/feat-*` steps and walks five options in
  order (continue → `/clear` → hand off → subagent/slices → `/compact` last). Maps the
  options onto machinery the factory already has: the artifacts dir is the standing
  handoff, the builders are the subagents, Implementation slices are the splitter. The
  four observable distress signals are kept but demoted to symptoms-to-surface — signals
  ① and ② no longer prescribe `/compact` (mid-diagnosis compaction destroys evidence).
  One human-facing note records upstream's ~150k-token smart zone as a judgement aid for
  option 1, explicitly never an AI self-check. Changelog row added.
- **CONVENTIONS.md** — §Grill step re-described (frontier rounds, background
  fact-finding); §Prompt style gains the **Cache test** (the environment is a source of
  truth; a sentence restating a cheap lookup is a stale-prone cache — keep only what the
  agent cannot find by looking); Pocock provenance note bumped to v1.2.0 / 2026-08.
- **validator.md** — smells baseline extended with Speculative Generality, Message
  Chains, Middle Man, Refused Bequest (guardrails unchanged: repo CLAUDE.md overrides;
  never 🔴 on a smell alone).

## Follow-ups (not in this pass)
- Regenerate `factory-cheatsheet_{en,zh-TW}.md` and `factory-training_{en,zh-TW}.html`:
  the grill flow description and the stuck-state table still describe one-per-turn, and
  the house rules need a phase-boundary entry.
- `README.md` / `README_zh-TW.md`: the `/feat-grill` comment line still reads
  "interactive interview" (still true); no change strictly required, but the training
  guide link text may warrant a refresh alongside the docs above.
- ~~Watchlist (`/feat-epic`): when built, copy upstream's decision-ticket + parallel
  research burn-down model from `/wayfinder` v1.2.~~ — shipped 2026-09-20 (PR #__).

---

# Bilingual comment style — change summary (2026-08-12)

Comment rule changed from line-interleaved (EN line / ZH line, alternating) to
block-after-block: the complete English block, one empty comment line, then the complete
Traditional Chinese (Taiwan) block. Reason: alternating lines forces the reader to skip
every other line to follow either language.

## New files
- **comment-migrate.py** (`.claude/factory/`) — stdlib-only Python 3 migration tool.
  Reorders existing comment lines only; never translates or rewords. Handles line comments,
  `*`-continuation blocks (JSDoc / Javadoc / Doxygen) and Python docstrings; preserves
  indentation, comment token and CRLF; idempotent. Refuses blocks containing commented-out
  code or lines mixing both languages, listing them in `comment-migration-report.md`.
  Dry-run by default; refuses `--apply` on a dirty git tree (its own report file is
  excluded from that check, so dry-run → apply is not self-blocking); `--check` is a CI guard.
- **feat-recomment.md** — `/feat-recomment [path]`: maintenance command (no slug, no
  artifacts) that guards, dry-runs, asks for approval, applies, then works the leftover
  review list by hand. Command count 15 → 16.

## Modified
- **terminology-zh-tw.md** — §1 rewritten: block-after-block structure, explicit "do NOT
  interleave", multi-line / docstring / one-line examples, and an anti-pattern example.
- **CLAUDE.factory-snippet.md** — comment bullet updated; changelog row added.
- **CONVENTIONS.md** — new "Legacy comment migration" section.
- **README.md / README_zh-TW.md** — comment-rule summary updated; migration paragraph added;
  counts 15 → 16 commands.
- **install.sh / install.ps1** — expected commands 15 → 16.
- **factory-cheatsheet_{en,zh-TW}.md** — new "Maintenance (outside the line)" block for
  `/feat-recomment`; new non-negotiable #4 on block-after-block comments (Fail-Loud → #5).
  Also cleared a pre-existing gap: `/feat-grill` was missing from the run-a-feature block.
- **factory-training_{en,zh-TW}.html** — new "Comment & doc contract" row in Under the Hood;
  new "Maintenance (outside the line)" terminal block in How to Run It; new House Rule on
  block-after-block comments; footer edition date 2026-07 → 2026-08. The pipeline belt and
  stage diagram are unchanged — `/feat-recomment` is maintenance, not a pipeline step.

## Follow-ups (not in this pass)
- Decide per repo whether to run `comment-migrate.py --check` in CI. It is deliberately NOT
  wired into `quality-gate.sh`: comment style should not fail a build, and a repo mid-migration
  would sit permanently red.

---

# Pocock integration — change summary (2026-07-23)

Adapted from mattpocock/skills (MIT). Four adoptions, agreed with the maintainer:
grill interview (mandatory, standalone command) + tracer-bullet slices + smells baseline
+ prompt-style rules. NOT adopted: CONTEXT.md, setup skill, /wayfinder (Watchlist item).

## New file
- **feat-grill.md** — `/feat-grill <slug>`: main-session interview (one question per turn,
  recommended answer each, codebase-answerable questions read not asked) → `decisions.md`
  with Decisions (`[durable]` markers), Glossary, Declined alternatives. Command count 14 → 15.

## Modified — pipeline placement
- **feat-research.md** — next step is now `/feat-grill`.
- **feat-story.md** — GUARD added: STOP if `decisions.md` missing; story-writer also reads it.
- **feat-status.md** — artifact list includes `decisions`.
- **CONVENTIONS.md** — pipeline diagram + new "Grill step" and "Prompt style" sections +
  provenance note. (Fixed nothing else; Fable 5 addendum untouched.)

## Modified — agents
- **story-writer.md** — reads decisions.md; settled decisions are not open questions;
  glossary terms are canonical.
- **spec-writer.md** — reads decisions.md; new brief section 7 "Implementation slices"
  (vertical tracer-bullet slices, `blocked-by` declarations); Risks renumbered to 8.
- **backend-builder.md / frontend-builder.md** — implement slice-by-slice in order;
  never start a slice whose blockers are unfinished.
- **validator.md** — Fowler smells baseline (8 smells; repo CLAUDE.md overrides; never 🔴
  on a smell alone) + shallow-module deletion test.
- **memory-distiller.md** — banks shipping-confirmed `[durable]` decisions into Verified
  facts; an overturned durable decision is recorded as the lesson.

## Modified — install & docs
- **install.sh / install.ps1** — expected commands 14 → 15.
- **README.md / README_zh-TW.md** — pipeline lists include `/feat-grill`; counts updated.

## Follow-ups (not in this pass)
- ~~Regenerate `factory-cheatsheet_{en,zh-TW}.md` and `factory-training_{en,zh-TW}.html`~~
  — done in the 2026-08-14 passes (grill station added, counts corrected to 17).
- ~~Optional maintenance pass: prune all 8 agents per the new Prompt style rules~~ — done
  in the 2026-08-14 writing-for-agents pass; the commands were pruned selectively, not all.
- ~~Watchlist: /wayfinder-style epic planning layer (`/feat-epic`)~~ — shipped 2026-09-20
  (PR #__); ~~periodic deep-module sweep as an explore-mode tool~~ — shipped 2026-09-19 as
  `/feat-sweep` (PR #__). The Watchlist is now empty.


---

# CLAUDE.md changelog (moved here 2026-08-14 from the contract itself)

| Date | Author | Change |
|------|--------|--------|
| 2026-05-20 | Robert | Initial version: 12-rule framework with EXPLORE Mode layering |
| 2026-06-05 | Robert | Merged Feature Factory pipeline (@import CONVENTIONS + project-specific block) |
| 2026-06-08 | Robert | Added bilingual-comment / doc-language policy, TW terminology import, and the `/feat-docs` user-documentation step |
| 2026-07-08 | (fill in) | Fable 5 upgrade: agent model routing, classifier-refusal handling (`blocked-classifier`), memory layer (`/feat-distill` + MEMORY.md), convergence loop (`/feat-ship` + `/goal`). Marked FABLE5 throughout; inert on other models. Closing order: validate → docs → distill. |
| 2026-08-12 | (fill in) | Bilingual comments switched from line-interleaved to block-after-block; `/feat-recomment` + `comment-migrate.py` added |
| 2026-08-14 | (fill in) | Pocock v1.2 sync: grill round-by-round (frontier), Context Health rewritten as phase-boundary decision list, prompt-style "cache" term, validator smells 8 → 12 |
| 2026-08-14 | (fill in) | writing-for-agents pass: prohibitions rephrased positively, rationale/EXPLORE Mode/phase-boundary ladder disclosed to companion files, changelog moved here |
| 2026-09-16 | (fill in) | `comment-migrate.py` correctness fixes: tokenize/ast Python scanning, continuation-aware classification, pre-write safety check |
| 2026-10-07 | (fill in) | Pocock v1.3.1 sync: distill prevention pass (mechanical lessons become proposed checks), validator reads MEMORY.md General rules and `check pending`, grill round separator, commands hand off to the human |
| 2026-10-18 | (fill in) | Pocock v1.3 retro/pr re-read: `/feat-retro` maintenance command, validator Merge danger section |
| 2026-11-05 | (fill in) | `comment-migrate.py` regression (cd510f7 undid 55f2256) restored; permanent fixtures in `tests/comment-migrate/`; paragraph reorder, mid-sentence blank report, comment-to-code pinning, `--diff` review step |
| 2026-11-13 | (fill in) | Pocock v1.3.2 sync: grill questions worded so "yes" accepts the recommendation, validator standards list (`CODING_STANDARDS.md` / `CONTRIBUTING.md`), Rule 6 forced-red diff |
| 2026-11-19 | (fill in) | Windows hooks: backslash paths and drive-letter case, CRLF `jq.exe` output, LF-pinned hook scripts; `tests/hooks-smoke.sh` |
