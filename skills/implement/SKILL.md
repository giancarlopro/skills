---
name: implement
description: Build one or more specs from docs/specs/ in the main conversation. Runs only targeted tests while building, runs the full suite once, then reviews each spec with a fresh reviewer and fixes what it finds. Use after /spec, or when the user asks to implement a spec.
argument-hint: <spec paths or numbers, or a range; optional request such as "push and open a PR">
---

Build the specs the user names. Build them yourself, in this conversation.

Each spec is the brief. The rest of the conversation is background. When the two disagree, follow the spec.

## Words

- A **targeted test** is a test that covers the code you changed. Examples: one test file, one package, one test name filter.
- The **full run** is the repo's whole test suite, plus its type check and lint when the repo has them.
- A **gap** is a decision the spec does not make. A behaviour that runs today and the spec does not name is also a gap.
- A **reviewer** is a fresh subagent that checks one spec against its diff.

## Input

The argument holds spec paths, spec numbers, or a range. It may also hold a free-text request.

- A number `NNN` resolves to `docs/specs/NNN-*.md`.
- A range "A to B" resolves to every spec numbered A through B that exists.
- With no spec in the argument, use the newest numbered file in `docs/specs/`.
- If a path or number does not resolve, stop. Name what you tried. Build nothing.

## Process

1. Read each spec whole. Read the repo's CLAUDE.md or AGENTS.md. Find the command that runs one test file or one package.
2. Build the specs in number order. Record the HEAD commit before each spec starts. That commit is the spec's base.
3. While you build, run only targeted tests. Type-check or compile only the changed package, when the tool allows it. Never run the full suite while you build.
4. Commit in logical steps, in the repo's commit convention. The spec's first commit includes the spec file. Add no attribution trailer.
5. After every spec is built, do the full run once.
6. Start one reviewer per spec. Start all reviewers at once. See **Review**.
7. Fix the full run's failures and the real findings in review rounds. Check each fix with targeted tests. Commit the fixes.
8. If any round changed code, do the full run once more. If no round changed code, skip it.
9. Create a feature branch, push, open a PR with `gh`, or watch CI only when the request asks. Create the branch before the first commit.
10. Report. See **Report**.

## Gaps

- Answer a gap yourself when the spec, the code, or a fact you check now settles it. Name that source.
- Otherwise ask the user one question, with a recommended answer.
- An irreversible or production action always goes to the user.

## Review

Write each spec's diff, from its base to HEAD, to a file in the scratchpad.

The reviewer's brief gives only the spec path and the diff file path. It gives no build report and no conversation. It forbids edits, commits, test runs, and subagents.

The brief tells the reviewer to check four things, and to skip style:

1. Each user story is built.
2. Each Behaviour Today line that the spec keeps still holds.
3. Each Testing Decision has a test in the diff.
4. Nothing in the diff crosses Out of Scope.

Each finding is one line. The reply ends with a count of findings, or with "No findings."

```
[Missing|Changed|Extra] — <file and section> — <what the spec says> — <what the build says>
```

Check each finding yourself before you act. Drop a false finding, and say why in the report. Confirm from the full run's output that each new test ran.

Allow at most two review rounds per spec. Start a second reviewer only for a spec whose fixes changed behaviour. After the second round, open findings go in the report.

## Report

The final message holds:

- Each spec, and its commits.
- The full run result.
- Open review findings, per spec.
- Every gap answer, with its source.
- Every behaviour the build changed or dropped, compared to the spec's Behaviour Today.
- Ship results, if the request asked to ship.
