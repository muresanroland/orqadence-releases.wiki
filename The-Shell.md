# The Shell

`orqa` alone opens the Shell: a full-terminal screen that owns the Orchestrator in its own process. It must run from a pane inside herdr.

## Layout

From top to bottom:

- **Header and status row**: the repo, the live run, AWAY while you are Away, ON CALL while On call is on, and the update or Judgment state.
- **Overall**: the run's progress in one line.
- **TICKETS**: a tree of every open Epic and its Tickets, then the open Tickets with no Epic. Each row shows the Ticket's state:

  | State | Meaning |
  |---|---|
  | working | A Stage is running in its pane |
  | needs you | A Question about it waits |
  | waiting | Waits for another Ticket's PR to merge, or for a usage limit to reset |
  | to merge | Its PR is open |
  | merged | Its PR merged and the Ticket is closed |
  | parked | Taken out of the Pipeline; see [[Questions]] |
  | queued | Waiting for a slot (`max_tickets`) |

- **RECENT**: one line per event, newest at the bottom, the same words as the log. The last 1000 stay on screen; older ones are in `.orqadence-local/orchestrator.log`.
- **QUESTION**: takes RECENT's place when a Question shows, with its options numbered. A plan, a Wake or a Stage's own question docks a wider modal beside the Shell (from 110 columns) or folds it over the Shell below that.
- **MERGE TO UNBLOCK**: the PRs whose merge would start waiting Tickets.
- **LIMITED**: each App whose usage limit still holds and when it resumes. See [[Usage Limits]].
- **The `/` or `@` list**: the picker, up to 8 rows.
- **Notice line and the input line.** A Notice modal (a red App error, a green update notice) draws over everything; Enter or Esc closes it.

## Keys

With the input line empty:

| Key | Does |
|---|---|
| `/` | Opens the command list; keep typing to filter |
| `@` | Opens the Epic and Ticket list, by id or part of the title |
| ↑ ↓ | Move in an open list; otherwise scroll RECENT |
| Tab | Fill in the row under the cursor |
| Enter | Fill in the row, or run a command typed whole |
| PageUp PageDown | Scroll TICKETS |
| Esc | Clear the input; show a hidden Question again |
| Mouse wheel | Scrolls the box under the pointer: RECENT, TICKETS, a docked plan or the Epic summary |
| Ctrl-C twice | Exit |

With a Question showing and the input empty, the keys are the Question's: see [[Questions]]. Typing any character starts a line of your own text instead; Enter sends it as your answer or prompt, Esc goes back.

`/config` and the Epic summary take the whole set of keys while open; Esc closes them.

## Picking an Epic or Ticket

Commands that take an argument use `@`. Type `/start-epic @` and the list shows the open Epics; type part of a title or an id to narrow it. `/start-ticket @a @b @c` takes several. A Ticket is shown by its id and title, and by its Epic's color on the tree.

## The demo

```
/demo
```

Plays a made-up run so you can see the Shell at work: Tickets moving through their Stages, RECENT filling, each kind of Question waiting for an answer, a Ticket waiting on a merge, a usage limit, and the Epic summary at the end. Nothing starts and nothing is written. `/stop-demo` (or `/stop-work`) ends it and the Shell is back as it was. It runs only while no run is live.

## The Epic summary

Opens by itself when every Ticket of the run has its PR or is Parked, and again on `/summary` (`/summary @<epic>` for a given Epic; alone, the live, saved or last run's). It takes the whole terminal: each Ticket's PR, Rounds and Findings fixed, skipped and left on the PR, the Parked Tickets with their reasons, and each Ticket's tokens, API-equivalent cost and time, with the run's totals. The cost uses the list prices in `.orqadence-local/prices.json`, refreshed from LiteLLM's catalog with each update check. Esc closes it.
