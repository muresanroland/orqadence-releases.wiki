# Troubleshooting

## Preflight messages

`orqa init` ends with a preflight, and `orqa` runs it again before opening the Shell. Each line names what is missing and the fix:

| Message | Fix |
|---|---|
| `no bd workspace here: run 'bd init'` | Run `bd init` in the repo, or answer yes when `init` offers it |
| `gh is not authenticated: run 'gh auth login'` | `gh auth login` |
| `no git remote: add one with 'git remote add origin <url>'` | The repo needs a GitHub remote for PRs |
| `no orqa-create-pr skill: run 'orqa init' to install the shipped one` | `orqa init` |
| `the <job> skill <pick> is missing: ...` | The job's Delegate skill is not installed: `orqa init` installs the defaults, or pick another in `/config` |
| `<row> runs on <app>, which is not on PATH` | Install that App (see [[Requirements and Dependencies]]) or move the Stage to another App in `/config` |
| `HERDR_ENV is not 1: run Orqadence from a pane inside herdr` | Start `herdr`, open a pane, run `orqa` there |
| `the installed <skill> lacks {{job}}: the <job> skill you pick never runs there` | An edited Stage skill lost a job's placeholder line; put it back or refresh the skill with `orqa init` |
| `the superpowers Claude Code plugin is enabled: its SessionStart hook can stall Stages` | Disable the plugin in `claude` while running Orqadence |
| A personal skill shadows an installed one on Claude | Rename or remove the one in `~/.claude/skills`, or accept the Question at the Ticket's start |
| `a Shell is running in this checkout; close it, then run orqa init again` | `init` refuses while the Shell is open |

`✓ ready: run orqa to open the Shell` means nothing is missing.

## `/continue` starts Stages fresh instead of resuming

herdr's integration for that App is missing or outdated, so herdr does not know the session's id. Run `orqa init` and answer yes to "Install herdr's integration for these?".

## A Stage sits idle

The Orchestrator wakes after a while and either nudges the session or asks you (see [[Questions]]). To look yourself, pick **open the pane** on the Question, or switch to the Ticket's herdr tab. `/retry @<ticket>` runs the Stage again in a fresh session.

## A Ticket is Parked and I do not know why

`bd show <ticket>` lists the comment Orqadence left when it parked it. `/continue @<ticket>` puts its Question to you.

## The PR merged but the Ticket is still open

Orqadence polls PRs every 30 seconds while the Shell is open. If the Shell was closed, open it and `/continue`: the poll runs again and closes the Ticket.

## A red Notice from `/config`

An App refused a model or a check failed. The Notice quotes the App's own error; Enter or Esc closes it and nothing was saved.

## The update did not install

A release build swaps the binary only when no run is live in that repo, retrying every minute. Leave the run to finish, or `/stop-work`. A `-dev` build from source never updates itself.

## Reading the evidence

- `.orqadence-local/orchestrator.log`: every event, timestamped.
- `.orqadence-local/runs/<ticket>/`: each Stage's result file, the diffs and the Debate transcripts.
- `bd show <ticket>`: the comments Orqadence left.
