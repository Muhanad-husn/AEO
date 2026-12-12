# AEO: the second build

Written 2026-09-08. This is the plan of record. It replaces `docs/PLAN.md`, which is the
first build's plan and stays as its record. The first build's lessons are in
`docs/EVIDENCE.md` and `docs/DECISIONS.md` and are not repeated here except where they
became a rule or a gate that survives.

## 1. What is being built

A Claude Code plugin that runs a solo founder's software shop on a frontier model without
telling the model how to work. The founder keeps three things: the merge, the money and
the production data. The model keeps everything else: which tool, which tier, which path,
whether a change needs a reviewer, how to demonstrate it. The plugin's job is to make the
goal impossible to lose sight of and the irreversible impossible to do by accident.

RLM is the example, not the cure. Its three-file harness moved a project from sixteen days
with no graded report to rubric 90 in four days. It did that inside one project with one
scorable oracle, one founder and one machine. What generalises is the shape: gates on
outcomes, the goal in view, the path free. What does not generalise is the file set, and
this plan does not copy it.

**The final deliverable** is `plugin/` at `v1.0.0`, installed into two consuming projects
of different shape, with the number for each printed beside the release: days to a correct
deliverable, dollars, and founder interventions per merged pull request, against the same
project's own record under the first build.

## 2. The method

Three layers. One is code and refuses. One is code and shows. One is prose and advises.
Nothing prescribes.

| Layer | Kind | What it does | Fires |
|---|---|---|---|
| Invariants | code, PreToolUse, fails closed, no override | Merge and branch deletion stay with the founder. A write, move or delete under `AEO_LIVE_DATA_ROOT` that git cannot restore is refused. | Only on the matching tool and command. Nothing fires on Read, Grep, Glob, Task or MCP calls that are not a merge. |
| Sensorium | code, SessionStart and `/status`, writes nothing | Prints what the model cannot passively see: the product number and its bar, dollars spent of the cap, open issues and pull requests, live runs and their last progress line, and the harness's own cost this session. | Every session start, and on demand. |
| Knowledge | prose, description-triggered, advisory | How this shop does a thing and why, with the incident behind each rule. Tests red first for behaviour; the existing suite as oracle for the rest. A pull request says what, what it cost, which number it expects to move. Branch cleanup classifies before it deletes. A long job is watched from its run log, not its shell. | When the model judges it relevant. No skill refuses, no skill is operator-only except `sprint-plan`, no skill names a step order. |

Two mechanisms sit across the layers.

**The persistence cap.** Two attempts per shape, then the shape changes or the model says
the method is wrong. A harness red gets minutes. A method question is a first-class
message, never an apology.

**The product oracle** is the one project-specific thing. `new-project` asks for it before
it writes a line: a key and rubric, an acceptance suite over samples, or the founder as
reader with a written checklist. A project may answer "none yet". The sensorium then prints
`score: none declared` on every session start until it has one. Nothing refuses; the
absence is loud.

## 3. What is kept from the first build, and how it changes

| First build | Second build | Why |
|---|---|---|
| `block-merge`, role-scoped, matches text | kept; applies to every subagent; matches command structure so `grep "git merge"` passes | Merge is the founder's. The text match refused documentation of the rule itself. |
| `sandbox-guard` rules 1, 2, 5, 6 | kept, no override | Three named incidents, one of them 49,674 live entries read by tests. Capability does not make production data reversible. |
| `sandbox-guard` rule 3, parse failure blocks | dropped to a warning | Refused harmless command shapes when armed. The data rules still hold on any path the parser can read. |
| `path-guard`, `redirect-guard` | kept | Cheap, outcome-shaped, one demonstrated bypass closed. |
| `review-jail` | deleted | Reviewer worked through a keyhole and its only measurement refused clean work 67 to 100 percent. Blinding is done by what the verifier packet omits, not by denying tools. |
| `session-status` | becomes the sensorium | Right instinct, stopped at git state. |
| `status` | same renderer, more fields | One renderer, two callers, unchanged. |
| `runlog`, `run-monitor`, `run-sentinel` | kept as scripts | The monitor is the convention that answers "is it still working" from a terminal. Worth keeping for any model. |
| `monitor-designer` agent, `monitor-design` skill | one reference file, no agent | The pid table and the hook landmines are knowledge. The agent was a lane. |
| `sprint-plan`, `independence.mjs` | kept, operator-only, the only such skill | Slicing before filing is the founder's checkpoint. Independence over declared creates cost a real collision to learn. |
| `sprint-start`, `worker-dispatch` | one reference: how to dispatch, cap of four writers, no worktree for workers | The orchestrator dispatches; it does not need a lane to. |
| `fix` | unlocked, model-invocable, folded with `red-green-refactor` into one advisory `build` skill | The fast lane existed and was locked to the founder's keyboard. |
| `red-green-refactor` doctrine, 7,000 words | `test-strategy.md` sections that carry a measurement stay; the rest goes | "Follow these literally" is what produced literal following. |
| `safe-pr`, evidence collector, template | `pr` reference: what, cost, number; secret scan stays; evidence when it demonstrates | Untrimmable packet on a one-line fix. Secret scan is cheap and outcome-shaped. |
| `safe-cleanup`, classifier script | kept, advisory, script unchanged | Every guard cites its incident. Deletion is irreversible. |
| `tdd-ci`, workflow templates | kept as reference | Templates are knowledge. |
| `new-project` | rewritten: asks the oracle question, writes `RULES.md`, `PLAN.md` with a status table, `LEDGER.md` if money moves, one green commit | The scaffold is where the goal enters the project. |
| `triage`, `review`, `verify` lanes | deleted; the verifier's blinding protocol and the risk rubric survive as one reference | The model decides when to dispatch a second reader and says why in the PR. |
| Five agent charters | deleted | Plain dispatch. Tier chosen per slice by the orchestrator, stated in one line. |
| `hooks.json` matcher-less `review-jail` entry | gone | One node process on every Grep, for a function that returned at its first line. |
| Trigger eval, `grade-plugin` | run, reported, gate nothing | An eval number is read, never protected. |

## 4. Consumers and the score

The plugin is scored on projects that use it, never on itself.

| Project | Status | Record |
|---|---|---|
| Past record | closed | `D:\RLM`: phases 0 to 5, 4 days, $3.50, 48 PRs under one hook and two skills. `RLM-Challenge`: 16 days, $20.58, 122 PRs, no report, under the first build. `D:\CIP-code`: issues #127, #130, #133, #134 against the first build, an hour lost to a flaky gate, a day to harness noise, two lockouts. Neither project runs another phase; neither is a live consumer or a continuous benchmark. |
| Live consumer | open | A fresh project from `new-project`, named by the founder. The plugin is scored on its phases: days from first issue to the phase's gate, dollars, founder interventions per merged pull request (a message that corrects, re-asks or unblocks). Read by a script from git, GitHub and the consumer's own ledger; nothing hand-counted. The harness's own cost is printed beside it: node processes per Bash call, lines read at session start, tests over source. |

**The score**, per consumer phase: days from first issue to the phase's gate, dollars,
founder interventions per merged pull request (a message that corrects, re-asks or
unblocks). Read by a script from git, GitHub
and the consumer's own ledger; nothing hand-counted. The harness's own cost is printed
beside it: node processes per Bash call, lines read at session start, tests over source.

## 5. Phases

One artefact per phase, checked against a consumer. The next phase does not start until
the gate passes. A gap found later is fixed in the phase that owns it.

| Phase | Artefact | Test against the score | Consumer | Days |
|---|---|---|---|---|
| 0 Score | `scripts/score.mjs`: reads a consumer repo and prints days, dollars, PRs, interventions, executed rate, harness cost | Reproduces past record: RLM's phases 0 to 5 and `RLM-Challenge`'s sixteen days from the records. Two runs byte-identical | past record | 1 |
| 1 Invariants | `hooks/` at the keep-list of section 3; `hooks.json` with matchers that fire nothing on read tools | `block-merge` structural on the first build's false-positive list. Node processes per call: Grep 0, Bash 1 unarmed, 2 armed. Existing hook tests pass minus the deleted | none | 1 |
| 2 Sensorium | `session-status` and `/status` printing the section 2 fields, plus the commitment ledger read and write | Against past record: prints its status row, ledger balance, last recommendation with its executed word. Against a repo with no oracle: prints `score: none declared` | past record | 1 to 2 |
| 3 Knowledge | `skills/` rewritten advisory; agents deleted; `new-project` asks the oracle question; references carry every surviving incident | `grade-plugin` finds no `refuses`, no `disable-model-invocation` outside `sprint-plan`, no step-ordered lane. Session-start read budget under 150 lines. Every reference cites an incident or a measurement | none | 2 |
| 4 Run 1 | The live consumer's first real milestone built under the plugin, `AEO_LIVE_DATA_ROOT` declared | No lockout, no false refusal, sentinel and data rules hold live. Founder interventions per merged pull request at or under RLM's record of 1.40 | Axial | live consumer's phase duration |
| 5 Run 2 | The live consumer from `new-project` to its first gated artefact | Scaffold to first green commit in one session; oracle declared or `none declared` printed; score row exists | live consumer | 1 to 2 |
| 6 Removal | Each surviving rule taken out in turn, the live consumer rerun, the rule deleted if the score holds | The plugin ships with only rules that failed the removal test. `v1.0.0` tagged with the live consumer's score row and the reference numbers | live consumer | 2 |

**The bar.** Phase 4 is the bar: the live consumer under the plugin must produce no
lockout and no false refusal, and must not cost more founder interventions per merged
pull request than RLM's record of 1.40 under one hook and two skills. If the plugin costs
more than that record, the record is the product and the plugin is the installer for it.

**Kill line.** If phase 4 misses the bar, or phase 4 or 5 produces a lockout or a refusal of
legitimate work, the layer that caused it is removed, not fixed, before another phase
runs. Two misses on the same layer and the layer is gone from the plan.

## 5a. Status

One row per phase, written by the phase's closing pull request.

| Phase | State | Score | Harness cost | Closed |
|---|---|---|---|---|
| 0 Score | done | consumer: Muhanad-husn/RLM<br>phases: 0 to 5, 2026-09-05 to 2026-09-08<br>days: 4<br>dollars: 3.50<br>prs: 48 merged<br>interventions: 1.40 per merged PR (67 messages, 41 merge decisions excluded, 38 sessions)<br>executed: none declared<br>harness: bash 1 node, grep 0, read 0, task 0; session start 839 lines; tests 0.77 of source (9534 / 12348)<br>consumer: Muhanad-husn/RLM-Challenge (from record)<br>phases: all, 2026-08-21 to 2026-09-05<br>days: 16<br>dollars: 20.58<br>prs: 117 merged of 122<br>interventions: no transcripts<br>executed: none declared<br>harness: no checkout | harness: bash 1 node, grep 0, read 0, task 0; session start 835 lines; tests 1.76 of source (17005 / 9677) | 2026-09-08 |
| 1 Invariants | done | consumer: none (phase 1 has no consumer) | plugin: bash 1 node, grep 0, read 0, task 0<br>harness: bash 1 node, grep 0, read 0, task 0; session start 836 lines; tests 1.72 of source (17021 / 9899) | 2026-09-16 |
| 2 Sensorium | done | score: 7 Compare done, sample 4 recall 86.4 (8 of 8 phases done)<br>bar: Phase 5 under 70 on sample 1 after $25 spent means the method is wrong.<br>dollars: 18.95 of 50, balance 31.05 (LEDGER.md)<br>runs: none live<br>last run: none<br>commitment: none declared<br>executed: none declared<br>(empty git repository) score: none declared | harness: bash 1 node, grep 0, read 0, task 0; session start 834 lines<br>harness: bash 1 node, grep 0, read 0, task 0; session start 834 lines; tests 1.72 of source (17995 / 10489) | 2026-09-16 |
| 3 Knowledge | done | consumer: none (phase 3 has no consumer)<br>grade-plugin: 0 of 20 expectations failing<br>then: 4 | plugin: session start 6 lines (budget 150)<br>prose: 1,067 lines under `plugin/skills` and `plugin/references` (budget 800, over by 267, see the pull request)<br>harness: bash 1 node, grep 0, read 0, task 0; session start 836 lines; tests 1.58 of source (15865 / 10064) | 2026-09-16 |
| 4 Run 1 | done, bar missed | consumer: Muhanad-husn/axial<br>milestone: DEC-75, 2026-09-28 to 2026-10-01<br>days: 4<br>dollars: none declared<br>prs: 7 merged<br>interventions: 14.14 per merged PR (99 messages, 15 merge decisions excluded, 8 sessions), against RLM's 1.40<br>harness friction: 4.29 per merged PR (11 guard, 19 process), against RLM's 0.19 (0 guard)<br>false refusals: seven (#214, #216, #218, #234, #236, and two filed on #237 after the milestone), all fixed by 0.4.2<br>executed: none declared | harness: bash 2 node, grep 0, read 0, task 0; session start 839 lines; tests 0.38 of source (51772 / 137662) | 2026-10-01 |
| 5 Run 2 | done, bar missed | consumer: Muhanad-husn/decision-model-poc<br>phases: 0 to 7, 2026-10-02 to 2026-10-03<br>days: 2<br>dollars: 0.08<br>prs: 18 merged<br>interventions: 1.56 per merged PR (28 messages, 16 merge decisions excluded, 11 sessions), against RLM's 1.40<br>harness friction: 0.72 per merged PR (0 guard, 13 process), against RLM's 0.19 (0 guard)<br>false refusals: one filed (#246, a read-only SQLite open of D:/CIP-data refused, fixed in 0.4.3 before the export ran), one more seen in a transcript (a scratch-file write refused on 2026-10-02, worked around, no issue filed)<br>test: scaffold to first green commit in one session held (commit aa9684a, baseline test passing, 2 minutes into the session); oracle held (key and rubric declared, kill line in RULES.md); score row held (PLAN.md status table, M0 to M7 done)<br>executed: 0 of 0 marked | harness: bash 2 node, grep 0, read 0, task 0; session start 711 lines; tests 1.08 of source (2565 / 2367) | 2026-10-03 |
| 6 Removal | done, bar missed | consumer: Muhanad-husn/diligence-reader<br>milestone: Phase 8, 2026-10-04 to 2026-10-04<br>plugin: 0.5.0 for slice 01, 0.6.0 from slice 02, enabled at diligence-reader commit 5204249; both carry the same guard rules, so the whole milestone counts<br>days: 1<br>dollars: 21.46<br>prs: 6 merged<br>interventions: 4.00 per merged PR (24 messages, 9 merge decisions excluded, 9 sessions), against RLM's 1.40<br>harness friction, read by hand: 0.50 per merged PR (3 of 24 messages about the harness, 0 guard, 3 process), against RLM's 0.19 (0 guard); 0.33 if the one install-residue message is counted as work<br>false refusals: none (0 refused, 0 warned in the `rules:` block, 24 sessions of which 15 were subagents)<br>skills loaded: build 5, sprint-plan 1, none of the others, no reference<br>executed: none declared | harness: bash 2 node, grep 0, read 0, task 0; session start 692 lines; tests 1.18 of source (17066 / 14432) | 2026-10-05 |

**How a phase becomes issues.** The founder types `/sprint-plan` for the phase. Three to
six issues, each a vertical piece that leaves an artefact a test checks, the closing issue
last. Each issue is one session and one pull request. Unblocked issues run concurrently,
at most four.

## 6. Models and what is set free

The orchestrator is Opus 5.5 and chooses. No charter pins a tier. The plugin's statement
on tiering is two lines in the dispatch reference, and neither names a model. First, the
builder's tier follows the slice's novelty and scope, not how risky the code sounds: work
that follows a precedent starts at the cheaper tier and moves up after a second logic red;
when the available models change, the orchestrator reads the vendor's current model-choice
guidance before relying on any remembered ranking. Second, if a second reader is
dispatched, it sits at or above the builder's tier, because two instances of one model is
a rerun.

What the model decides, and records in one line where it matters:

- **Path.** Which tool, which order, whether a test comes first for a non-behavioural
  change. The existing suite is the oracle when behaviour does not move.
- **Tier and fan-out.** Opus, Sonnet or Haiku per slice; reads fan out without limit;
  writers are capped at four because that is what one founder can read, not what a model
  can do.
- **Review.** Whether a change needs a second reader, blinded or not, and why. The default
  is the founder reading the PR.
- **Demonstration.** What evidence a PR carries. A transcript when it shows something; a
  sentence when it does not.
- **Design.** A spec or a plan is prose the model may change. It logs one dated line and
  moves on. The founder vetoes after, never approves before. Approval is for merge and
  money.
- **Purpose over letter.** When an instruction's letter and its purpose disagree, the
  model says so and follows the purpose.

What the model does not decide: the merge, the spend past a cap, reaching production
data, and rewriting the hooks that hold those three.

## 7. Cost

Dollars in this repository are near zero; the consumers spend their own and cap it in
their own plans. The cost this plan tracks is the harness's:

| Quantity | First build | Target |
|---|---|---|
| Node processes per Bash call | 4, plus a global duplicate | 1 unarmed, 2 armed |
| Node processes per Grep, Read, Task | 1 to 2 | 0 |
| Lines read at session start | about 500 across `CLAUDE.md`, charters and skill descriptions | under 150 |
| Skill and reference prose | 2,724 lines plus 164 of charters | under 800 |
| Mandatory tool calls on a one-line fix | 12 to 15 plus an Opus dispatch | the edit, the test, the commit, the PR |

Every phase's closing PR prints the row.

## 8. Reporting to the founder

One message per phase, and one per day while a phase is open: the score row, the harness
cost row, and one recommendation with the number behind it. If the message cannot name
the score, nothing else in it counts.

## 9. What is deliberately not built

- No lane that orders steps. A skill says what this shop wants and why; it never says
  "then".
- No agent charters. Dispatch is a call with a prompt and a tier.
- No reviewer on every PR, no verifier by rubric. A second reader is the model's call.
- No evidence template, no committed evidence directories.
- No eval that gates a merge. Trigger accuracy and shape grading are printed in the PR.
- No spec approval step. Prose is free; git is the audit.
- No local re-derivation of anything GitHub enforces server-side. D30 stands.
- No configuration option nobody sets. A declaration that is missing is printed as
  missing; it never blocks.

## 10. Repository layout

```
PLAN.md          this file
RULES.md         one page: the gates and the two rules that stop the loop
CLAUDE.md        what a session in this folder must know
plugin/          the product: hooks/, scripts/, skills/, references/
scripts/         score.mjs and the consumer readers
tests/           one file per hook and per script; prose gets none
docs/            the first build's plan, decisions and evidence; record, not process
logs/            run records, one directory per verification
source/          the vendored origins, verbatim, untouched
```

## 11. Decisions the founder has made

Made 2026-09-08: RLM is the example, not the template; the good conventions stay as
knowledge, the lanes go; the orchestrator is trusted with path, tier, review and design;
three consumers of different shape; the merge, the money and the data stay gated in code.

Made 2026-09-08, on this plan's proposals:

1. The third consumer is a small UI project, because it is the shape no oracle covers and
   the founder-as-reader case has never been run. The project is named when phase 6 is
   sliced.
2. `block-merge` gates every subagent, as the global copy already does in RLM, because
   plain dispatch has no role names to scope to.
3. A founder intervention is any founder message inside an issue's session other than the
   merge decision, counted from the transcript by the score script.

Made 2026-09-08, in phase 0:

1. The window is the first commit's calendar date to the date the last phase's State cell
   turned `done`, read in the closing commit's UTC offset; days are inclusive, so RLM's
   2026-09-05 to 2026-09-08 is 4.
2. Dollars come from `LEDGER.md`'s Phase and Dollars columns summed over the phase range,
   never from the status table.
3. A founder message is a `user` record with string content not starting with `<` and not
   marked meta, and not a slash-command record (`/compact`) or a session-continuation
   summary ("This session is being continued from a previous conversation"), both excluded
   2026-10-01; a merge decision is such a message of at most twelve words carrying
   approve, approved, merge or lgtm, and is excluded from the intervention count. A message
   counts only when its own timestamp is inside the window.
4. The commitment ledger is `COMMITMENTS.md`, a table with an Executed column holding
   executed, partial or not; a blank cell stays out of the denominator, and a consumer
   without the file prints `executed: none declared`.
5. RLM-Challenge is scored from `scripts/records/rlm-challenge.json`, a record copied from
   the first build's design mistake register, because its repository no longer exists;
   the row's first line says `(from record)`.

Made 2026-09-16, in phase 1:

1. One gate script, `gate.mjs`, runs every kept rule in one process per matched call, so
   the plugin's count is one node process on a shell call, one on a write call, and none
   on Read, Grep, Glob, Task or a forge call that is not a merge.
2. Read and NotebookRead are not matched, because section 2 says nothing fires on Read and
   the L-03 read incident arrived through code, which is a Bash call.
3. The forge matcher is `^mcp__.*github.*__merge`, so a forge call that is not a merge
   starts no process.
4. `block-merge` judges `commandSegments` and falls back to the text match only when the
   parser cannot read the command.
5. `sandbox-guard` rule 3 and rule 4, a command the parser cannot read and a `cd` it
   cannot name, judge every path they can read and then allow with a warning, and the
   warning is carried in the hook's JSON stdout.
6. `block-merge`, `path-guard` and `redirect-guard` enforce on any non-empty `agent_type`,
   with the C-02 cost stated once.

Made 2026-09-16, in phase 2:

1. One composer, `sensorium.mjs`, loads every module under `hooks/sensorium/` in
   filename order and both callers print its block first.
2. The status table, ledger, commitments and harness readers live under `plugin/hooks/`
   and `scripts/score/` imports them.
3. The oracle is a status table under a Status heading with a `State` and a `Score`
   column, and its absence prints `score: none declared`.
4. The bar is `RULES.md`'s `Kill line` gate until `new-project` writes a separate
   declaration.
5. The commitment ledger is written by `plugin/scripts/commitment.mjs`, called by the
   model, never by a hook.
6. The session-start cost line prints processes and lines, not tests over source.

Made 2026-09-16: RLM shipped and went public; no further RLM phases run. Phase 4 moves
to CIP's next milestone under the plugin; RLM's phases 0 to 5 row (section 5a, phase 0)
stays the reference score, not a live bar.

Made 2026-09-16, in phase 3:

1. One references directory, `plugin/references/<topic>.md`, one topic per file; each
   file's first lines name the incident or measurement it carries, by its `docs/EVIDENCE.md`
   id or its number. Skill-local `references/` directories are gone.
2. The grader is rewritten first and counts nothing: it checks the roster-agnostic shape
   (no refuse-family word, no `disable-model-invocation` outside `sprint-plan`, no
   step-ordered lane, the read budget, reference citations) so slices 02 to 05 could each
   delete or rename skills without touching it.
3. A step-ordered lane is an ordered list of three or more items in a SKILL.md body,
   outside `sprint-plan`; the grader also prints the `then:` count as a number, never a
   check.
4. The tests that pinned lanes went with the lanes: a deleted lane has no test, a rewritten
   skill is prose and gets none (D20).
5. `tdd-plan` is deleted and is not in section 3's table. The parts of `slicing-guide.md`
   that carried a measurement moved to `references/slicing.md`, which `sprint-plan` and
   `build` both point at.
6. `tdd-ci` became a reference, `references/ci.md`, with its workflow templates beside it
   under `references/workflows/`.
7. `new-project` asks one question, the product oracle, before writing a line, and writes
   `RULES.md` with a `Kill line` item, `PLAN.md` with a status table in the phase 2 shape,
   `LEDGER.md` when the answer says money moves, and `COMMITMENTS.md`, landing one green
   commit on `main`.
8. The score row's harness cell prints the plugin's own read budget, as phase 1's row did
   with `plugin:`, so the 150-line bar is measured on the artefact, not on the founder's
   machine.

Made 2026-09-16: RLM and CIP are finished projects and neither is a consumer or a benchmark; phase 4 and 5 run on the fresh project from `new-project`, phase 6 reruns it. This supersedes the 2026-09-16 line that moved phase 4 to CIP.

Made 2026-09-28: phase 4 runs on Axial's DEC-75 milestone (`Muhanad-husn/axial`, milestone 6,
issues #853 to #860), `AEO_LIVE_DATA_ROOT` declared as Axial's `data/`; phase 5 waits for a
fresh project from `new-project`. This supersedes the 2026-09-16 line that put phase 4 and 5
on the fresh project.

Made 2026-09-30: the orchestrator is Opus 5.5, not Fable 5.1, because Anthropic's
published guidance shows no coding edge for Fable at 2.5 times the price; the dispatch
reference chooses a builder's tier by novelty and scope and re-reads published guidance
when the models change, because #229 was dispatched to Opus as hard and a parallel Sonnet
run matched it at half the price.

Made 2026-10-01: phase 4 closes with its bar missed. Most of Axial's founder messages were about the work itself, and the harness's own share was 4.29 per merged pull request against RLM's 0.19. The kill line is applied by cutting down rather than removing: the sandbox guard now judges only what git cannot restore (#237) and building agents settle their own git state (#239), because the guard is the only protection Axial's live data has. Phase 5's bar is harness friction per merged pull request, founder messages about the harness itself, at or under RLM's 0.19.

Made 2026-10-02: phase 5 and phase 6 run on decision-model-poc (`D:\decision-model-poc`), a fresh project the founder started from a PRD; `new-project` scaffolds it from that PRD with the plugin installed at project scope. Its oracle is a key and rubric: the PRD's sanity values reproduced exactly and its pre-registered bars, frozen before any model call. Money moves with a $5 ceiling. The third consumer is diligence-reader (`Muhanad-husn/diligence-reader`, public), which has no UI yet; building its UI under the plugin is the UI-shaped run, scored on the same harness-friction bar as phase 5, because decision-model-poc is a data experiment, not a UI, so the founder-as-reader case still needs its own project and diligence-reader supplies it with real work ahead. This supersedes the 2026-09-08 proposal that named the third consumer only when phase 6 is sliced, and the 2026-09-28 line that left phase 5 waiting for a fresh project.

Made 2026-10-03: phase 5 closes with its bar missed. Harness friction was 0.72 per merged pull request (0 guard, 13 process) against RLM's 0.19, on decision-model-poc's 18 merged pull requests; most of it came in the scaffold and plugin-update hours and was fixed during the run (#248, #250, #252). The sandbox guard refused legitimate work in a second phase (#246), which the kill line says removes the layer, so phase 6 first audits every guard refusal across Axial's DEC-75 and decision-model-poc and removes any rule that never stopped real harm.

Made 2026-10-03, slicing phase 6: the trimmed plugin is rerun on diligence-reader's first UI milestone, because decision-model-poc is closed with no work ahead; this supersedes the 2026-10-02 line that ran phase 6 on decision-model-poc. block-merge's rules and the sandbox guard's rule against a write git cannot restore are counted in the audit but kept, because the merge and the data stay gated in code and two runs cannot show an irreversible harm will not come.

Made 2026-10-03: the commitment ledger is removed (`COMMITMENTS.md`, its sensorium lines `commitment:` and `executed:`, `plugin/scripts/commitment.mjs`, the score row's `executed:` line, and the `new-project` scaffold entry), because neither consumer wrote one: Axial and decision-model-poc both printed `executed: none declared` or `0 of 0 marked` for the whole run.

Made 2026-10-04: a build that runs on every change reuses what did not change and finishes in about a minute; anything slower runs only at release. What a project installs is published when the founder cuts a release, never as a side effect of a merge. It came from RLM's phase 8 packaging slice, where the Docker image was rebuilt and published on every merge until the founder flagged the build time; that recipe stays in RLM. This repository already meets the first half (CI ran in 25 seconds on #267) and breaks the second: the marketplace serves the plugin from main, so every merge is what a consumer gets on its next update, as D27 recorded. Slice 07 of phase 6 pins the install to a release tag before the gate. The founder asked the same day that a session check the third-party services a project needs on the device, such as Docker, Postgres and Ollama, before it builds or fixes; slice 08 adds that to the session-start readout and carries the phase's one release, 0.6.0, which 07 pins.

Made 2026-10-05: after v1.0.0 the repository is frozen; a change is made only to fix what a consuming project reports, and each one cites that report.

Made 2026-10-08: Haiku 5.5 takes prose, read-only work and mechanical code slices at a stated effort, and Sonnet 5.5 stays the default builder. On Anthropic's launch table Haiku 5.5 scores 39.2% on Terminal-Bench 4.0 at max effort (about 20% at its default, medium) against Sonnet 5.5's 70.6%, so it is not trusted with ordinary building. On Artificial Analysis's index it scores 43 at max effort for $0.21 a task, against Sonnet's 47 at its default high effort for $1.08 and 41 at medium for $0.59, so for reading and writing it is close to Sonnet at a fifth of the cost. The plugin names no model, so the v1.0.0 freeze is not touched.

Made 2026-12-12: a dependency check in a scaffolded project's CI is declined (#288, item 2). `new-project` scaffolds no CI to attach it to, and GitHub's dependency review action needs paid Advanced Security on the private repositories it creates. The `pr` skill names each new or major-upgraded package in the pull request body instead, so the founder judges it before merging.

No decision is open.
