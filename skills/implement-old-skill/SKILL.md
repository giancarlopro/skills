---
name: implement-old-skill
disable-model-invocation: true
description: Build one or more specs from docs/specs/. Splits them into parts, builds parts in parallel subagents, reviews each spec against its diff, and commits one commit per spec. Use after /spec, or when the user asks to implement a spec in a subagent or in parallel.
argument-hint: <spec paths or numbers, or a range; optional request such as "push and watch CI">
---

Build the specs the user names.

You are the **orchestrator**. You plan, hand out work, merge, and report. You do not write the feature code.

Each spec is the brief. Treat the rest of the conversation as background. When the two disagree, follow the spec.

## Words

- A **part** is a set of user stories from one spec that touch their own files.
- A **wave** is a set of parts that share no file. Parts in one wave build at the same time.
- A **builder** is a subagent that builds one part.
- A **reviewer** is a fresh subagent that checks one spec against its diff.
- A **gap** is a decision the spec does not make. A behaviour that runs today and the spec does not name is also a gap.
- A **seam** is a place where a test replaces a real part with a fake one.
- The **ledger** is the progress file for the run.

## Input

The argument holds spec paths, spec numbers, or a range. It may also hold a free-text request.

- A number `NNN` resolves to `docs/specs/NNN-*.md`.
- A range "A to B" resolves to every spec numbered A through B that exists.
- With no spec in the argument, use the newest numbered file in `docs/specs/`.
- If a path or number does not resolve, stop. Name what you tried. Build nothing.

The request may ask for a feature branch, a push, a PR, CI watching, or deploy watching. It may also name a model for a spec.

## Process

1. **Read.** Read each spec whole. Read the repo's CLAUDE.md or AGENTS.md. Explore enough code to know which files each user story touches.
2. **Split.** Split each spec into parts. A spec whose stories all touch shared files is one part.
3. **Plan waves.** Put parts into waves. Parts in one wave share no file. A part that needs another part's output goes in a later wave. Parts of a spec that depends on another spec go after that spec's parts.
4. **Print the plan.** Print each wave and its parts. For each part, print its spec, its stories, and its files. Then start. Do not wait for approval.
5. **Record the base.** Record the current HEAD commit as the run's base. Record each wave's base before the wave starts. Record each spec's base before its first part starts.
6. **Write the ledger.** See **Ledger**.
7. **Build a wave.** Start one builder per part in the wave, all at once, in the background. See **Builders**.
8. **Integrate the wave.** As builders finish, cherry-pick their commits. See **Integration**.
9. **Review.** When all parts of a spec are integrated, start its reviewer. See **Review**.
10. **Commit.** A spec is ready when it passes review, or its fix rounds run out. When every spec in the wave is ready, rebuild the wave's commits. See **Commits**.
11. **Repeat** steps 7 to 10 for each wave. Before each wave after the first starts, re-check its parts' file lists against the code as it is now. If an earlier wave changed a part's files, re-plan the remaining waves. Print the new plan.
12. **Ship.** Only if the request asks. See **Shipping**.
13. **Clean up.** Remove every worktree and branch the run made. See **Cleanup**.
14. **Report.** Write the final report. See **Report**.

## Builders

Start each builder with the Agent tool. Use `subagent_type: general-purpose` and `run_in_background: true`.

Set `model` only when the request names one for that spec. The value is an alias, such as `sonnet`. Otherwise the builder runs on the session model.

A lone part in its wave builds in place. It works in the main checkout, on the current branch.

Two or more parts in a wave each get a worktree. Use `isolation: worktree`. Record each worktree path and branch in the ledger.

`isolation: worktree` branches from the default branch, not from HEAD. So the brief's first step tells the builder to reset its branch to the recorded base commit.

If the spec file is not committed, the brief tells the builder to copy it from the main checkout. It goes to the same path in the worktree.

The brief tells the builder to run the repo's setup step from CLAUDE.md before it builds. An example is `npm install`.

### Brief

The brief holds these items, and nothing else:

1. The spec path. "Read it whole first. It is your brief."
2. The part: which user stories, and which files it owns.
3. The files other builders own in this wave. "Do not touch them."
4. The base commit. With a worktree, add the worktree steps above.
5. The repo's CLAUDE.md or AGENTS.md path. "Follow it."
6. Any gap answer from an earlier stop of this part.
7. The limits and the reply contract below.

Never restate the spec's goals, decisions, or stories in your own words. Point at the spec.

### Limits

State these limits in every brief:

- Build only the part's stories. The spec's Out of Scope is a boundary.
- Follow the conventions and vocabulary the code already uses.
- Test at the seam the spec names. Do not add a lower seam.
- Run the tests for the files you change. Run the type check if the repo has one.
- Commit your work on your branch, with the repo's commit convention.
- Do not push. Do not merge. Do not open a PR.
- Do not run a deploy, an apply, a restart, a production write, or any irreversible action. Report it as a gap instead.
- Do not start subagents.
- On a gap, stop and reply with the gap block. Do not guess. A gap is a decision the spec does not make. A behaviour that runs today and the spec does not name is also a gap.

### Reply contract

State this contract in every brief. The reply is under 15 lines:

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

## Gaps

Read the gap block.

Answer it yourself only when the spec, the code, or a fact you check now settles the question. Name that source. Send the answer to the same builder with SendMessage. The builder continues.

Otherwise, ask the user. Ask one question at a time, with a recommended answer. Other builders keep running while the user answers.

A request for an irreversible or production action always goes to the user.

Write every answer, with its source, in the ledger and the final report.

## Integration

Integration runs in the main checkout, on the current branch.

Cherry-pick a part's commits as soon as the part finishes. Within a wave, pick in spec number order, then part order. If a later part finishes first, it waits.

An in-place part needs no cherry-pick. Its commits are already on the branch.

On a conflict, resolve it yourself. Keep the intent of both sides.

After each cherry-pick, run the repo's full test suite and type check.

If the suite fails, find which part broke it. Send the failure to that part's builder as a fix, with SendMessage.

## Review

Start one reviewer per spec. Use the Agent tool with `subagent_type: general-purpose`.

Write the diff from the spec's base to HEAD to a file in the scratchpad. The brief gives that path and the spec path.

The brief gives no builder report and no summary of the build.

The reviewer is read-only. Its brief forbids edits, commits, and subagents.

The brief tells the reviewer to check four things, and to skip style:

1. Each user story is built.
2. Each Behaviour Today line that the spec keeps still holds.
3. Each Testing Decision has a test, and that test ran. A test that exists but did not run counts as missing.
4. Nothing in the diff crosses Out of Scope.

The brief gives the reviewer this reply contract. Each finding is one line:

```
[Missing|Changed|Extra|Style] — <file and section> — <what the spec says> — <what the build says>
```

The reply ends with a count of findings, or with "No findings."

The reviewer marks a finding it cannot check from the diff "cannot verify from diff". Check those findings in the code yourself.

Check each finding yourself before you act. Drop a false finding, and write why in the ledger.

Send each real finding to the builder that owns its files, with SendMessage. After the fix, run the full suite again. Then start a fresh reviewer on the new diff.

Allow at most two fix rounds per spec. After the second, the open findings go in the report.

## Commits

Each spec ends as one commit on the current branch.

- Hold each spec's squash until every spec in its wave is reviewed.
- Then rebuild the wave's commits from the wave's base, in spec number order.
- For each spec, put its cherry-picked and fix commits on the rebuilt branch. Run one `git reset --soft` to the commit before them. Then commit once.
- If the rebuild hits a conflict, keep the separate commits. Name them in the report.
- Include the spec file in the commit.
- Write the subject in the repo's commit convention.
- List open findings and gap answers in the body, if any.
- Add no attribution trailer. Follow the user's global rules.

## Shipping

Do this only when the request asks:

- **Feature branch.** Create it from the run's base before the first commit. Commit there.
- **Push.** Push the branch.
- **PR.** Open it with `gh`. The body lists each spec, its open findings, and its gap answers.
- **CI watching.** Watch the PR's checks until all finish. Report green, or report each failure.
- **Deploy watching.** Watch what the request names. Never run a deploy that the request did not ask for.

Without a request, make no branch, no push, and no PR.

## Ledger

The ledger is `implement-<run base short sha>.md` in the session scratchpad directory.

It lists each part with these fields:

- spec, stories, files, wave
- builder agent ID, worktree path, branch
- state, commits

A part's state is one of `waiting`, `building`, `gap`, `built`, `integrated`, `reviewed`, `committed`, `failed`.

The ledger also lists:

- each wave's base commit
- every worktree and branch the run created
- every gap answer, with its source
- every review finding, with its outcome

Update the ledger at every state change.

After a compaction, read the ledger first. Never restart a part in state `integrated` or later.

## Failures

A builder that fails, or replies BLOCKED, marks its part `failed`.

Other parts in the same wave continue.

A later part that depends on a failed spec does not start. It stays `waiting`, and the report names it.

A failed spec gets no commit. Revert its integrated cherry-picks from the branch.

## Cleanup

At the end, clean up only what the ledger lists:

1. For each worktree in the ledger, run `git worktree unlock`, then `git worktree remove --force`.
2. Delete a branch in the ledger when its part's state is `committed` or `failed`.
3. Keep any other branch, and name it in the report.
4. Run `git worktree prune`.

Never touch a worktree or branch the ledger does not list.

## Report

The final message holds:

- Each spec: built or failed, and its commit.
- Open review findings, per spec.
- Every gap answer, with its source.
- Every behaviour the build changed or dropped, compared to the spec's Behaviour Today.
- Parts that did not start, and why.
- Branches kept, and why.
- Separate commits kept after a failed rebuild, per spec.
- Ship results, if the request asked to ship.
