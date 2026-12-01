# Skills

My personal skills for everyday development using AI.

The repo is the source of truth. I symlink it into whichever agent I use, so the skills travel with me. Each `SKILL.md` is plain Markdown with `name` and `description` only.

`implement` and `implement-old-skill` carry one extra key, `argument-hint`. Claude Code shows it as a hint for the argument. Other agents ignore it.

`implement-old-skill` also carries `disable-model-invocation: true`. Claude Code keeps it out of the model's context, and runs it only when I type it.

## Install

```sh
rm -f ~/.claude/skills && ln -s /home/gian/skills/skills ~/.claude/skills
```

The `rm -f` matters. If `~/.claude/skills` already exists, plain `ln -s` links *into* it and creates a nested `skills/skills` instead of replacing the link. `rm -f` deletes a symlink but refuses to delete a real directory, so it cannot destroy skills that live there for real.

## Skills

Three of these chain together. The rest stand alone.

- **grill** — interviews me until the core idea is clear, then summarises and waits. Asks one question at a time, discovers facts itself, and defaults anything cheap to change. Ends with an **Assumed** list of every default it took. I change defaults and it summarises again; I confirm and it runs `/spec`.
- **spec** — turns the conversation into a numbered spec at `docs/specs/<NNN>-<name>.md`. No interview, no issue tracker, no setup step. It reports the path and stops.
- **implement** — builds one or more specs in the main chat. It runs only targeted tests while it builds, runs the full suite once, then reviews each spec with a fresh reviewer and fixes what it finds. History keeps every commit.
- **implement-old-skill** — the earlier `implement`. It splits specs into parts and builds them in parallel subagents. It runs only when I type it.
- **create-sandbox** — writes a `.devcontainer/` that runs Claude with permission checks off, behind a deny-by-default firewall. It interviews me the way `grill` does, shows its decisions, and waits before writing.
- **retro** — reads my past transcripts, finds where I corrected the agent, and traces each correction to a line in a skill here. Writes a report with proposed edits to `docs/retros/`, then waits. Applies the edits I pick. Never commits.

All six use one house style, taken from Simplified Technical English (ASD-STE100) without its controlled vocabulary: one idea per sentence, active voice, one word for one meaning. Shorter specs cost fewer tokens and leave a smaller model less room to guess.

## Models

The interview needs the best model. The build does not always.

No skill carries a `model` key. Each runs on the session model, which is my best one.

`implement` builds in the main chat, on the session model. It does not run as a fork. A fork does not see the conversation, and the build must talk to me.

Its one subagent is the reviewer. It inherits the session model, and sees only the spec and the diff.

Some specs deserve the big model and some do not, and only I know which. So `/spec` stops at the path, and I pick the session model before I type `/implement`.

## Sandboxing

`create-sandbox` exists so I can turn permission checks off without turning safety off.

It reads the project and tests the image the project already has. It reuses that image only when it carries a toolchain, and writes a fresh one otherwise. It also detects whether the image runs as root. Root matters: Claude Code refuses bypass mode as root unless `IS_SANDBOX=1` is set.

It enables bypass mode in both places I start Claude. The VSCode extension needs two settings keys. The container shell needs a `--dangerously-skip-permissions` alias. Setting one and not the other still leaves me answering prompts.

The container denies network egress by default and allows a short list of hosts. That is the part that makes the trade sound — the flag's own warning says to use it only without open internet. A script inside the container drops the rules when a one-off task needs them gone, with no rebuild.

It mounts all of `~/.claude`, read-write, so token refresh survives and my skills, settings and plugins come with it. A symlink under `~/.claude` that points at an absolute host path would dangle inside, so each such target gets its own bind mount. The trade is that a permission-free Claude can read my other projects' transcripts.

## Transcripts

`retro` exists because my corrections never reached the skills. I stop the agent, say what is wrong, and the fix holds for one session.

Claude Code already saves every session as a JSONL transcript under `~/.claude/projects/`. So the corrections are on disk. `retro` mines them.

A script beside the skill, `extract.py`, does the reading. It keeps only my own messages, each with the agent text before it, from sessions that used a skill from this repo. The model reads that, not the raw transcripts, which are mostly tool output.

Each report lists the sessions it read, and the next run skips them. One correction counts once.

Claude Code deletes transcripts after 30 days by default. I set `cleanupPeriodDays` to 365 in `~/.claude/settings.json`, so the record outlives the gap between retros. `retro` warns when the setting drops under 90.

## Goals

`grill` and `spec` are simplifications of Matt Pocock's skills. His versions are excellent but slow to produce a result, so mine trade depth for speed.

- `grill` replaces the exhaustive decision-tree walk with the questions whose answers change the shape of the work.
- `spec` keeps every section of his template and cuts the prose, rather than cutting content.

`implement` replaces `lazy`, a build skill I never used. It draws on four skills:

- Matt Pocock's `implement-spec`
- obra/superpowers' `subagent-driven-development`
- HumanLayer's `implement-plan`
- BMAD's `bmad-build-auto`

Matt's originals stay installed. When a decision deserves fifty questions, `/grill-me` is still there.
