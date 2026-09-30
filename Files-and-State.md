# Files and State

Orqadence writes to two folders in the Target repo. One is committed, the other ignores itself.

## `.orqadence/` (committed)

| Path | Holds |
|---|---|
| `config.json` | The App, model and effort per Stage, `typesafe`, `max_tickets`, the Judgment floors |
| `skills.json` | The Skill manifest: each job's Delegate skill |
| `installed-skills.json` | The record of the skills `init` installed, with their pinned sources |
| `skills/orqa-*/` | The skill files: the Stage skills, `orqa-create-pr`, the installed Delegate skills |

Commit it with the links in `.agents/skills/` and `.claude/skills/`. Every checkout then runs the same text, and a new version of any skill reaches the repo only as a change someone reviews. A Ticket runs the skills of its base branch.

## `.orqadence-local/` (ignored)

Made by `orqa init` with a `.gitignore` of `*` inside. What depends on the machine, the person or the run:

| Path | Holds |
|---|---|
| `orchestrator.log` | One line per event, the same words as RECENT |
| `state.json` | The live or saved run, so `/continue` can resume it |
| `lock` | One run per Target repo |
| `runs/<ticket>/` | The Ticket's **run directory**: each Stage's result files (`implement.md`, `review-<round>.md`, `verdict-<round>.md`, `fix-<round>.md`), the diffs and the Debate transcripts, all flat text. It doubles as the Review's sandbox, so build scratch lands there too, pruned when the PR opens |
| `worktrees/<ticket>/` | One git worktree per Ticket, removed when its PR merges; the branch is kept |
| `typesafe-key` | The TypeSafe key, readable only by you |
| `config.json` | Per-person settings: the Moshi token and minutes, the personal-skills switch |
| `prices.json` | Model list prices from LiteLLM's catalog, for the Epic summary's cost |

`orqa` opens the Shell only once `.orqadence-local/` exists.

## Resuming

`/stop-work`, `/exit`, a closed terminal or a crash leave the run saved in `state.json`; agent panes keep running in herdr. `/continue` resumes: with herdr's integration installed, each Stage's session is picked up by its id; otherwise the Stage starts fresh. Questions are never saved: on resume each is derived again from the live session or the Stage's result file.

Starting another run while one is saved asks first; yes discards the saved one.

## Cleaning up by hand

Everything under `.orqadence-local/` can be deleted when no run is live. Worktrees are git worktrees: remove them with `git worktree remove` or `git worktree prune` after deleting the folder, so git forgets them.
