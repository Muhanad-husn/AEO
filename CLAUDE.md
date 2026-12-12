# AEO handbook

Read `RULES.md` first, then `PLAN.md`. Both are binding. This file says how a session
works here; it does not repeat them.

**What this is.** The harness repository. The first build, `v0.2.0`, was fifteen skills,
five agents, six hooks and lanes from issue to pull request. It ran `RLM-Challenge` for
sixteen days and 122 pull requests without a graded report. The RLM rebuild ran under one
page of rules, one hook and two skills, and reached rubric 90 on the reference sample in
four days for $3.50 (`D:\RLM`, `PLAN.md` section 4a). This repository is now run the same
way. `PLAN.md` records what it built: the second build of the plugin, `plugin/` at
`v1.0.3`, five skills and one gate, scored on three consuming projects. It changes when a
consumer reports a fix or the founder asks for a change. `docs/`, `logs/` and `source/` are the first
build's record: read them for the incidents they hold, never for the process.

**Who decides.** Muhanad. He merges. He wants one recommendation with the number behind
it, not an options list, and no reminders about what is uncommitted.

**How work moves.** One issue is one session and one pull request. The orchestrator
checks the agents' work: tests, acceptance criterion, prose rules, merge conflicts. When
the work is correct it presents the pull requests to the founder for approval; when it is
not, it sends the agent back. The founder merges or not. There are no separate reviewer
or verifier agents, no evidence packets, no pull request template. A pull request body says what changed,
what it cost, and which consumer number it expects to move.

**How an issue is built** (the founder's rules, 2026-09-05, carried from RLM):
1. One git worktree per issue.
2. Code is written by a dispatched agent. Sonnet 5.5 by default: a slice that follows a
   precedent or is well scoped. Haiku 5.5 at `max` effort for a mechanical slice: a
   one-file change that copies an existing precedent, such as a string, a config value or
   a test case; one logic red moves it to Sonnet. Opus 5.5 for novel logic, multi-file
   design, or security-critical code, and for any slice where Sonnet used both logic-red
   attempts. Fable is not used for code. When a new model ships, the orchestrator reads
   Anthropic's model-choice page and launch post and proposes an update to this line.
   One exception: an edit of a few lines that copies a precedent (a string, a config
   value, a version number, one sentence) the orchestrator makes itself, because two
   one-line edits handed to a Haiku builder on 2026-12-12 took about three minutes each.
   Everything larger is still written by a dispatched agent.
3. Research that spans many files or sources goes to a dispatched Haiku 5.5 agent at
   `high` effort; a lookup a few tool calls finish, the orchestrator does itself. A rule
   or a skill is code-grade prose and takes the slice's tier instead.
4. Prose gets no mechanical test. Text is read, diffed and fixed by hand. The eval scripts
   under `evals/` still run; they gate nothing.
5. A coding task starts with its behavioural tests. They are committed red; the builder
   makes them green with the minimum code; then refactor and retest.
6. Unblocked issues run concurrently, at most four at a time.
7. The founder is briefed in concise executive style: no jargon, actionable points, one
   recommendation.

**The harness: one hook, two skills, one readout, nothing else.**
- `block-merge`, at `~/.claude/hooks/block-merge.mjs`, wired in `~/.claude/settings.json`.
  It keeps merging with the founder and branch deletion with the main session, and applies to every subagent.
- `/sprint-plan`, typed by the founder once per phase. It slices the phase into issues
  under `plans/` and files them.
- `/status`, for the readout at any time. The same renderer runs at session start from
  `.claude/settings.local.json`, so every session opens on the open issues and pull
  requests rather than on a memory file's word for them.
- Not used, and not to be invoked by name or by description: the `aeo` plugin. It is off
  in `.claude/settings.local.json`. None of its lanes, agents or gates run here, and
  nothing under `plugin/` is loaded. Building is done by plain dispatched agents under the
  rules above.

**Tracking.** GitHub issues and milestones, one issue per slice. A phase's closing pull
request writes its row into `PLAN.md`'s status table. `docs/DECISIONS.md` is the first
build's log and is closed at D35; a new decision is one line in `PLAN.md`, dated.

**Tests.** `npm test` is the fast tier. A builder runs `npm run test:changed` locally:
the test files of the areas its change touches, from either tier. The whole
integration tier runs in CI only; a tier CI already ran on a commit is cited, never
re-run. A harness red gets minutes. A logic red gets two attempts.

**Releases.** Before a release, `/claude-api prompt-audit` is run over `plugin/` and
`claude plugin validate plugin --strict` passes. The release pull request bumps the
version and moves the marketplace pin, and the tag follows the merge at once.

**Worktrees and branches.** Cut from `main`, one per issue, deleted after merge. Nothing
is left behind that a later session has to classify.

**Prose.** Plain, no em dashes, certainty words inherited from the source. This applies
to code comments, commit messages and pull request bodies.

**Reporting.** What shipped, what it cost, one recommendation. One message per phase and
per day.
