## Problem Statement

`/implement` is slow, and the skill is too big to read. It is 254 lines.

The skill splits each spec into parts, plans waves, and starts builder subagents in worktrees. It runs the full test suite after every cherry-pick. It rebuilds each spec into one commit. Most of this work does not build the feature.

Transcripts from 2026-11-26 to 2026-12-01 show where the time goes:

- One slow builder holds each wave. The slowest builders ran 88 to 118 minutes.
- A lone part still goes to a builder. That builder re-reads the spec and the code first.
- The orchestrator runs the full suite after each cherry-pick. That cost 10 to 13 minutes per run in two runs.
- On Windows, `isolation: worktree` failed for 8 of 8 worktree builders.

Anthropic's guidance agrees. Multi-agent setups use 3 to 10 times more tokens. A fresh subagent must gather context the conversation already has. A fresh reviewer is the case where a subagent pays off.

The full suite is slow in every language. A targeted test gives the same signal for the change.

## Solution

A new, short `implement` skill. The agent builds each spec itself, in the main conversation. While it builds, it runs only targeted tests. A **targeted test** is a test that covers the code the agent changed.

The **full run** is the repo's whole test suite, plus its type check and lint when the repo has them. The agent runs it once, after every spec is built and before review.

A **reviewer** is a fresh subagent. It gets only the spec and the diff. The agent fixes the reviewer's findings and the full run's failures in review rounds. When a round makes fixes, the agent runs the full run once more at the end.

The old skill moves to `implement-old-skill`, unchanged. It runs only when the user types it.

## User Stories

1. As the user, I want `/implement` to build in the main conversation, so that no agent re-reads context the conversation already has.
2. As the user, I want the skill to name no builder subagent and no worktree, so that the agent does not plan or make them.
3. As the user, I want the agent to run only targeted tests while it builds, so that each check is fast.
4. As the user, I want the targeted-test rule to hold in every language, so that the skill works in Go, TypeScript, Python, C++, and Rust repos alike.
5. As the user, I want one full run after every spec is built, so that I pay for the slow suite once.
6. As the user, I want a fresh reviewer per spec that sees only the spec and the diff, so that the review is not biased by the build.
7. As the user, I want review rounds to fix the findings and the full-run failures, so that one place handles all fixes.
8. As the user, I want at most two review rounds per spec, so that a run ends.
9. As the user, I want a second full run only when a review round changed code, so that a clean run ends early.
10. As the user, I want the agent to commit in logical steps, so that history shows what happened.
11. As the user, I want to name specs by path, number, or range, so that I can build several in one run.
12. As the user, I want the newest spec built when I name none, so that `/implement` after `/spec` needs no argument.
13. As the user, I want the run to stop when a spec does not resolve, so that nothing half-builds.
14. As the user, I want the agent to ask me about a gap that the spec, the code, and checked facts do not settle, so that it does not guess.
15. As the user, I want no push, PR, or CI watch unless I ask, so that nothing leaves my machine by surprise.
16. As the user, I want a short report, so that I see the result without reading the run.
17. As the user, I want the old skill kept as `implement-old-skill`, so that I can still run it by name.
18. As the user, I want the old skill out of the agent's context, so that it never triggers by itself and costs no tokens.
19. As the user, I want the new skill short, so that it costs few tokens and holds only needed rules.

## Implementation Decisions

### Files

- `skills/implement/SKILL.md` holds the new skill. Write it from this spec. Do not read the old skill to write it.
- `skills/implement-old-skill/SKILL.md` holds the old skill. Copy it byte for byte from commit `24b7b45`, at `skills/implement/SKILL.md`.
- In the old skill, change only the front matter: set `name: implement-old-skill`, and add `disable-model-invocation: true`.
- Discard the uncommitted rewrite of `skills/implement/SKILL.md` from the earlier session. Do not use it as a base.
- Update `README.md`. Rewrite the `implement` line in "Skills" and the "Models" section to match this spec. Add one line for `implement-old-skill`.
- Keep the new skill short. Target under 80 lines. Write only rules the agent needs. No glossary beyond the terms below.

### Front matter

```
name: implement
description: Build one or more specs from docs/specs/ in the main conversation. Runs only targeted tests while building, runs the full suite once, then reviews each spec with a fresh reviewer and fixes what it finds. Use after /spec, or when the user asks to implement a spec.
argument-hint: <spec paths or numbers, or a range; optional request such as "push and open a PR">
```

### Words the skill defines

- **targeted test**: a test that covers the code the agent changed. Examples: one test file, one package, one test name filter.
- **full run**: the repo's whole test suite, plus its type check and lint when the repo has them.
- **gap**: a decision the spec does not make. A behaviour that runs today and the spec does not name is also a gap.
- **reviewer**: a fresh subagent that checks one spec against its diff.

### Input

- The argument holds spec paths, spec numbers, or a range. It may also hold a free-text request.
- A number `NNN` resolves to `docs/specs/NNN-*.md`.
- A range "A to B" resolves to every spec numbered A through B that exists.
- With no spec in the argument, use the newest numbered file in `docs/specs/`.
- If a path or number does not resolve, stop. Name what you tried. Build nothing.

### Process

1. Read each spec whole. Read the repo's CLAUDE.md or AGENTS.md. Find the command that runs one test file or one package.
2. Build the specs in number order. Record the HEAD commit before each spec starts. That commit is the spec's base.
3. While building, run only targeted tests. Type-check or compile only the changed package, when the tool allows it. Never run the full suite while building.
4. Commit in logical steps, in the repo's commit convention. The spec's first commit includes the spec file. Add no attribution trailer.
5. After every spec is built, run the full run once.
6. Start one reviewer per spec. Start all reviewers at once.
7. Fix the full run's failures and the real findings in review rounds. Check each fix with targeted tests. Commit the fixes.
8. When any round changed code, run the full run once more at the end. When no round changed code, skip it.
9. Ship only if the request asks.
10. Report.

### Spec over conversation

Each spec is the brief. The rest of the conversation is background. When the two disagree, follow the spec.

### Gaps

- Answer a gap yourself when the spec, the code, or a fact you check now settles it. Name that source.
- Otherwise ask the user one question, with a recommended answer.
- An irreversible or production action always goes to the user.

### Review

- Write each spec's diff, from its base to HEAD, to a file in the scratchpad.
- The reviewer's brief gives only the spec path and the diff file path. It gives no build report and no conversation.
- The reviewer is read-only. Its brief forbids edits, commits, test runs, and subagents.
- The reviewer checks four things and skips style:
  1. Each user story is built.
  2. Each Behaviour Today line that the spec keeps still holds.
  3. Each Testing Decision has a test in the diff.
  4. Nothing in the diff crosses Out of Scope.
- Each finding is one line: `[Missing|Changed|Extra] — <file and section> — <what the spec says> — <what the build says>`.
- The reply ends with a count of findings, or with "No findings."
- Check each finding yourself before you act. Drop a false finding, and say why in the report.
- Confirm from the full run's output that each new test ran.
- Allow at most two review rounds per spec. Start a second reviewer only for a spec whose fixes changed behaviour. After the second round, open findings go in the report.

### Shipping

Push, open a PR with `gh`, or watch CI only when the request asks. Without a request, do none of them.

### Report

The final message holds:

- Each spec, and its commits.
- The full run result.
- Open review findings, per spec.
- Every gap answer, with its source.
- Every behaviour the build changed or dropped, compared to the spec's Behaviour Today.
- Ship results, if the request asked to ship.

## Behaviour Today

The old skill, at commit `24b7b45`:

- Resolves spec paths, numbers, ranges, and the newest spec. Keeps.
- Stops and builds nothing when a spec does not resolve. Keeps.
- Follows the spec over the conversation. Keeps.
- Acts as an orchestrator that writes no feature code. Drops: the agent builds in place.
- Splits specs into parts and plans waves of parts that share no file. Drops: the agent builds in place.
- Prints the plan before building. Drops: no parts or waves to print.
- Starts one builder subagent per part, in the background. Drops: the user wants no builders.
- Gives builders worktrees with `isolation: worktree`, and resets them to a base commit. Drops: no builders.
- Copies an uncommitted spec into each worktree. Drops: no worktrees.
- Uses a fixed builder brief, limits, and reply contract. Drops: no builders.
- Lets the request name a model per spec for builders. Drops: no builders.
- Answers gaps from a named source, or asks the user one question with a recommended answer. Keeps.
- Sends every irreversible or production action to the user. Keeps.
- Cherry-picks builder commits, and resolves conflicts. Drops: no builders.
- Runs the full suite and type check after each cherry-pick. Changes: the full run happens once before review, and once more only after review fixes.
- Starts a fresh read-only reviewer per spec with the spec and the diff. Keeps.
- Reviewer checks stories, kept Behaviour Today, Testing Decisions, and Out of Scope, and skips style. Keeps, except "the test ran" moves to the agent, which reads the full run output. Changes because the reviewer sees only the spec and the diff.
- Reviewer finding format includes a `Style` tag. Changes: the tag is dropped, since the reviewer skips style.
- Agent checks each finding before acting, and drops false ones. Keeps.
- Sends findings back to the builder that owns the files. Changes: the agent fixes them itself.
- Allows at most two fix rounds per spec. Keeps.
- Rebuilds each spec into one commit with `git reset --soft`. Drops: the user wants history kept.
- Includes the spec file in the commit, uses the repo's convention, and adds no attribution. Keeps.
- Creates a feature branch, pushes, opens a PR, and watches CI on request. Keeps, as one line.
- Watches deploys on request. Drops: not needed.
- Keeps a ledger file, and resumes from it after a compaction. Drops: no parts to track.
- Marks failed parts, and reverts a failed spec's cherry-picks. Drops: no parts.
- Removes worktrees and branches at the end. Drops: none are made.
- Reports each spec, open findings, gap answers, and changed behaviour. Keeps, plus the full run result.

## Checked Facts

- `~/.claude/skills` is a symlink to `/home/gian/skills/skills`, so a working-tree edit is live in WSL. Checked with `ls -la ~/.claude`, 2026-12-01.
- `HEAD` (`24b7b45`) holds the old 254-line skill. The working tree holds an uncommitted rewrite. Checked with `git show` and `git status`, 2026-12-01.
- Windows skills link into a separate clone at `C:\Users\Gian\skills`, also at `24b7b45`. Its local diffs are line endings only. Checked with `ls -la` and `git diff --stat`, 2026-12-01.
- Only `README.md` describes `implement` outside the skill. Checked with grep, 2026-12-01.
- On Windows, `isolation: worktree` failed for 8 of 8 worktree builders, with "Refusing to use … as an isolation worktree". Checked in transcripts for OBSStudioAssets, VIctory-NVIDIA, and VINext, 2026-12-01.
- In 14 `/implement` runs, planning took 0.4 to 5 minutes, and the slowest builder per run ran up to 118 minutes. Checked in transcripts, 2026-12-01.
- Reviewers reported 1 to 6 findings per spec in most multi-part runs. Checked in transcripts, 2026-12-01.
- Anthropic: multi-agent setups use 3 to 10 times more tokens than one agent. Source: claude.com, "Building multi-agent systems: when and how to use them", read 2026-12-01.
- Anthropic: a fresh subagent must gather context the conversation already had, and can be slower. A reviewer that has not seen the code being written is a case where a subagent pays off. Source: code.claude.com/docs/en/best-practices, read 2026-12-01.
- `disable-model-invocation: true` in skill front matter keeps a skill out of the model's context and stops automatic use. The user can still type it. Source: code.claude.com/docs/en/skills, read 2026-12-01.

## Testing Decisions

This repo holds Markdown skills. `implement` has no script, so it has no unit test. Do not add a test runner.

The seam is the skill's effect on a repo. The real part is a project repo. The fake is a small fixture repo with fixture specs and a test suite. Verify by running `/implement` on fixture repos and reading the git history, the transcript, and the report. Test what the run does, not the wording of the prose.

Cover these cases:

1. One spec. The run starts no subagent before review. It makes no worktree.
2. While building, every test command targets a file, a package, or a name filter. No full-suite command runs before step 5.
3. The full run runs once before review.
4. A clean review. The run ends without a second full run.
5. A build that leaves out a story. The reviewer finds it, the agent fixes it, and a second full run runs.
6. A full-run failure. The agent fixes it in a review round.
7. Two specs. Each gets its own reviewer, with its own diff. History keeps the separate commits.
8. A reviewer brief holds only the spec path and the diff path.
9. A gap that the code settles. The agent answers and names the source.
10. A gap that nothing settles. The agent asks one question with a recommended answer.
11. A spec path that does not exist. The run stops and builds nothing.
12. No ship request. The run makes no push and no PR.
13. `/implement-old-skill` still runs the old process. The old skill never triggers without being typed.

`docs/specs/000-implement-skill.md` uses the same fixture approach.

## Out of Scope

- Builder subagents, worktrees, waves, and parallel builds.
- One commit per spec, or any squash.
- Picking a model per spec.
- Deploy watching.
- A ledger, or resuming after a compaction.
- Changes to `grill`, `spec`, `retro`, or `create-sandbox`.
- Pulling the change into the Windows clone. The user runs `git pull` there.

## Further Notes

This spec replaces `docs/specs/000-implement-skill.md` for `implement`. That spec stays as the record of `implement-old-skill`.
