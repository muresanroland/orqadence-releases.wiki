# The Shell

`orqa` alone opens the Shell: a full-terminal screen that owns the Orchestrator in its own process. It must run from a pane inside herdr. In a folder not set up yet, `orqa` opens the Setup wizard instead (see [[Setting Up a Target Repo]]).

## Layout

From top to bottom:

- **Header and status row**: the repo and the run's state. During a run, RUNNING (or STOPPING) with a count of the Tickets in each Phase: working, needs you, waiting on a merge, to merge, parked (shown only when there are any) and merged. With no run, IDLE with the open Epics and Tickets, and the Saved runs with the command that resumes them (`/continue-epic`, `/continue-ticket`). Then AWAY while you are Away, ON CALL while On call is on, and the count of hidden Questions.
- **Overall**: the run's progress in one line.
- **TICKETS**: a tree of every open Epic and its Tickets, then the open Tickets with no Epic. Each row shows a word for the Ticket's Phase and its stage text:

  | Word | Meaning |
  |---|---|
  | WORKING | A Stage is running in its pane |
  | IN PROGRESS | The same Ticket with no run live: its run is saved |
  | NEEDS YOU | A Question about it waits |
  | WAITING | Waits for another Ticket's PR to merge |
  | TO MERGE | Its PR is open |
  | MERGED | Its PR merged during this run and the Ticket is closed |
  | CLOSED | Closed, with no run live |
  | PARKED | Taken out to wait for you; see [[Questions]] |

  A queued Ticket, waiting for a slot (`max_tickets`), shows no word. The stage text says where the Ticket is: its Stage and Round (`review 2`), `fetching` while an Extra review's fetch runs, `rebase` or `comments 2/3` (its Address PR comments run of the cap) while a PR Stage runs, `waits on #<pr>`, its PR, or `limited until <time>` while a usage limit holds its Stage.
- **BRAINSTORM**: a box with a yellow border, right of TICKETS from 120 columns wide. It groups the live Map's open Waypoints by what they are doing: with you, researching, held, next and last. A charting Idea and every saved or done Brainstorm is one line with its state (CHARTING, SAVED, NOT STARTED, DONE). While a run is live it shows only the live Brainstorm. See [[Brainstorm]].
- **RECENT**: one line per event, newest at the bottom, the same words as the log. The last 1000 stay on screen; older ones are in `.orqadence-local/orchestrator.log`. A Waypoint is named `bsg.5 <title>`, its Map's id after the last `-`, so it is never taken for an Epic's Ticket 5.
- **QUESTION**: takes RECENT's place when a Question shows, with its options numbered. A plan, a Wake or a Stage's own question docks a wider modal beside the Shell (from 110 columns) or folds it over the Shell below that.
- **MERGE TO UNBLOCK**: the PRs whose merge would start waiting Tickets, once their Rebase and PR comments are done.
- **LIMITED**: each App whose usage limit still holds and when it resumes. See [[Usage Limits]].
- **The `/` or `@` list**: the picker, up to 8 rows.
- **Notice line and the input line.** A Notice modal (a red App error, a green update notice) draws over everything; Enter or Esc closes it.

## Keys

With the input line empty:

| Key | Does |
|---|---|
| `/` | Opens the command list; keep typing to filter |
| `@` | Opens the Epic, Ticket and Brainstorm list, by id or part of the title |
| ↑ ↓ | Move in an open list. On an empty line ↑ recalls the last command, then ↑ and ↓ walk the history, kept in `.orqadence-local/history` |
| Shift+↑ Shift+↓ | Scroll RECENT |
| Tab | Fill in the row under the cursor; on an empty line, take the suggestion shown as ghost text, such as `/start-epic <first Epic>` once a Brainstorm's docs pull request merges |
| Enter | Fill in the row, or run a command typed whole |
| PageUp PageDown | Scroll TICKETS |
| Esc | Clear the input; on an empty line, show a hidden Question again |
| Mouse wheel | Scrolls the box under the pointer: RECENT, TICKETS, a docked plan or the Epic summary |
| Ctrl-C twice | Exit |

With a Question showing and the input empty, the keys are the Question's: see [[Questions]]. Typing any character starts a line of your own text instead; Enter sends it as your answer or prompt, Esc goes back.

## Modals

Some screens take the whole set of keys while open; Esc closes or cancels each:

- `/config`: see [[Configuration]].
- The Epic summary and the Brainstorm summary.
- The **approval modal** over a PR's comments and failing checks, opened by `/address-pr-comments` or by itself: see [[Rebase and Address PR Comments]].
- `/manual-work`'s list of the open Manual work: see [[Manual Work]].
- The **Shipped skill update**, offered at open when a release ships newer skills: see [[Setting Up a Target Repo]].
- `/brainstorm`'s idea modal, the Tickets and start-Map modals at the end of charting, and the proposed-label modal: see [[Brainstorm]].

## Picking an Epic or Ticket

Commands that take an argument use `@`. Type `/start-epic @` and the list shows the open Epics; type part of a title or an id to narrow it. Each command offers only what it takes: `/continue-epic @` the Saved Epic runs, `/unpark-ticket @` the Parked Tickets, `/continue-brainstorm @` the Ideas, Maps and Waypoints. `/start-ticket @a @b @c` takes several. A Ticket is shown by its id and title, and by its Epic's color on the tree.

## The demo

```
/demo
```

Plays a made-up run so you can see the Shell at work: Tickets moving through their Stages, RECENT filling, each kind of Question waiting for an answer, a Ticket waiting on a merge, a usage limit, and the Epic summary at the end. Nothing starts and nothing is written. `/stop-demo` (or `/stop-work`) ends it and the Shell is back as it was. It runs only while no run is live.

## The Epic summary

Opens by itself when every Ticket of the run has its PR merged or settled, or is Parked. For a run carrying `orqa:release` it waits until the [[Release]] ends, and then names the new version on a Version line. `/summary` opens it again (`/summary @<epic>` for a given Epic; alone, the live, saved or last run's). It takes the whole terminal: each Ticket's PR, Rounds and Findings fixed, skipped and left on the PR, the Parked Tickets with their reasons, the Manual work not yet done, and each Ticket's tokens, API-equivalent cost and time, with the run's totals. The cost uses the list prices in `.orqadence-local/prices.json`, refreshed from LiteLLM's catalog with each update check. Esc closes it.
