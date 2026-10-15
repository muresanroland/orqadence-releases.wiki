# Files and State

Orqadence writes to two folders in the Target repo. One is committed, the other ignores itself.

## `.orqadence/` (committed)

| Path | Holds |
|---|---|
| `config.json` | The App, model and effort per row, the switches (`typesafe`, `rebase_auto`, `address_pr_comments_auto`, `agent_merge`, `release_on`, `graphify`), the caps, the Judgment floors, the review bots, the Ticket `labels` and the Release template (`release`). See [[Configuration]] |
| `skills.json` | The Skill manifest: each job's Delegate skill, and the Shipped skills kept at an older version |
| `installed-skills.json` | The record of the Shipped skill files written, each with its text and the orqa version that wrote it |
| `skills/orqa-*/` | The skill files: the Stage skills, the Brainstorm skills, the other Shipped skills, the installed Delegate skills and the labels' skills |

Commit it with the links in `.agents/skills/` and `.claude/skills/`. Every checkout then runs the same text, and a new version of any skill reaches the repo only as a change someone reviews. A Ticket runs the skills of its base branch.

## `.orqadence-local/` (ignored)

Made by the Setup wizard with a `.gitignore` of `*` inside. What depends on the machine, the person or the run:

| Path | Holds |
|---|---|
| `orchestrator.log` | One line per event, the same words as RECENT |
| `state.json` | The live run, so it can be saved and resumed |
| `saved/` | The **Saved runs**, one per run stopped before it ended, until each ends |
| `lock` | One run per Target repo |
| `runs/<ticket>/` | The Ticket's **Run directory**: each Stage's result files (`implement.md`, `review-<round>.md`, `verdict-<round>.md`, `fix-<round>.md`), the approved `plan.md`, the diffs and the Debate transcripts, all flat text, and `manual-work/<n>/` for each Manual work item. It doubles as the Review's sandbox, so build scratch lands there too, pruned when the PR opens |
| `manual-work/<id>/` | Open **Manual work** of a concluded Ticket, Waypoint or Setup wizard (`setup`), one `<n>/` folder per item, moved from its Run directory; Mark done deletes it |
| `worktrees/<ticket>/` | One git worktree per Ticket, removed when its PR merges; the branch is kept. A Brainstorm's worktree is `worktrees/<idea>/` |
| `brainstorms/<idea>/` | A Brainstorm's own state (`state.json`) and its research (`research.json`), never in the run's `state.json` |
| `cache/<label>/` | What a label's Extra review `fetch.sh` cached, such as infra's providers and modules |
| `typesafe-key` | The TypeSafe key, readable only by you |
| `config.json` | Yours alone: your Personal overrides (`overrides`), On call (`on_call`), your personal skills switch (`personal_skills`) and the Brainstorm's Remote Control (`brainstorm_remote_control`) |
| `prices.json` | Model list prices from LiteLLM's catalog, for the Epic summary's cost |
| `graphify-docs-pass` | The last `X.Y` version the Docs pass handled |
| `settings-pr.json` | The Settings pull request the Setup wizard's Apply opened, watched by each Shell until it merges or closes |
| `history` | The Shell's command history, which ↑ recalls |
| `setup.json` | The Setup wizard's progress, so a wizard you quit resumes at its step |

`orqa` opens the Shell only once `.orqadence-local/` exists.

## Resuming

`/stop-work`, `/exit`, a closed terminal, a crash or a long usage limit stop a run before it ends. Such a run is kept as a **Saved run**, an Epic run or a Ticket run, each Ticket at its Stage; agent panes keep running in herdr. A Target repo keeps every Saved run until it ends, or until bd shows it over: an Epic run's Epic closed, or every Ticket of a Ticket run closed with no Release left unfinished. Starting another run never discards one.

- `/continue-epic [@<epic>]` resumes a Saved Epic run whole, bare the one stopped last. `/start-epic` on an Epic with a Saved run does the same.
- `/continue-ticket @a @b` resumes Tickets of Saved runs, each where it stopped, into one new Ticket run, or into the live Ticket run. A Saved Ticket run's own row in the `@` list resumes that run whole.
- A Ticket belongs to one run at a time: whichever run takes it up takes it out of the Saved run that held it, at its Stage. So Tickets from several Saved runs can go on together in one run. Only one run is live at a time, so a Saved run resumes whole only while none is.

With herdr's integration installed, each Stage's session is picked up by its id; otherwise the Stage starts fresh. Questions are never saved: on resume each is derived again from the live session or the Stage's result file. A Parked Ticket comes back still Parked; naming it in `/continue-ticket` unparks it.

## Cleaning up by hand

Everything under `.orqadence-local/` can be deleted when no run is live; the Saved runs go with it. Worktrees are git worktrees: remove them with `git worktree remove`, or `git worktree prune` after deleting the folder, so git forgets them.
