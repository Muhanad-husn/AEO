# Guidance review, 2026-12-11

What Anthropic's current guidance and Claude Code's current documentation say, read from
the live pages on 2026-12-11, and whether each point applies to AEO. Part 1 is the
findings, one line each with its source. Part 2 is the audit of this repository against
them, file by file. Part 3 is the Anthropic skills and commands released since the plugin
was written, and where each could be used.

How it was read. Three research agents on Opus 5.5 fetched the pages. The Claude Code
documentation agent handed page reading to Haiku readers, so the lines AEO relies on
(marked "checked") were read a second time against the live page by a separate agent.
Claude Code on this machine is 2.1.340; the changelog was read from 2.1.288 (2026-10-02)
to 2.1.345 (2026-12-10), which covers everything since `v1.0.0` (2026-10-05).

"Applies" means the repository has the pattern. "Holds" means the guidance is relevant and
the repository already follows it. "No" means AEO has nothing the point touches.

## Part 1. Findings

### Prompt wording (all 5.x models)

- Give the reason behind an instruction instead of a bare NEVER; the model generalises from the reason. Holds: every skill states the incident behind its rule. ([best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- Soften forceful language written to fix under-triggering on older models ("CRITICAL: You MUST" becomes "Use this when"). Holds: no skill uses capitals for emphasis; the capitals in `plugin/` are section labels in code comments and one banner a person reads. ([best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- Fable 5.2 "treats an instruction that contains 'never' as absolute"; write "ask for approval before deleting files", not "never delete files", and give scope and reason. Applies: `pr` line 60 and `new-project` line 113. Checked. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- Delete cautions whose reason no longer holds; stale cautions make the model ask for approvals nobody needs. Applies: the "gates are not enforcing" banner names commit and path enforcement, both deleted. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- Instructions that ask the model to write out its reasoning in the reply can be refused (`reasoning_extraction`); remove them from prompts, skills and tool descriptions. No: nothing in `plugin/` asks for reasoning, "think step by step" or "think hard". Checked. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), [Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5))
- "Think less" lines do not work on Fable 5.2, Sonnet 5.5 or Haiku 5.5; lower the effort level instead. No: no such lines. ([Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5))
- Hard style limits are followed literally and make prose choppy; remove the ones not needed. Holds: `pr` asks for three answers "in whatever order reads best" and has no cap; `new-project` says "around 100 lines", which is a size, not a cap. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- Prefer general instructions over prescribed step plans; use numbered steps only where order matters. Holds: four skills are unordered by design and `sprint-plan` is ordered because filing after approval is an order that matters. ([best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- Stopping conditions such as "stop at the first error" block autonomous work; keep only the ones needed. Holds: the two-attempts rule changes the shape instead of stopping, and the approval stops are merge, filing issues and the remote, each with its reason. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- Approval rules should name the exact action; a broad one made the model hold back half its routine messages. Holds: `pr` says a branch push and `gh pr create` need no approval and names what does. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))

### Delegation and subagent models

- Read system prompts, skills and agent files for standing instructions to delegate and remove the ones not needed. Holds for the plugin: the only delegation line is `sprint-plan`'s "dispatch an agent to size it against the current code when that helps", which is conditional. Checked. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- "Check which model your subagents use by default", because subagents can be a large part of session cost. Applies as a proposal: the plugin ships no agent file and no line about a dispatched builder's model, so an installer's subagents inherit the session model. Checked. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))
- When a subagent's `model` is unset, the order is: the model Claude passes at dispatch, the definition's `model`, `CLAUDE_CODE_SUBAGENT_MODEL`, then the main conversation's model. Applies to the same proposal. ([subagents](https://code.claude.com/docs/en/sub-agents))
- Do not delegate what a handful of tool calls can finish, and do not use a subagent to re-check the model's own work. Holds: the plugin has no reviewer or verifier lane since phase 3. ([Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5))
- Model choice: Sonnet 5.5 for "well-scoped coding", Haiku 5.5 for "subagent tasks", Opus 5.5 as the default starting point, Fable 5.2 only where Opus at higher effort falls short. Holds: this is the routing in `CLAUDE.md` and `PLAN.md` (2026-09-30, 2026-10-08). ([choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model))
- Default effort differs by model (Fable 5.2 high, Opus 5.5 medium, Sonnet 5.5 high, Haiku 5.5 medium) and level names do not carry across models. Holds: `CLAUDE.md` states Haiku's effort per job. ([models overview](https://platform.claude.com/docs/en/models/overview))

### Reporting done

- Sonnet 5.5 and Haiku 5.5 at low and medium effort sometimes report a change done without a check; the pages give a "real check that exercises the change" paragraph and say to name any check not run. Applies: `pr` tells the builder to write "the tests are green" and does not tie that sentence to a command the session ran. ([Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5), [Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5))
- Opus 5 over-verifies; remove "double-check" and "verify with a subagent" instructions. Holds: none present. ([Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5))
- A model's closing PR summary often omits small changes; review the diff as well as the summary. Holds: `CLAUDE.md` has the orchestrator check each agent's work before presenting it. ([Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2))

### Skill authoring

- A description says what the skill does and when to use it; it is the only thing matched against a request. Holds: all five do both. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- `name`: at most 64 characters, lowercase letters, digits and hyphens, not "anthropic" or "claude". `description`: at most 1,024 characters, no XML tags. Holds: the longest description is `new-project` at about 560 characters. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- In Claude Code the listing cuts `description` plus `when_to_use` at 1,536 characters, key use case first. Holds. Checked. ([skills](https://code.claude.com/docs/en/skills))
- Keep `SKILL.md` under 500 lines and add only what the model does not already know. Holds: 62 to 119 lines each, and each paragraph carries a shop-specific rule or incident. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Keep references one level deep, and open a reference file over 100 lines with a table of contents, because a deep file may be read only in part. Applies: `plugin/DECISIONS.md` is 336 lines, is cited from three skills and has no contents list. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- A pointer must resolve for the reader. Applies: `build` points at `docs/EVIDENCE.md`, `PLAN.md section 4a` and `D:\RLM`, and `new-project` at "phase 2 decision 4" and D29; none of those exists in an installed copy. (Derived from "avoid time-sensitive information" and "watch for missed references", [skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Bundle scripts for fragile operations and say whether to run or read them. Holds: `classify-branches.mjs`, `collect-evidence.mjs`, `independence.mjs`, each with its run line. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Explain why instead of capital MUST or NEVER; capitals are "a yellow flag". Holds. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Test a skill with every model that will read it. Not done here: see Part 2, verification. ([skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

### Claude Code: skills, commands, subagents

- `${CLAUDE_PLUGIN_ROOT}` is substituted in a plugin skill's markdown. Holds: every script path in the skills uses it. Checked. ([skills](https://code.claude.com/docs/en/skills))
- `disable-model-invocation: true` removes the description from context and blocks a Claude-initiated call. Holds: `sprint-plan` is the one operator-only skill, as decided. Checked. ([skills](https://code.claude.com/docs/en/skills))
- Custom commands are merged into skills; `commands/` is the older format. Holds: D9, skills only. ([skills](https://code.claude.com/docs/en/skills))
- Skill frontmatter now also takes `when_to_use`, `allowed-tools`, `model`, `effort`, `context: fork`, `paths` and others, all optional. No change needed; `allowed-tools` for the bundled scripts is listed as an option in the pull request. ([skills](https://code.claude.com/docs/en/skills))
- The Task tool was renamed Agent in 2.1.63; `Task(...)` still works as an alias. Holds: no skill names the tool. The README says nothing starts on "a `Task`", which is still true under either name. ([subagents](https://code.claude.com/docs/en/sub-agents))
- Subagents start in the background by default and report through a hand-back. No: the plugin does not depend on foreground dispatch. ([subagents](https://code.claude.com/docs/en/sub-agents))
- A subagent file can set `isolation: worktree`. No: the plugin ships no agent files, and `build` links working data into a worktree by script, which the field does not do. ([subagents](https://code.claude.com/docs/en/sub-agents))

### Claude Code: hooks

- On `PreToolUse`, exit code 2 with the reason on stderr blocks the call and is the recommended form for a policy. Holds: this is `runGate`'s contract. Checked. ([hooks](https://code.claude.com/docs/en/hooks))
- The top-level `decision` and `reason` JSON fields are deprecated on `PreToolUse` in favour of `hookSpecificOutput.permissionDecision`. No: the gate never used them. Checked. ([hooks](https://code.claude.com/docs/en/hooks))
- `agent_type` is present when the session runs with `--agent` or the hook fires inside a subagent; `agent_id` is present inside a subagent only. Holds: `block-merge` enforces on any non-empty `agent_type` and records the `--agent` cost as C-02. Checked. ([hooks](https://code.claude.com/docs/en/hooks))
- Plain stdout from a `SessionStart` hook that exits 0 is added to context. Holds: this is how the readout arrives. ([hooks](https://code.claude.com/docs/en/hooks))
- A matcher with characters beyond a name list is an unanchored JavaScript regular expression. Holds: all three matchers are anchored. ([hooks](https://code.claude.com/docs/en/hooks))
- Exec-form hooks (`command` plus `args`) pass each argument unquoted with no shell; `shell` is ignored when `args` is set. Holds: the gate and the reporter use exec form, and the one shell-form hook is the deliberate Node check. ([plugin components](https://code.claude.com/docs/en/plugins/components))
- `MultiEdit` is not in the current tools reference. Applies as a note only: the write matcher still lists it, which costs nothing and keeps cover on older versions. Checked. ([tools reference](https://code.claude.com/docs/en/tools-reference))
- New hook options since the plugin was written: a per-hook `if` condition in permission-rule syntax, and `asyncRewake`. No change: `if` could narrow the Bash matcher to merge-shaped commands, but the gate also runs the data rule on every shell call, so it has to start. ([hooks guide](https://code.claude.com/docs/en/hooks-guide))

### Claude Code: manifest and marketplace

- `name` is the only required manifest key; Anthropic's own manifests use `name`, `description`, `version`, `author`. Holds. ([manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference))
- `$schema` is ignored at load time. Holds, harmless. ([manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference))
- `git-subdir` with `url`, `path` and `ref` is a current plugin source; `sha` pins harder than `ref` and wins when both are set. Holds: the entry pins `ref: v1.0.1`. A `sha` is an option, listed in the pull request. ([marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference))
- `engines.claude-code` (2.1.323 and later) declares a minimum version; versions 2.0.15 to 2.1.75 reject a manifest that has it. No change: nothing the plugin uses needs a floor. ([manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference))
- Renamed manifest keys: top-level `themes` and `monitors` moved under `experimental`. No: neither is used. ([manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference))
- `claude plugin validate <path> --strict` is the authoritative check and its exit code can gate CI. Used for this review; see Part 2. ([plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference))
- Every enabled plugin's skill names and descriptions sit in context in every session. Holds: four descriptions, about 1,700 characters. ([measure](https://code.claude.com/docs/en/plugins/measure))

### Anthropic's own plugins, as current practice

- The plugins moved from `anthropics/claude-code` to `anthropics/claude-plugins-official` on 2026-10-26. No effect. ([plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md))
- Their agents state the model in frontmatter (`model: sonnet`, `opus` or `inherit`); their `code-review` command names the model per step in prose. Applies to the subagent-model proposal. ([feature-dev](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/feature-dev/agents/code-reviewer.md), [code-review](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/commands/code-review.md))
- Their descriptions follow "what it does. Use when ...". Holds. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Their hooks use `${CLAUDE_PLUGIN_ROOT}`, a `timeout` and narrow matchers. Holds. ([security-guidance](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/security-guidance/hooks/hooks.json))
- `commit-commands`' `clean_gone` deletes branches whose remote is gone with `git branch -D` and force-removes worktrees, with no table and no recovery log. No: `safe-cleanup` is the safer of the two and stays. ([clean_gone](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/commit-commands/commands/clean_gone.md))

## Part 2. Audit

The request named role agents, commands and a vendored test harness under the plugin. At
`v1.0.1` the plugin has five skills, one gate, a session-start reporter, no agent file and
no `commands/` directory (phase 3 deleted the charters, D9 the commands). The audit covers
what is there.

| File | Verdict |
|---|---|
| `plugin/skills/build/SKILL.md` | Fixed. Three dead pointers for an installer: `docs/EVIDENCE.md` twice, and `D:\RLM` with `PLAN.md section 4a`, which is another project's plan. One bare issue number removed, because in a consumer's repository `#239` names that project's own issue. The rest is fine: every rule has its reason, no forceful wording, the worktree "never" carries its reason (removal deletes the data behind a link) and is a true absolute. |
| `plugin/skills/new-project/SKILL.md` | Fixed. Three "phase N decision M" pointers into this repository's `PLAN.md`, and D29, which `plugin/DECISIONS.md` does not carry (the record decision is its D10). The closing "never into this plugin's own repository and never into `~/.claude`" had no reason beside it; it now has one. Also fixed: a `plugin/hooks/` path that only exists in this repository, a bare issue number, and `/sprint-plan`, which an installer types as `/aeo:sprint-plan`. The rest is fine. |
| `plugin/skills/pr/SKILL.md` | Fixed. "Never force-push, never rewrite shared history, never push to the default branch" is three absolutes with no scope or reason; a builder rebasing its own branch has to force-push it. Rewritten with scope and reason. One sentence added so "the tests are green" is said only when a command in the session showed it. |
| `plugin/skills/safe-cleanup/SKILL.md` | Fixed, one bare issue number removed. Otherwise fine as is: every guard cites its incident; "never the other way round" is the skill's one rule and the script enforces it. |
| `plugin/skills/sprint-plan/SKILL.md` | Fixed, one line: "Never assert the column by hand" now carries its reason, and the issue template's outer code fence is four backticks so the inner `aeo-independence` fence no longer closes it. The ordered procedure stays; order matters here. |
| `plugin/skills/new-project/assets/scaffold-plan.json` | Fixed, comment block only: pointers to numbered steps the skill no longer has, D29, "phase N decision M", `CLAUDE.md` and `PLAN.md section 2` (in a consumer those are the files the scaffold writes), and bare issue numbers. |
| `plugin/DECISIONS.md` | Fixed. A contents list added (336 lines, cited from skills); "skills and charters" now says skills. D4 and D11 removed: nothing shipped cites them and both sent the reader to files that do not exist (`skills/verify/...`, `skills/sprint-start/...`). Dead names replaced in D10, D16, D17, D24, D31 and D32 (`safe-pr`, `sprint-start`, `tdd-ci`, `builder.md`, `test-strategy.md`, `red-green-refactor`, and a commit-time check that D30 deleted). D6 and D33 are also cited by nothing shipped and are left; listed in the pull request. |
| `plugin/hooks/hooks.json` | Fixed, description only: it said "Phase 1 gates". Wiring is current: exec form, anchored matchers, timeouts. `MultiEdit` left in the matcher. |
| `plugin/hooks/lib.mjs` | Fixed, one banner sentence: it said commit and path enforcement were not running; both were deleted (D30, phase 6). It now names merge and production-data enforcement. Exit-2 contract is current. |
| `plugin/hooks/gate.mjs`, `block-merge.mjs`, `sandbox-guard.mjs`, `session-status.mjs`, `sensorium/*`, others | Fine as is. Input fields, exit codes and stdout use match the current hooks reference. |
| `plugin/scripts/*`, skill scripts | Fine as is. Not model instructions. |
| `plugin/.claude-plugin/plugin.json` | Fine as is. No renamed or deprecated key. |
| `.claude-plugin/marketplace.json` | Fixed. Both descriptions still sold "on-demand review and triage" and "test gates", which the plugin no longer has. Source and pin are current. |
| `README.md` | Fixed. The opening paragraph and "Who merges" still described builder, reviewer and triage roles and test rules. The skills table, gates section and install steps were already corrected in v1.0.1. |
| `CLAUDE.md` | Fixed, first paragraph: it called `plugin/` the first build at `v0.2.0` with fifteen skills and five agents. It is the second build at `v1.0.1`. The model routing line states each model on purpose and matches the model-choice page; no change. |
| `RULES.md` | Not edited. Its "Decisions the founder has made" line also lists `plugin/` as the first build's record. It is the founder's decision text; listed in the pull request. |
| `source/upstream-red-green-refactor/` | Not edited: upstream code. Conflicts and upstream state below. |

### The second read

After the first pass of fixes, a separate agent ran Anthropic's `/claude-api prompt-audit`
(bundled skill 2.1.345) over the same files without seeing this review. It found no
forceful wording, no thinking scaffolds and no verification rituals, which agrees with
Part 1. It found 29 further items, nearly all dead references in `plugin/DECISIONS.md` and
in the `scaffold-plan.json` comment block. Seventeen were text fixes and are applied; the
table above includes them. Twelve touch a founder's rule, an approval line or hook code and
are listed in the pull request as proposals.

### The vendored harness

`source/upstream-red-green-refactor/` is pinned at `593e7ab` (2026-06-08). Upstream's
`HEAD` on 2026-12-11 is the same commit, so there is no newer version to take. Nothing
under `plugin/` loads it; the three files that derive from it are adapted copies. Where
the upstream text conflicts with current guidance is listed in the pull request, from a
read of its `SKILL.md` files.

## Part 3. Anthropic skills and commands released since, and where they fit

| What | What it is | Fit for AEO |
|---|---|---|
| `/claude-api prompt-audit` (2.1.221) and `/doctor prompt-audit` (2.1.283) | Audits prompts, skills, `CLAUDE.md` and agent files for text written for older models, stale facts and contradictions; report and proposed diff, edits only on request. ([prompt-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md), [commands](https://code.claude.com/docs/en/commands)) | Used in this review as a second, independent read. It is the standing replacement for doing this review by hand: run it on `plugin/` before each release. |
| `/claude-api harness-audit` (2.1.335) | Audits agent harness code (loops, tool results, context handling, subagents, injected reminders) for assumptions made for older models. ([harness-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md)) | Little to audit: AEO's code is hooks and readers, not a model loop. Useful on a consumer that calls the API. |
| `/ship` and `/steward` (2.1.330, 2.1.339 on Windows) | The user types `/ship`: commit, push, open the pull request, review it, then watch it and fix CI, conflicts and comments for up to seven days. It does not merge, and a watch blocks merge commands. Starts only from a line the user types, never from Claude or a plugin. ([ship](https://code.claude.com/docs/en/ship-command)) | Same line as AEO's: the founder merges. It cannot replace `pr`, because a dispatched builder cannot start it. It can replace the founder asking a session to open and babysit a pull request for his own change. Proposal in the pull request. |
| `/code-review [level]` and `/code-review ultra` | A bundled review of the diff for correctness bugs at an effort level; Claude may start it, not the `ultra` form. ([code review](https://code.claude.com/docs/en/code-review-local)) | This is the "second reader" `PLAN.md` leaves to the model's judgement, already built. Proposal: name it in `build` as the second reader. |
| `/security-review` | Reviews the branch diff for vulnerabilities; Claude Code asks before Claude runs it. ([commands](https://code.claude.com/docs/en/commands)) | Does not replace `pr`'s secret scan, which is about attached evidence, not code. No change. |
| `claude plugin validate` | Checks the manifests, skills and agents; exit code for CI. ([plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference)) | Used here. Proposal: add it to CI, where it replaces `tests/skills/skill-frontmatter.test.mjs`, which exists because nothing ran it. |
| `claude plugin eval` (2.1.269) | Runs a plugin's eval cases in fresh sessions with and without the plugin and prints the difference. ([plugin evals](https://code.claude.com/docs/en/plugin-evals)) | Measures what AEO's own `evals/trigger-eval.mjs` and `grade-plugin.mjs` approximate. Proposal: replace the trigger eval with it. |
| `/skill-doctor` (2.1.252) | Shows each skill's context cost and how often it is used; user-typed. ([skills](https://code.claude.com/docs/en/skills)) | This is phase 6's "skills loaded" count, which was read by hand. Use it on a consumer instead. |
| Advisor (`/advisor`, `advisorModel`) | A cheaper executor consults a stronger model at key moments; set by the user, inherited by subagents; a plugin cannot set it. ([advisor](https://code.claude.com/docs/en/advisor)) | A README tip at most: Sonnet builders with an Opus advisor. Proposal. |
| Dynamic workflows (`ultracode`, plugin `workflows/`) | A script that runs many subagents in the background; a plugin can ship one. ([workflows](https://code.claude.com/docs/en/workflows)) | Could carry "four writers at once". Not recommended: it is a lane, which `PLAN.md` section 9 rules out. |
| Subagent `isolation: worktree` | Runs a subagent in its own temporary worktree. ([subagents](https://code.claude.com/docs/en/sub-agents)) | Needs an agent file, and does not link git-ignored working data, which `worktree-links.mjs` does. No change. |
| `/init` | Writes a project `CLAUDE.md`. ([commands](https://code.claude.com/docs/en/commands)) | `new-project` writes the handbook in the product's terms with two questions it must answer. No change. |
| Claude Approvals (`.claude/approvals.yml`), PR Steward | GitHub-side approval policy and a cloud pull-request agent, for Team and Enterprise plans. ([approvals](https://code.claude.com/docs/en/approvals)) | Not for a solo founder's plan. No change. |
| `/fewer-permission-prompts` | Adds a read-only allowlist to project settings from past transcripts. ([commands](https://code.claude.com/docs/en/commands)) | Useful on a consumer after its first sessions; `new-project` already seeds the git and gh rules. No change. |

## Could not verify

- No rule that a skill description must be in the third person was found on the pages read.
- No changelog entry was found for `/ship` or `/steward`; their dates come from the documentation's version requirements and the Claude Ship post of 2026-11-23.
- Whether an instruction in a plugin skill reliably makes Claude start a bundled skill such as `/code-review` was not tested.
- The hooks page is about 305,000 characters; the lines marked "checked" were read verbatim, the rest through summaries.
