---
description: Read-only review against story+brief; classify findings; decide whether a fix loop is needed.
argument-hint: <slug>
---
Validate step for feature `$1`.

1. Write `docs $1` to `.claude/factory/.active`.
2. Collect the change set yourself, because the validator has no shell. `<base>` is `git merge-base HEAD <branch>`, where `<branch>` is `baseBranch` in `project.json` when set, else `develop` when it exists, else `main`; with none of them, `<base>` is `HEAD`. Run `git status --short` (it lists untracked files) and `git diff --stat <base>`, and paste both outputs into the validator's prompt as the file list to review. On a re-validation, also paste `git diff <base> -- <files the previous validation.md cites>` when it is under about 500 lines.
   Then use the **validator** subagent to review the implementation against `story.md` + `brief.md` + `verification.md` and write `<artifactsDir>/$1/validation.md` with 🔴Critical / 🟠Important / ⚪Minor findings, each citing `path:line` + owning track.
3. Update `state.json` step to `validate`.
4. Decide:
   - If there are any 🔴 or 🟠 findings, or any failing acceptance test → tell the user to run `/feat-fix $1`.
   - If clean → remove `.claude/factory/.active` (re-enable normal editing). The implementation is review-clean; tell the user the next step is `/feat-docs $1` to generate the user-facing documentation (README + guides/examples, English then Traditional Chinese). If the user does not want docs generated, the feature is ready for their own review/commit. (This template does not auto-commit or open PRs.) In both cases, suggest closing with `/feat-distill $1` to bank this feature's verified lessons into MEMORY.md.
   - Either way, when `validation.md`'s **Merge danger** says `one-way`, repeat that line to the user: a merge they cannot walk back deserves a slower human review.
