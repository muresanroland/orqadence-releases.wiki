# Setting Up a Target Repo

A **Target repo** is the repository whose Epic you want worked on. Orqadence is run from inside it. Set it up once, from a herdr pane in the repo:

```bash
orqa init
```

`init` is interactive: it asks a few questions and prints what it did. It is safe to run again; it asks before touching anything it installed earlier.

## What `init` does

1. **Installs the shipped skills** into `.orqadence/skills/`, each linked from `.agents/skills/` and `.claude/skills/` by a relative folder link: the five Stage skills (`orqa-stage-implement`, `orqa-stage-review`, `orqa-stage-moderate`, `orqa-stage-fix`, `orqa-stage-address`) and `orqa-create-pr`. These files are yours to edit from then on. When they are already installed, `init` asks whether to cancel, refresh only the skills not edited since install, or overwrite everything.
2. **Prefixes every skill it installs with `orqa-`**, in its folder and its `SKILL.md`, so none collides with a skill of your own. An install from before that convention is renamed, its links, picks and record with it.
3. **Moves older installs**: a Stage skill an older `init` put in `.agents/skills` moves into `.orqadence/skills` with a link left behind; skills at user level (`~/.agents/skills`) are copied in, edits kept. It also removes the lines an older Orqadence added to `.git/info/exclude` and the `.orqadence/` line from `.gitignore`.
4. **Offers `bd init`** when the repo has no beads workspace.
5. **Offers the beads docs setup** the skills read, writing only what is missing: `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`, and an "Agent skills" block in `CLAUDE.md` (or `AGENTS.md` when there is no `CLAUDE.md`).
6. **Asks about TypeSafe**: "Use TypeSafe to judge plans, Wakes and disputed Findings?", yes by default. Yes asks for the key and keeps it in `.orqadence-local/typesafe-key`; an empty key means no. With `TYPESAFE_API_KEY` set it is on without asking. On or off is recorded in `.orqadence/config.json`. Yes also installs the `orqa-typesafe-ai` skill.
7. **Installs each job's default Delegate skill**, pinned by commit: `orqa-tdd`, `orqa-code-review`, `orqa-ponytail`, `orqa-caveman`, `orqa-ponytail-review`, `orqa-resolving-merge-conflicts`. See [[Skills]].
8. **Asks about On call**: "Ring your phone through Moshi when a Question waits?". Yes asks for the Moshi token, kept in `.orqadence-local/config.json`. See [[On Call]].
9. **Offers herdr's integration** for `claude` and `codex` when it is missing or outdated, listing what each install writes. Without it, `/continue` starts those Stages fresh instead of resuming them.
10. **Runs a preflight** and reports anything still missing. See [[Troubleshooting]] for each message.

A non-interactive `init` (no terminal on stdin) takes the defaults: it writes the docs, leaves TypeSafe on only where it is already on with a kept key, and leaves On call off.

## What gets committed

Commit `.orqadence/` and the skill links. It holds the settings every checkout should share:

| File | Holds |
|---|---|
| `.orqadence/config.json` | The App, model and effort per Stage, TypeSafe on or off, `max_tickets`, the Judgment floors |
| `.orqadence/skills.json` | The Skill manifest: which skill each job delegates to |
| `.orqadence/installed-skills.json` | The record of the skills `init` installed, with their pinned sources |
| `.orqadence/skills/` | The skill files themselves |
| `.agents/skills/orqa-*`, `.claude/skills/orqa-*` | Relative links into `.orqadence/skills/` |

A Ticket runs the skills of its base branch, so a skill edit reaches Tickets once it is merged. `init` also writes `.orqadence-local/` with a `.gitignore` of `*` inside, so that folder ignores itself; `init` adds nothing to the repo's own `.gitignore`.

## Upgrading a checkout from an older Orqadence

In a checkout an older Orqadence set up, `init` first lists the run files it left in `.orqadence/` (state, log, runs, worktrees), naming each worktree with uncommitted changes, and asks to delete them. Yes removes the worktrees, keeps their branches, and loses the saved run. No, or nobody answering, stops `init` with nothing changed.

## Next

[[Running an Epic]]
