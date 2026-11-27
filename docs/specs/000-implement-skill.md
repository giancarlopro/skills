# implement

## Problem Statement

I build most specs the same way. After `/spec`, I type "implement it in a subagent". For several specs, I add "parallelize what you can".

I typed this about 25 times between 2026-10-16 and 2026-11-26. The agent then invents the process each time. Each brief to a subagent is different. Some say "do not commit", some commit, some make a branch.

The invented process fails in the same places:

- Worktrees stay behind after the build. I have to ask for a cleanup.
- A worktree starts at an old commit, or lacks a spec that is not committed yet.
- Nobody checks the build against the spec. Dropped behaviour shows up after the build, when I find it.

The repo has a build skill, `lazy`. It runs the build on Sonnet in the main chat. I never use it. No transcript ever calls it.

## Solution

An `implement` skill. It replaces `lazy`.

I type `/implement` with one or more specs. The main chat becomes the **orchestrator**: the agent that plans, hands out work, merges, and reports. It does not write the feature code.

The orchestrator splits each spec into **parts**. A part is a slice of one spec that touches its own files. It groups parts into **waves**. Parts in one wave share no files, so they build at the same time.

A **builder** is a subagent that builds one part. Parallel builders each work in their own git worktree. The orchestrator cherry-picks their commits back onto the current branch.

A **reviewer** is a fresh subagent that checks one spec against its diff. It does not read the builder's report.

When a builder finds a gap in the spec, it stops and reports. The orchestrator answers from a source, or asks me.

At the end, each spec is one commit on the current branch. The orchestrator removes every worktree and branch it made. It reports what it built, what it answered, and what is still open.

## User Stories

1. As the user, I want to type `/implement` after `/spec`, so that the newest spec builds without more words.
2. As the user, I want to pass several specs by path or number, so that one command builds them all.
3. As the user, I want to pass a range such as "016 to 023", so that I do not list each number.
4. As the user, I want the run to stop when a spec path does not exist, so that it never builds the wrong file.
5. As the user, I want each spec split into parts at build time, so that work inside one spec runs in parallel.
6. As the user, I want the split based on today's code, so that earlier specs in the same run are taken into account.
7. As the user, I want parts that share a file in different waves, so that parallel builds do not conflict.
8. As the user, I want a part that depends on another part in a later wave, so that it builds on finished work.
9. As the user, I want the plan printed before the build, so that I see the waves, parts and files.
10. As the user, I want the build to start without waiting for my approval, so that I am not a bottleneck.
11. As the user, I want a lone part to build in place, so that a small spec costs no worktree.
12. As the user, I want parallel parts in worktrees created at the current HEAD, so that they include my unpushed commits.
13. As the user, I want the spec file present in each worktree, so that a builder never misses its brief.
14. As the user, I want each worktree set up with the repo's setup step, so that tests run there.
15. As the user, I want each builder brief to point at the spec, not restate it, so that the spec stays the single source.
16. As the user, I want each builder to run on my session model by default, so that builds keep their quality.
17. As the user, I want to name a cheaper model for a spec, so that a simple build costs less.
18. As the user, I want builders to test at the seam the spec names, so that tests match the spec's decisions.
19. As the user, I want builders to never run deploys, applies, restarts or merges, so that production stays safe.
20. As the user, I want builders to not start subagents of their own, so that the run stays traceable.
21. As the user, I want a short, fixed reply from each builder, so that the orchestrator's context stays small.
22. As the user, I want a builder to stop on a gap and report it in a fixed block, so that it never guesses.
23. As the user, I want the orchestrator to answer a gap only from the spec, the code or a checked fact, so that every answer has a source.
24. As the user, I want the orchestrator to ask me when no source settles a gap, so that I make the decisions that are mine.
25. As the user, I want other parts to keep building while I answer, so that one question does not stop the run.
26. As the user, I want the orchestrator to cherry-pick results in spec number order, so that history reads in order.
27. As the user, I want the orchestrator to resolve merge conflicts itself, so that the run does not stop for routine conflicts.
28. As the user, I want the full test suite after each cherry-pick, so that a broken merge shows up at once.
29. As the user, I want a fresh reviewer for each spec, so that someone checks the build against the spec.
30. As the user, I want the reviewer to judge the diff from the recorded base, so that it does not trust a builder's claims.
31. As the user, I want the reviewer to check every user story, so that nothing is left out.
32. As the user, I want the reviewer to check every kept Behaviour Today line, so that a port drops nothing silently.
33. As the user, I want the reviewer to check each Testing Decision has a test that ran, so that tests are real.
34. As the user, I want the reviewer to check nothing crosses Out of Scope, so that the build adds nothing extra.
35. As the user, I want the reviewer to skip style, so that its findings are about the spec.
36. As the user, I want the orchestrator to check each finding before acting, so that false findings cause no work.
37. As the user, I want real findings sent back to the same builder, so that the fix keeps the builder's context.
38. As the user, I want at most two fix rounds per spec, so that a loop does not run forever.
39. As the user, I want one commit per spec on the current branch, so that I review each spec with `git show`.
40. As the user, I want the spec file in its spec's commit, so that the definition and the code travel together.
41. As the user, I want no push, PR or branch unless I ask, so that the run follows my global rule.
42. As the user, I want to ask for a feature branch, push, PR, or CI watch in my request, so that one command can ship.
43. As the user, I want CI watched until green or failed when I ask for a push, so that I know the result.
44. As the user, I want a failed part to not stop the other parts in its wave, so that good work still lands.
45. As the user, I want a wave that depends on a failed spec to not start, so that nothing builds on broken work.
46. As the user, I want a progress file, so that a compacted session resumes without rebuilding finished parts.
47. As the user, I want every worktree and branch the run made removed at the end, so that nothing piles up.
48. As the user, I want worktrees and branches the run did not make left alone, so that my other work is safe.
49. As the user, I want a final report of what was built, the commits, open findings, gap answers and changed behaviour, so that I review in one place.
50. As the user, I want `lazy` removed and the README updated, so that the repo describes how I really build.

## Implementation Decisions

### Files

- New: `skills/implement/SKILL.md`. It holds the whole skill as prose. It needs no script.
- Deleted: `skills/lazy/`.
- Changed: `README.md`. Update the skill list, the count line, the "Models" section, the frontmatter note, and the "Goals" section.

### Frontmatter

```yaml
---
name: implement
description: Build one or more specs from docs/specs/. Splits them into parts, builds parts in parallel subagents, reviews each spec against its diff, and commits one commit per spec. Use after /spec, or when the user asks to implement a spec in a subagent or in parallel.
argument-hint: <spec paths or numbers, or a range; optional request such as "push and watch CI">
---
```

- No `model` key. The orchestrator runs on the session model.
- No `context: fork`. A forked skill does not see the conversation, and the orchestrator must talk to me.
- `argument-hint` is the one key outside `name` and `description`. The README notes this exception. Other agents ignore it.

### Input

- The argument holds spec paths, spec numbers, or a range. It may also hold a free-text request.
- A number `NNN` resolves to `docs/specs/NNN-*.md`.
- A range "A to B" resolves to every spec numbered A through B that exists.
- With no spec in the argument, use the newest numbered file in `docs/specs/`.
- If a path or number does not resolve, stop. Name what you tried. Build nothing.
- The free-text request may ask for: a feature branch, a push, a PR, CI watching, deploy watching, or a model per spec.

### Process

1. **Read.** Read each spec whole. Read the repo's CLAUDE.md or AGENTS.md. Explore enough code to know which files each user story touches.
2. **Split.** Split each spec into parts. A part is a set of user stories that touch their own files. A spec whose stories all touch shared files is one part.
3. **Plan waves.** Put parts into waves. Parts in one wave share no file. A part that needs another part's output goes in a later wave. Parts of a spec that depends on another spec go after that spec's parts.
4. **Print the plan.** Print each wave, its parts, each part's spec and stories, and its files. Then start. Do not wait for approval.
5. **Record the base.** Record the current HEAD commit as the run's base. Record each spec's base before its first part starts.
6. **Write the ledger.** Write the progress file. See **Ledger**.
7. **Build a wave.** Start one builder per part in the wave, all at once, in the background. See **Builders**.
8. **Integrate the wave.** As builders finish, cherry-pick their commits. See **Integration**.
9. **Review.** When all parts of a spec are integrated, start its reviewer. See **Review**.
10. **Commit.** When a spec passes review, or its fix rounds run out, squash its work into one commit. See **Commits**.
11. **Repeat** steps 7 to 10 for each wave.
12. **Ship.** Only if the request asks: make the branch, push, open the PR, and watch CI. See **Shipping**.
13. **Clean up.** Remove every worktree and branch the run made. See **Cleanup**.
14. **Report.** Write the final report. See **Report**.

### Builders

- Start each builder with the Agent tool, `subagent_type: general-purpose`, `run_in_background: true`.
- Set `model` only when the request names one for that spec. The value is an alias such as `sonnet`.
- A lone part in its wave builds in place, in the main checkout, on the current branch.
- Two or more parts in a wave each get a worktree. Use `isolation: worktree`.
- `isolation: worktree` branches from the default branch, not HEAD. So the brief's first step tells the builder to reset its branch to the recorded base commit.
- If the spec file is not committed, the brief tells the builder to copy it from the main checkout into the same path in the worktree.
- The brief tells the builder to run the repo's setup step from CLAUDE.md before it builds. An example is `npm install`.

The brief holds these items, and nothing else:

1. The spec path. "Read it whole first. It is your brief."
2. The part: which user stories, and which files it owns.
3. The files other builders own in this wave. "Do not touch them."
4. The base commit, and the worktree steps above when it has a worktree.
5. The repo's CLAUDE.md or AGENTS.md path. "Follow it."
6. Any gap answer from an earlier stop of this part.
7. The limits and the reply contract below.

The brief never restates the spec's goals, decisions or stories in its own words.

Builder limits, stated in every brief:

- Build only the part's stories. The spec's Out of Scope is a boundary.
- Test at the seam the spec names. Do not add a lower seam.
- Run the tests for the files you change. Run the type check if the repo has one.
- Commit your work on your branch, with the repo's commit convention.
- Do not push. Do not merge. Do not open a PR.
- Do not run a deploy, an apply, a restart, a production write, or any irreversible action. Report it as a gap instead.
- Do not start subagents.
- On a gap, stop and reply with the gap block. Do not guess.

A **gap** is a decision the spec does not make. It is also a behaviour that runs today and the spec does not name.

Builder reply contract. The reply is under 15 lines:

```
Status: DONE | DONE_WITH_CONCERNS | BLOCKED | GAP
Commits: <sha> <subject>, one per line
Tests: <command> — <pass/fail counts>
Concerns: <one line each, or "none">
```

With `Status: GAP`, the reply adds the gap block:

```
Expected: <what the spec says or implies>
Found: <what the code or system shows>
Why it matters: <the effect of each choice>
Options: <A, B, ... with the builder's pick>
```

### Gaps

- The orchestrator reads the gap block.
- It answers only when the spec, the code, or a fact it checks now settles the question. It names that source.
- It sends the answer to the same builder with SendMessage. The builder continues.
- Otherwise it asks me. One question at a time, with a recommended answer.
- Other builders keep running while I answer.
- Every answer, with its source, goes in the ledger and the final report.
- A request for an irreversible or production action always goes to me.

### Integration

- Integration runs in the main checkout, on the current branch.
- Cherry-pick a finished part's commits as soon as it finishes. Within a wave, pick in spec number order, then part order. If a later part finishes first, it waits.
- An in-place part needs no cherry-pick. Its commits are already on the branch.
- On a conflict, the orchestrator resolves it itself. It keeps both sides' intent.
- After each cherry-pick, run the repo's full test suite and type check.
- If the suite fails, the orchestrator finds which part broke it. It sends the failure to that part's builder as a fix.

### Review

- One reviewer per spec. Start it with the Agent tool, `subagent_type: general-purpose`.
- The reviewer is read-only. Its brief forbids edits, commits and subagents.
- The orchestrator writes the diff from the spec's base to HEAD to a file in the scratchpad. The brief gives that path and the spec path.
- The brief gives no builder report and no summary of the build.

The reviewer checks four things, and skips style:

1. Each user story is built.
2. Each Behaviour Today line that the spec keeps still holds.
3. Each Testing Decision has a test, and that test ran. A test that exists but did not run counts as missing.
4. Nothing in the diff crosses Out of Scope.

- The reviewer may mark a finding "cannot verify from diff". The orchestrator then checks it in the code.
- The orchestrator checks each finding itself. It drops false findings, and logs why.
- It sends real findings to the builder that owns the files, with SendMessage.
- After a fix, it re-runs the full suite and starts a fresh reviewer on the new diff.
- At most two fix rounds per spec. After the second, the open findings go in the report.

### Commits

- Each spec ends as one commit on the current branch.
- The orchestrator squashes the spec's cherry-picked and fix commits into that one commit.
- The commit includes the spec file.
- The subject follows the repo's commit convention.
- The body lists open findings and gap answers, if any.
- No attribution trailer. Follow the user's global rules.

### Shipping

Only when the request asks:

- A feature branch: create it from the run's base before the first commit. Commit there.
- A push: push the branch.
- A PR: open it with `gh`. The body lists each spec, open findings and gap answers.
- CI watching: watch the PR's checks until all finish. Report green, or report each failure.
- Deploy watching: watch what the request names. Never run a deploy that the request did not ask for.

### Ledger

- The ledger is `implement-<run base short sha>.md` in the session scratchpad directory.
- It lists each part: its spec, stories, files, wave, builder agent ID, worktree path, branch, state, and commits.
- A part's state is one of `waiting`, `building`, `gap`, `built`, `integrated`, `reviewed`, `committed`, `failed`.
- It lists every worktree and branch the run created.
- It lists every gap answer with its source, and every review finding with its outcome.
- The orchestrator updates the ledger at every state change.
- After a compaction, the orchestrator reads the ledger first. It never restarts a part in state `integrated` or later.

### Failures

- A builder that fails, or replies BLOCKED, marks its part `failed`.
- Other parts in the same wave continue.
- A later part that depends on a failed spec does not start. It stays `waiting`, and the report names it.
- A failed spec gets no commit. Its integrated cherry-picks are reverted from the branch.

### Cleanup

- At the end, remove every worktree in the ledger: `git worktree unlock`, then `git worktree remove --force`.
- Delete every branch in the ledger.
- Run `git worktree prune`.
- Never touch a worktree or branch the ledger does not list.
- Before deleting a branch, check its commits are on the current branch, or belong to a `failed` part. If neither, keep it and name it in the report.

### Report

The final message holds:

- Each spec: built or failed, and its commit.
- Open review findings, per spec.
- Every gap answer, with its source.
- Every behaviour the build changed or dropped, compared to the spec's Behaviour Today.
- Parts that did not start, and why.
- Branches kept, and why.
- Ship results, if the request asked to ship.

### README

- Skill list: replace `lazy` with `implement`. Describe it in one or two lines.
- "Two of these pair up. Three stand alone." becomes true for the new set.
- The frontmatter note: `implement` carries `argument-hint`, the one extra key. Remove the `lazy` paragraph.
- "Models": the orchestrator runs on the session model. Builders inherit it, or take a model alias per spec. Background subagents raise their permission prompts in the main session. Drop the `/compact` step and the claim that a forked build cannot prompt.
- "Goals": `implement` replaces `lazy`. It draws on Matt Pocock's `implement-spec`, obra/superpowers' `subagent-driven-development`, HumanLayer's `implement-plan`, and BMAD's `bmad-build-auto`.

## Behaviour Today

`lazy` is the build skill this spec replaces.

- Takes a spec path as the argument. Kept, and widened to numbers, ranges and several specs.
- With no argument, uses the newest file in `docs/specs/`. Kept.
- Stops if the path does not exist, and names the path. Kept.
- Reads the spec whole before writing. Kept, for the orchestrator and every builder.
- Treats the spec as the brief, and the conversation as background. Kept.
- Explores the repo and follows its conventions. Kept.
- Builds every user story. Kept, spread across parts.
- Tests at the seam the spec names, and adds no lower seam. Kept, in every builder brief.
- Runs the repo's tests and type check, and fixes breakage. Kept, per builder and after each cherry-pick.
- Reports what it built and what it left out. Kept, and widened by the **Report** section.
- Builds only what the spec says. Out of Scope is a boundary. Kept.
- Does not commit and does not push. Changed: one commit per spec on the current branch (decision 5). Push only on request.
- Stops and names a gap without guessing. Changed: the builder stops, and the orchestrator answers from a named source or asks me (decision 7).
- Runs on `model: sonnet` with `effort: medium`. Dropped: the orchestrator runs on the session model, and builders take a model per spec (decision 1).
- Runs in the main chat, not a fork. Kept for the orchestrator. Builders run as subagents (decision 1).
- Carries `argument-hint`. Kept.
- The README asks for `/compact` before `/lazy`. Dropped: builders start with a fresh context, so the main chat's history does not reach them (decision 1).

## Checked Facts

- About 25 requests to implement in a subagent or in parallel, 2026-10-16 to 2026-11-26. Repos: lumen, nucleus, portaria, locus, tars, gomercury. Source: transcripts in `~/.claude/projects`, 2026-11-26.
- No session ever invoked `lazy`. Source: grep of all 310 transcripts, 2026-11-26. `cleanupPeriodDays` is 365 in `~/.claude/settings.json`.
- The lumen build of specs 016 to 023 ran waves, worktree builders and cherry-pick integration. The user then asked for a worktree cleanup. Source: session `fa372c8c`, 2026-11-17.
- Two builder briefs warned of a stale worktree base and an uncommitted spec. Source: sessions `a8265b1e` (lumen) and `8580985f` (nucleus).
- A leftover worktree `agent-a19485209e546fb1d` exists in nucleus. Source: `git worktree list`, 2026-11-26.
- No repo sets `worktree.baseRef` or has a `.worktreeinclude`. Source: lumen, nucleus, portaria and locus `.claude/`, 2026-11-26.
- `isolation: worktree` branches from the default branch unless `worktree.baseRef: "head"` is set. It keeps worktrees that hold changes. Source: code.claude.com/docs/en/worktrees, 2026-11-26.
- Background subagents raise permission prompts in the main session. A subagent inherits the session's permission mode. Source: code.claude.com/docs/en/sub-agents, 2026-11-26.
- Subagents have no `AskUserQuestion`. The Agent tool's `model` takes an alias. Source: code.claude.com/docs/en/sub-agents, 2026-11-26.
- A `context: fork` skill does not see the conversation history. Source: code.claude.com/docs/en/skills, 2026-11-26.
- Claude Code version is 2.1.322. Source: `claude --version`, 2026-11-26.
- Matt Pocock's `implement-spec` uses a ticket frontier, a worktree per ticket, a merger subagent, and one final review. Source: mattpocock/skills at `6f7f783`, 2026-11-26.
- obra/superpowers' `subagent-driven-development` is serial. It uses a reviewer per task, a five-round fix loop, a ledger, and logged rulings. Source: obra/superpowers at `22f0b46`, 2026-11-26.
- HumanLayer's `implement-plan` uses an Expected / Found / Why it matters block, and Sonnet implementers. Source: humanlayer/humanlayer, 2026-11-26.
- BMAD's `bmad-build-auto` judges from the diff since a recorded base revision, not from the subagent's report. Source: bmad-code-org/BMAD-METHOD, 2026-11-26.
- spec-kit marks parallel tasks with `[P]`, and runs tasks that touch the same files in sequence. Source: github/spec-kit, 2026-11-26.

## Testing Decisions

This repo holds Markdown skills. `implement` has no script, so it has no unit test. Do not add a test runner.

The seam is the skill's effect on a repo. A **seam** is a place where a test replaces a real part with a fake one. The real part is a project repo. The fake is a small fixture repo with fixture specs.

Verify by running `/implement` on fixture repos and reading the git history, the worktree list, and the report. Test what the run does. Do not test the wording of the prose.

Cover these cases:

1. One spec with one part. It builds in place. No worktree is made. One commit holds the code and the spec.
2. Two specs that touch different files. They build in one wave, in two worktrees. Both commits land in number order. No worktree or branch remains.
3. Two specs that share a file. They build in two waves.
4. One spec with two independent stories in different files. It splits into two parallel parts and ends as one commit.
5. A local commit that is not pushed. Each worktree builder starts from it.
6. An uncommitted spec file. Each worktree builder has the spec.
7. A spec with a gap that the code settles. The orchestrator answers, names the source, and the report lists it.
8. A spec with a gap that nothing settles. The orchestrator asks one question with a recommended answer.
9. A build that leaves out a story. The reviewer finds it, and a fix round adds it.
10. A spec path that does not exist. The run stops and builds nothing.
11. A request with "push and watch CI". The run pushes and reports the CI result.
12. A pre-existing worktree the run did not make. It survives cleanup.

No similar tests exist in the codebase. `docs/specs/create-sandbox-one-shot.md` uses the same fixture approach.

## Out of Scope

- Changes to `grill` or `spec`. `/spec` still stops at the path.
- A Parts section in the spec template.
- A separate merger subagent.
- An approval step before builders start.
- Changes to `worktree.baseRef` or `.worktreeinclude` in any repo.
- Cleanup of worktrees from earlier sessions, such as the one in nucleus.
- Running deploys or production actions without an explicit request.
- Cost or token budgets per run.

## Further Notes

Ideas considered and not taken:

- Pocock's merger subagent. The orchestrator already resolves README and catalog conflicts well.
- superpowers' serial-only rule and its five-round fix loop.
- BMAD's foreground-only subagents.
- ccpm's stop on every conflict.
- spec-kit's checklist gate before the build.

Anthropic's best-practices page warns that a reviewer "asked to find problems will always find *something*". The orchestrator checks every finding for this reason.

Simon Willison notes that review speed limits parallel agents. One commit per spec keeps each review small.
