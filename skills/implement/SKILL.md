---
name: implement
description: Build one or more specs from docs/specs/. Builds in the main conversation by default, and starts parallel builder subagents only when the parts are large and independent. Tests only the changed code while it builds, runs the full suite once at the end, reviews each spec in a fresh subagent, and commits one commit per spec. Use after /spec, or when the user asks to implement a spec.
argument-hint: <spec paths or numbers, or a range; optional request such as "push and watch CI">
---

Build the specs the user names.

Each spec is the brief. Treat the rest of the conversation as background. When the two disagree, follow the spec.

You build the code yourself, in this conversation. A subagent is the exception. Start one only when **Builders** allows it.

## Words

- A **part** is a set of user stories from one spec that touch their own files.
- A **builder** is a subagent that builds one part in its own worktree.
- A **reviewer** is a fresh subagent that checks one spec against its diff.
- A **gap** is a decision the spec does not make. A behaviour that runs today and the spec does not name is also a gap.
- A **seam** is a place where a test replaces a real part with a fake one.
- A **targeted test** is a test that covers the code you changed. Examples: one test file, one package, one test name filter.
- The **full check** is the repo's whole test suite plus its type check and lint, if the repo has them.

## Input

The argument holds spec paths, spec numbers, or a range. It may also hold a free-text request.

- A number `NNN` resolves to `docs/specs/NNN-*.md`.
- A range "A to B" resolves to every spec numbered A through B that exists.
- With no spec in the argument, use the newest numbered file in `docs/specs/`.
- If a path or number does not resolve, stop. Name what you tried. Build nothing.

The request may ask for a feature branch, a push, a PR, CI watching, or deploy watching. It may also name a model for a spec.

## Process

1. **Read.** Read each spec whole. Read the repo's CLAUDE.md or AGENTS.md. Find the files each user story touches, and the command that runs one test file.
2. **Choose.** Decide where each part builds: in place, or in a builder. See **Builders**. The default is in place.
3. **Print the plan.** Print one line per spec: its parts, and where each part builds. When you start a builder, give the reason in one line. Then start. Do not wait for approval.
4. **Record the base.** Record the current HEAD commit as the run's base.
5. **Build.** Build the specs in number order. Start any builders first, so they run while you build. See **Testing while you build**.
6. **Commit each spec.** When a spec's parts are built and their targeted tests pass, commit the spec. See **Commits**.
7. **Run the full check.** Run it once, after every spec is committed. Fix each failure. Then run the full check once more.
8. **Review.** Start one reviewer per spec, all at once. See **Review**.
9. **Ship.** Only if the request asks. See **Shipping**.
10. **Clean up.** Remove every worktree and branch the run made.
11. **Report.** See **Report**.

## Testing while you build

This rule holds for every language and every repo.

- While you build, run only targeted tests. Run the tests for the code you changed, and the tests you wrote.
- Type-check or compile only the package or module you changed, when the tool allows it.
- Do not run the full suite while you build. It is slow, and a targeted test gives the same signal for your change.
- Run the full check once, at step 7. A failure there in code you did not touch is still yours to fix, if your change caused it.
- Aim to build each story right the first time. Read the code around the change before you edit. The full check and the review catch what is left.

## Builders

Build in place by default. In place means in the main checkout, on the current branch, in this conversation. You already hold the context, and a builder must gather it again.

Start builders only when all of these are true:

1. Two or more parts share no file.
2. No part needs another part's output. Sequential phases of the same feature are one part.
3. Each part is large. It touches about five files or more, or it is about 300 changed lines or more.

When the rules hold, build one part yourself, in place. Start a builder for each other part. Never start a builder for a lone part. Never start a subagent to explore, to plan, or to fetch a page you can read yourself.

Use at most four builders at a time.

A part that needs another part's output starts as soon as that part is merged. Do not wait for unrelated parts.

### Worktrees

Create each builder's worktree yourself, before you start it:

```
git worktree add -b implement/<spec>-<part> <path> <run base>
```

Put the path outside the repo, next to it. Do not use `isolation: worktree`. It branches from the default branch, and it fails on Windows.

If the spec file is not committed, copy it into the worktree, at the same path.

Start each builder with the Agent tool. Use `subagent_type: general-purpose` and `run_in_background: true`. Set `model` only when the request names one for that spec.

### Brief

The brief holds these items, and nothing else:

1. The spec path. "Read it whole first. It is your brief."
2. The part: which user stories, and which files it owns.
3. The files other parts own. "Do not touch them."
4. The worktree path and branch. "Work only there. Run the repo's setup step from CLAUDE.md first."
5. The repo's CLAUDE.md or AGENTS.md path. "Follow it."
6. The limits and the reply contract below.

Never restate the spec's goals, decisions, or stories in your own words. Point at the spec.

### Limits

State these limits in every brief:

- Build only the part's stories. The spec's Out of Scope is a boundary.
- Follow the conventions and vocabulary the code already uses.
- Test at the seam the spec names. Do not add a lower seam.
- Run only targeted tests: the tests for the files you change, and the tests you write. Do not run the full suite.
- Make one commit for the part, with the repo's commit convention.
- Do not push. Do not merge. Do not open a PR. Do not start subagents.
- Do not run a deploy, an apply, a restart, a production write, or any irreversible action. Report it as a gap.
- On a gap that is easy to reverse, take the option you would pick. Name it under Concerns, and continue.
- On a gap that is hard to reverse, or that goes against the spec, stop and reply with the gap block.

### Reply contract

State this contract in every brief. The reply is under 15 lines:

```
Status: DONE | DONE_WITH_CONCERNS | BLOCKED | GAP
Commit: <sha> <subject>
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

### Merge

When a builder finishes, cherry-pick its commit onto the current branch. On a conflict, resolve it yourself. Keep the intent of both sides.

After the cherry-pick, run the targeted tests for the files the part touched. Do not run the full suite.

If a test fails, fix it yourself when the fix is small. Otherwise send the failure to the builder with SendMessage.

## Gaps

Answer a gap yourself when the spec, the code, or a fact you check now settles it. Name that source.

Otherwise, when the choice is easy to reverse, take the option you would pick, continue, and list it in the report.

Ask the user only when the choice is hard to reverse, or goes against the spec. Put all open questions in one AskUserQuestion call, each with a recommended answer. Keep building what does not depend on the answers.

A request for an irreversible or production action always goes to the user.

## Review

Start one reviewer per spec, after the full check passes. Use the Agent tool with `subagent_type: general-purpose`. Start all reviewers at once.

Write each spec's diff to a file in the scratchpad. Write the full check output to a file too. The brief gives the spec path and both file paths.

The brief gives no build report and no summary of the build.

The reviewer is read-only. Its brief forbids edits, commits, test runs, and subagents.

The brief tells the reviewer to check four things, and to skip style:

1. Each user story is built.
2. Each Behaviour Today line that the spec keeps still holds.
3. Each Testing Decision has a test, and that test ran in the full check output.
4. Nothing in the diff crosses Out of Scope.

The brief gives the reviewer this reply contract. Each finding is one line:

```
[Missing|Changed|Extra] — <file and section> — <what the spec says> — <what the build says>
```

The reply ends with a count of findings, or with "No findings."

Check each finding yourself before you act. Drop a false finding, and say why in the report.

Fix the real findings yourself. Run the targeted tests for each fix. When every fix in the round is in, run the full check once. Amend the spec's commit, or add a fix commit when amending would reorder history.

Start a fresh reviewer only for a spec whose fixes changed behaviour. Allow at most two review rounds per spec. After the second, the open findings go in the report.

## Commits

Each spec ends as one commit on the current branch.

- In place, commit the spec once its parts are built and their targeted tests pass.
- With builders, commit your own part, then cherry-pick each builder's commit. Squash the spec's commits with one `git reset --soft` when they are adjacent. If they are not adjacent, keep them separate and name them in the report.
- Include the spec file in the commit.
- Write the subject in the repo's commit convention.
- List gap answers and open findings in the body, if any.
- Add no attribution trailer. Follow the user's global rules.

## Shipping

Do this only when the request asks:

- **Feature branch.** Create it from the run's base before the first commit. Commit there.
- **Push.** Push the branch.
- **PR.** Open it with `gh`. The body lists each spec, its open findings, and its gap answers.
- **CI watching.** Watch the PR's checks until all finish. Report green, or report each failure.
- **Deploy watching.** Watch what the request names. Never run a deploy that the request did not ask for.

Without a request, make no branch, no push, and no PR.

## Failures

A builder that fails, or replies BLOCKED, fails its part. Build that part yourself, in place, unless the cause is a gap for the user.

A spec that cannot be built gets no commit. Name it in the report, with the cause.

## Cleanup

Remove only what the run made:

1. Run `git worktree remove --force` on each worktree the run created.
2. Delete each `implement/` branch whose commit is on the current branch.
3. Keep any other branch, and name it in the report.
4. Run `git worktree prune`.

## Report

The final message holds:

- Each spec: built or failed, and its commit.
- Where each part was built, and why any builder was started.
- The full check result.
- Open review findings, per spec.
- Every gap answer, with its source. Mark the ones you picked without asking.
- Every behaviour the build changed or dropped, compared to the spec's Behaviour Today.
- Branches kept, and why.
- Ship results, if the request asked to ship.
