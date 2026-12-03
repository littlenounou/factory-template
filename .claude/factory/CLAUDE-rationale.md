# Why the rules are what they are (human reading — NOT loaded by the agent)

Companion to the root `CLAUDE.md` and to `CONVENTIONS.md`. Every rule there once carried an
inline *Why* note; those notes are here instead, together with the design history of the
factory's mechanisms (moved out of `CONVENTIONS.md` on 2026-09-20, because each factory
agent reloads that file on every run). Nothing in this file instructs the agent — it is not
`@import`ed and no pointer reaches it, so it costs no context load. Read it when you are
deciding whether a rule still earns its place, or when onboarding someone who is about to
ask "why can't I just…".

Rules are tools, not scripture. If a rule fails in practice, open a PR against `CLAUDE.md`
and update the matching entry here.

---

## Rule 0 — Fail Loud

The single most important rule in the contract. Silent failure is the biggest risk of AI
collaboration — errors get smuggled into production. Better to be noisy about uncertainty
than quiet about delivery.

## Rule 1 — Pick a Side, Flag the Other

"Average" code that satisfies two contradictory standards is harder to maintain than
either original — it leaves future engineers permanently unsure which direction is
correct.

## Rule 3 — Think Before Coding

AI's most common failure mode is filling in blanks without confirmation. Current models
already state assumptions and stop when confused, so the rule keeps only the stricter half:
when a request has several reasonable readings, the user picks one, not the model. By
default a model decides low-stakes ambiguity itself.

## Rule 4 — Simplicity First, With Room for Reasonable Preparation

Over-engineering is AI's most common side effect when writing code. But forbidding
abstraction outright kills legitimate architectural preparation. "Known vs imagined" is
the dividing line.

## Rule 5 — Surgical Changes, With Disclosure

Surgical changes keep PRs clean and reviewable. But pretending you didn't see it lets
technical debt accumulate forever — disclosure is the necessary compromise.

## Rule 6 — Goal-Driven Execution

Strong success criteria let AI loop independently to completion. Weak criteria ("make it
work") require constant clarification. Planning a multi-step task is what the task list
already does, so the rule keeps one instruction that is not the default order: reproduce a
bug with a failing test before fixing it. The failing test proves the fix addresses the
reported bug and not a neighbouring one. A red that was forced by editing code or a
fixture proves that only when the edit took effect: an edit that never landed leaves a
test failing for some other reason, which then passes for "bug reproduced". Hence the
diff against a pristine copy.

## Rule 7 — Tests Verify Intent, Not Just Behavior

When you tell AI "write tests and make them pass", there are two mathematical paths to
success — actually verify business logic (right path), or write empty tests that always
pass (wrong path). This rule is the structural defense against reward-hacking.

## Rule 8 — Match Conventions, Surface Anti-Patterns

Blind compliance lets AI propagate bad habits. But unilateral "improvement" fragments
style and breaks team consistency. Surfacing without acting is the lowest-impact
compromise. Following the existing convention is default model behaviour, so the rule
states only the exception.

## Rule 9 — Use the Model Only for Judgment Calls

AI is good at interpretation work, not guarantee work. Putting AI in the wrong slot makes
systems hard to debug and hard to trust.

## Retired: Rules 2 and 10

Both restated what the harness and current models already do (2026-10-17, #40), and a
sentence that restates the default pays context load on every agent run to say nothing
(`WRITING-FOR-AGENTS.md`, No-ops). Rule 2 (Read Before You Write): Claude Code's Edit tool
refuses a file not read in the session, and reading callers before changing an interface is
default behaviour. Rule 10 (Checkpoint After Every Significant Step): the task list tracks
done and remaining work where the user can see it, Rule 0 reports what was verified, and
inside the factory every `/feat-*` step is a checkpoint. The numbers are not reused, so
references to Rules 5, 7 and 9 elsewhere stay valid. If a retired behaviour regresses,
restore it as a paired guardrail.

## Context Health — phase boundaries

Three generations of this section, and why it landed where it did:

1. **Hard token budgets** ("4000 tokens per task") — unenforceable, because the model
   cannot reliably count its own usage. They became performative.
2. **Distress signals → `/compact`** — observable triggers, but the prescription treated
   the symptom with the one tool that destroys evidence. Compacting mid-diagnosis is how
   you get a session that is confidently wrong about whatever the summary flattened.
3. **Phase boundaries (current)** — the decision moves to the seam between chunks of
   work, and walks an ordered ladder. It uses structure the factory already has: the
   artifacts dir is the standing handoff, the builders are the subagents, Implementation
   slices are the splitter. `/compact` is reserved for the case nothing else covers.

The signals survived from generation 2, demoted from triggers to symptoms — they are
still the things the agent can actually observe.

## EXPLORE Mode

Exploration needs *more* honesty than production work, not less: a misleading prototype
conclusion poisons every decision built on it. That is why Rules 0, 1 and 9 cannot be
switched off in any mode, while the test and scope discipline can be.

Promotion from prototype to production is an explicit decision, not a silent upgrade —
hence the exit procedure that makes the agent list what it skipped.

## Why the factory is always Default Mode

The factory is for features the team has committed to ship. Prototype / spike / POC work
does not go through `/feat-*` at all. This resolves the only real tension between this
contract and the pipeline: Rule 7's test discipline always applies inside the factory,
and EXPLORE Mode never reaches it.

---

## Provenance

Rules adapted from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
and [forrestchang/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills),
layered for our team's needs. The pipeline's grill / slices / smells / prompt-style
material comes from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) — see
"Pocock provenance" below.

---

# Factory mechanisms

## Why commands + hooks, not a natural-language orchestrator
- **Order** = a human invoking discrete commands, not a model deciding the sequence.
- **Scope** = hooks (`scope-track.sh`) hard-block writes; a `tools:` list is only a hint.
- **Loop** = `/feat-fix` increments `retries` and stops at `loopMaxRetries` (default 3).
  Re-entry after a stop is itself a command (`/feat-unblock`), never a silent state edit.
- **Hand-off** = files on disk: cheap, reviewable, resumable — never re-pasted context.
  Each subagent starts with a fresh, isolated context and shares only the filesystem.

## Blocked handling
`/feat-fix` increments `retries` BEFORE checking, so with `loopMaxRetries = 3` the 1st–3rd
runs fix and the 4th stops. At the cap it writes the open findings, sets `blocked`, and
removes `.active` so the human regains normal editing. `retries` persists, and nothing
used to reset it: after a manual fix the next `/feat-fix` computed `4 > 3` and re-blocked
at once. `/feat-unblock` is the audited way back — it shows the evidence, records how the
block was handled in `unblock.md` (the distiller later reads the human's own diagnosis),
and resets the budget. Blocks are often spec problems rather than code problems, so a
second block on the same feature pushes the human upstream (revise the ⏸ gates, or split
the slug) instead of resetting again. Distill-before-unblock keeps open findings in the
Watchlist while the trail is warm. Unblocking stays outside any `/goal` loop: it is a
judgment call, not a convergence step.

## Routing, refusals, memory and convergence
Called the "Fable 5 addendum" until 2026-10, when every current model ran it and the label
was dropped.
- **Model routing.** The main session carries the expensive model; every factory agent is
  pinned to `sonnet` in its frontmatter, with the reason in a comment beside it. The
  validator's value is independence (a different context), not cheapness; the
  test-verifier writes real tests, so it is an author, not a Haiku-grade grader.
  Security-sensitive work (an Off-Limits area) is the most classifier-prone: switch that
  builder to `model: opus` for the feature, or keep the work outside the factory.
  **Routing overrides**, for troubleshooting:
  - Order since Claude Code v2.1.251 (inside the 2.1.295 floor the hooks need): the Agent
    call's `model` parameter, then frontmatter `model:`, then `CLAUDE_CODE_SUBAGENT_MODEL`,
    then the main session's model. The env variable reaches no factory agent, so the
    template sets no env pin.
  - Two overrides beat the frontmatter. `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+,
    in the shell or in `env` at any settings scope) puts every agent on
    `CLAUDE_CODE_SUBAGENT_MODEL`, or on the main model when that is unset. A `model` the
    orchestrating session passes on an Agent call wins too; no command passes one, and it
    stays unguarded until a run shows it.
  - `sonnet` is an alias, so no version needs bumping. A cloud provider may map it to an
    older Sonnet; `ANTHROPIC_DEFAULT_SONNET_MODEL` redirects it.
  - Symptom: `/usage` shows no Sonnet, or a model the order above does not explain. Check
    `echo $CLAUDE_CODE_SUBAGENT_MODEL_FORCE` and the `env` key of `~/.claude/settings.json`,
    `.claude/settings.json` and `.claude/settings.local.json`.
- **Classifier refusals.** A loop that cannot tell "the classifier said no" from "my code
  is wrong" burns its retry budget rephrasing a refusal — hence the separate token, the ⛔
  heading, and `blocked-classifier` outside the retry count. The API's fallback to another
  model is opt-in, not automatic.
- **Memory layer.** `MEMORY.md` holds verified facts, general rules, and a dated
  Watchlist. `/feat-distill` closes a feature — after `/feat-docs`, straight after a clean
  validate, or after a block (open findings go to the Watchlist, never to General rules).
  Only evidence-backed entries, capped near 150 lines, English, version-controlled: review
  its diffs like code.
- **Prevention pass (2026-10).** Each fixed failure is asked "what would have caught it
  earlier?" A mechanical pattern written as a General rule only asks a model to re-derive
  the same call on every future diff, and spends memory's line budget doing it; a lint
  rule or hook pays once, and `quality-gate.sh` then runs it in every build step and inside
  `/feat-ship`. So mechanical lessons become proposed checks (the distiller cannot edit
  config, so a human adds them, tracked as `check pending`), and General rules keep the
  judgement calls. The validator reads General rules because review is where standards
  belong: the builders carry the most context pressure, the reviewer the least. A blank
  `lint`/`test` command is itself a Watchlist entry, since the gate silently skips it.
  The validator also reads `check pending` entries: until the human adds the check, the
  lesson would otherwise sit where no reviewer looks, leaving mechanical lessons less
  guarded than judgement calls. Once the check exists the distiller removes the entry,
  and the gate takes over from review.
  Adapted from upstream `retro` (v1.3.0) and v1.3.1's "fix, then ask what would have
  prevented it".
- **Convergence loop.** `/feat-ship` + `/goal` automates only the mechanical tail; the two
  ⏸ checkpoints stay human. The goal text follows three constraints: every condition is
  provable from output shown in the transcript (the evaluator, default Haiku, sees only
  the conversation); it carries its own turn cap (`/goal` has no hard iteration limit);
  and it names `blocked`, `blocked-classifier` and ⛔ as goal-cannot-be-met, so a refusal
  or a capped loop ends loudly. `loopMaxRetries` stays the binding stop.
- **Retro-driven efficiency pass, batch 1 (2026-12).** Eight `/feat-retro` reports from two
  production repos showed the same costs recurring, and none of their candidates had been
  applied between runs.
  - `quality-gate.sh` runs a phase and command pair once per invocation. Tracks that share
    a build file (one solution, one `package.json`) otherwise repeat the same typecheck,
    lint and suite under `all`. Matching is on the exact command string, so overlapping but
    different commands still run, and the skip notice keeps the gate output honest.
  - The validator keeps its read-only toolset: its value is a different context, and a
    shell would let it grade by re-running the builders' own commands. The orchestrator
    pastes the change set (`git status --short`, `git diff --stat <base>`) instead, so the
    Scope check rests on the real file list, not on the builder's account of it. A repo
    on neither `develop` nor `main` sets `baseBranch` in `project.json`.
  - `CONVENTIONS.md` names the readers of `MEMORY.md`. Step agents that read it whole
    repeated what `/feat-research` had already selected into Prior knowledge, and the cost
    grows with the file (about 150 to 360 KB per feature in the reports). A split by
    subsystem was left out: it touches seven command and agent files and the distiller's
    write target.
  - The distiller, spec-writer and story-writer gain `Edit`. A whole-file rewrite of
    `MEMORY.md` forced the orchestrator to diff it by hand to prove no entry was lost.
- **Retro-driven efficiency pass, batch 2 (2026-12).** `/feat-ship` could not converge on a
  story with a criterion no agent can run (a run in the real environment) or one the docs
  step owns, because the printed goal required every criterion to pass. Five of the eight
  reports saw it; each cost a refused goal and a second full gate, or dozens of stop-hook
  re-prompts.
  - The story tags each criterion `[T]`, `[M]` or `[D]`. The tag is set in the story, which
    a human approves at the ⏸ gate, and only the tag can make a row `PENDING-HUMAN` or
    `DEFERRED-TO-DOCS`. A builder or verifier therefore cannot close the goal by relabelling
    a criterion it failed to meet (Rule 7), and either state on a `[T]` row is a 🟠 finding.
  - `/feat-docs` closes the `[D]` rows after the doc-writer, which has no shell by design
    (scope `userdocs`). The orchestrator runs the optional `docsTest`, because a docs test
    that pins prose is how a wording change fails a gate. It is a manifest field and not the
    track's test command: the full suite takes minutes, and the pinning tests are a small
    subset.
  - A goal line pasted as text is not a set goal, so step 2 waits for `Goal set:`. Words
    after the slug are a note to the run.
- **Retro-driven efficiency pass, batch 3 (2026-12).** Builders and the verifier hold `Bash`
  for builds, tests and git. In the reports, some edits reached repo files through Bash
  (`sed -i`, heredocs), which skips the scope hook that watches `Edit` and `Write`. Each
  agent now states the split once in positive form. A tool-list change was rejected: the
  agents need `Bash`, and a bulk transform is sometimes the right tool, so it stays allowed
  and is listed in the report where the human reads it.
- **References.** Motivated by 0xCodez's self-improving-agent thread
  (https://x.com/0xCodez/status/2065089060104720776) and its BlockTempo zh-TW translation
  (https://www.blocktempo.com/self-improving-agent-fable-5-2/). Inspiration, not
  specification: every product-behaviour claim was re-verified against Anthropic's
  official documentation before adoption.

## Maintenance commands
- `/feat-recomment`'s `--check` is deliberately not wired into `quality-gate.sh`: comment
  style is not a build failure. The script only reorders lines, so the migration diff is
  mechanical and reviewable, and it refuses a dirty tree so the change lands as one commit.
- `/feat-sweep` reports shallow modules only; the smells baseline stays with the
  validator, on per-feature diffs. Cadence is the human's; no step prompts for it.
- `/feat-retro` reads session transcripts, which no feature artifact records: a file the
  agent searched for fourteen times leaves no trace in `verification.md`, so `/feat-distill`
  cannot see it. It is user-invoked and report-only because an agent that reflects on its
  own runs unprompted tends to nitpick and drift; the human picks what to apply. It
  keeps no Watchlist entries, so MEMORY.md keeps its single writer; the committed
  report's git history is the trend. It reads the session's gate output instead of
  re-running checks, so it stays read-only.
- The validator's **Merge danger** section sits outside the 🔴/🟠/⚪ scale on purpose: an
  open 🟠 sends `/feat-validate` to `/feat-fix`, fails the `/feat-ship` goal and stops
  `/feat-distill`, while a one-way door (a migration, say) is a property of the change,
  not a defect to fix. It is surfaced to the human instead.

## Pocock provenance
Adapted from mattpocock/skills (MIT), verified against the repo and the author's own posts
(2026-07) before adoption: the grill step, Implementation slices, the validator's smells
baseline and deletion test, and the prompt-style rules.
- v1.2.0 re-sync (2026-08): grill moved to round-by-round frontier interviewing; the cache
  test joined the prompt style; the smells baseline grew 8 → 12; Context Health was
  rebuilt around the phase-boundary ladder (continue → clear → hand off → subagent →
  compact).
- v1.2.3 re-sync (2026-09): Evidence & redaction, from `diagnosing-bugs`' Redact section —
  the transferable part is redact-before-you-show, which pasted evidence makes
  load-bearing the same way.
- `/feat-sweep` (2026-09) from `improve-codebase-architecture`; `/feat-epic` (2026-09) from
  `/wayfinder` as read on main 2026-09-20 — kept the destination, map-as-index, decision
  tickets, blocking frontier, fog of war and plan-don't-do; dropped the issue tracker,
  ticket claims, and the `task` type.
- `writing-for-agents` re-sync (2026-09-20): `WRITING-FOR-AGENTS.md` now carries the full
  current reference (context pointers, the two loads, the information hierarchy,
  completion criteria, sprawl, single source of truth, sediment), disclosed behind a
  pointer instead of imported.
- v1.3.1 re-sync (2026-10): the prevention pass in `/feat-distill` and the validator's
  memory-rules check, from `retro`; the grill round's `---` separator; the
  user-invoked-skill invariant, applied as "commands tell the human the next command";
  the frontmatter-quoting and punctuation lines in `WRITING-FOR-AGENTS.md`.
- Deliberately NOT adopted: CONTEXT.md (covered by MEMORY.md plus per-slug decisions.md,
  keeping the single writer; upstream renamed it GLOSSARY.md in v1.3.0), the setup skill
  (covered by `/feat-init` + `project.json`), and v1.2.3's harness-portability pass — this
  template is Claude Code only by design, since model routing, hooks and `.active` are
  Claude Code mechanisms. From v1.3.x: `implement-spec` (parallel worktrees merged by a
  subagent conflict with the human-commits rule and the single per-feature `state.json`;
  `/feat-epic` already splits large work into features), `pr` as a factory step (the
  upstream skill runs beside the line, see README), and the repo-wide em-dash sweep (new
  English lines follow the punctuation rule instead).
- v1.3 `retro` and `pr` re-read (2026-10-18): `/feat-retro` takes `retro`'s environment
  categories that the distill prevention pass does not cover (navigation, tool economy,
  no-ops, information access) plus "a configured check that is broken or unwired";
  the validator's Merge danger takes `pr`'s door and blast-radius call. Still not
  adopted: `implement-spec`, and a factory-written PR body.
- `implement-spec` applied to `/feat-epic`'s hand-off (2026-10-18), building the features
  with no `after:` in parallel worktrees: not adopted. Only build through fix would run
  in parallel, since grill and the ⏸ story/spec gates stay sequential and human, so little
  time is saved. It would add worktree handling, conflicts between feature PRs, and one
  MEMORY.md per worktree, which breaks its single writer. Sequential order also lets each
  feature's research read the previous feature's merged code and lessons. Revisit when an
  epic has many independent features and build time is the measured bottleneck.
- v1.3.2 re-sync (2026-11-13): the grill round's "yes accepts the recommendation" wording,
  from `grilling`; the validator's standards list, from `code-review` (the repo's own
  `CODING_STANDARDS.md` or `CONTRIBUTING.md` used to go unread, so a change could break a
  written rule and still pass Conventions); the forced-red diff in Rule 6, from
  `diagnosing-bugs`. The smells guardrail follows the standards list, so Conventions and
  Code smells cannot rule differently on the same line. Not adopted: "start each subagent
  in a fresh context window". Claude Code's Explore and every factory agent already start
  in a fresh context, so the sentence would change no run here. Also not adopted, because
  the factory has no matching step or they were declined before: the changes to
  chief-of-staff, teach, handoff, implement, to-tickets, wayfinder, the tracker
  templates, setup-matt-pocock-skills and wizard.
