# Troubleshooting

## Preflight messages

The Setup wizard's Apply ends with a preflight, and its verdict stays on screen until you press Enter; `orqa` runs the preflight again before opening the Shell. Each `missing:` line names what is missing and the fix:

| Message | Fix |
|---|---|
| `no bd workspace here: run 'bd init'` | Run `bd init` in the repo; the Setup wizard's Apply runs it when there is none |
| `gh is not authenticated: run 'gh auth login'` | `gh auth login` |
| `no git remote: add one with 'git remote add origin <url>'` | The repo needs a GitHub remote for PRs; the Setup wizard's GitHub step adds one |
| `no orqa-create-pr skill: take it in the Shell's Shipped skill update, or run orqa init --force` | Check it in the Shell's Shipped skill update, or `orqa init --force` |
| `the <job> skill <pick> is missing: ...` | The job's Delegate skill is not installed. The line says the fix: the Shell's Shipped skill update offers a shipped one, the Setup wizard installs a default, or `/config` installs it or picks another |
| `orqa:<label>'s Extra review needs <tool>, which is not on PATH` | Install it: see [[Requirements and Dependencies]] |
| `orqa:<label>'s Extra review needs terraform 1.7 or newer (for mock_provider)` | Upgrade terraform |
| `orqa:<label>'s skill <skill> is missing: orqa init installs a shipped label's` | Run `orqa init` to install the label's skills, or pick installed ones on `/config`'s Labels page |
| `<row> runs on <app>, which is not on PATH` | Install that App (see [[Requirements and Dependencies]]) or move the row to another App in `/config` |
| `HERDR_ENV is not 1: run Orqadence from a pane inside herdr` | Start `herdr`, open a pane, run `orqa` there |

Warnings come before them and block nothing:

| Warning | Fix |
|---|---|
| `TypeSafe is off: every Wake will be a Question` | Turn TypeSafe on on `/config`'s TypeSafe page, or leave it off and answer the Questions |
| `no TypeSafe key: every Wake will be a Question; type it on /config's TypeSafe page` | Type the key there, or export `TYPESAFE_API_KEY` |
| `the installed <skill> lacks {{<job>}}: the <job> skill you pick never runs there; ...` | An edited Stage skill lost a job's placeholder line; put it back, or take the skill's update in the Shell's Shipped skill update |
| `the superpowers Claude Code plugin is enabled: its SessionStart hook can stall Stages` | Disable the plugin in `claude` while running Orqadence |
| `orqa:frontend is configured, and gh <version> cannot attach screenshots to the pull request: ...` | Upgrade `gh` to 2.99 or newer |
| `graphify is on but graphify is not on PATH: ...` | The Shell's graphify pass installs it, or `uv tool install graphifyy` |

`ready: run orqa to open the Shell` means nothing is missing.

`orqa init` also refuses with `a Shell is running in this checkout; close it, then run orqa init again` while the Shell is open in that checkout.

## A Question about a personal skill at a Ticket's start

One of your personal skills shadows a committed one of the same name on Claude, or a Delegate skill picked in `/config` is not yet merged on the Ticket's base. It is a Question before the Ticket's first Stage, not a preflight line. Answer it, or rename or remove the skill in `~/.claude/skills`, or merge the pick. See [[Questions]].

## A resumed run starts Stages fresh

herdr's integration for that App is missing or outdated, so herdr does not know the session's id. Open the Shell inside herdr: it installs the integration as it opens.

## A Stage sits idle

The Orchestrator wakes after a while and either nudges the session or asks you (see [[Questions]]). To look yourself, pick **open the pane** on the Question, or switch to the Ticket's herdr tab. `/retry @<ticket>` runs the Stage again in a fresh session.

## A Ticket is Parked and I do not know why

`bd show <ticket>` lists the comment Orqadence left when it parked it. `/unpark-ticket @<ticket>` puts its Question to you while its run is live. Once the run is stopped, `/continue-ticket @<ticket>` resumes it unparked.

## The PR merged but the Ticket is still open

Orqadence polls PRs every 30 seconds while a run is live. If the Shell was closed, open it and resume the Saved run with `/continue-epic` or `/continue-ticket`: the poll runs again and closes the Ticket.

## A red Notice from `/config`

An App refused a model or a check failed. The Notice quotes the App's own error; Enter or Esc closes it and nothing became pending.

## The update did not install

A release build swaps the binary only when no run is live in that repo, retrying every minute. Leave the run to finish, or `/stop-work`. A `-dev` build from source never updates itself.

## Reading the evidence

- `.orqadence-local/orchestrator.log`: every event, timestamped.
- `.orqadence-local/runs/<ticket>/`: each Stage's result file, the plan, the diffs, the Debate transcripts and any Manual work.
- `bd show <ticket>`: the comments Orqadence left.
