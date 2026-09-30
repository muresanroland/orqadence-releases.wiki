# Running an Epic

## 1. Write the Epic and its Tickets in beads

Each Ticket should say what to build and how to check it: the description and acceptance criteria are the Implement session's whole scope. Blockers work as usual: a Ticket that depends on another waits until that Ticket's PR is merged.

```bash
epic=$(bd create --silent --type=epic --title="Search: index, query API, results page")
bd create --parent "$epic" --type=task --title="Index documents on save" \
  --description="..." --acceptance="..."
bd create --parent "$epic" --type=task --title="Query API" \
  --description="..." --acceptance="..."
bd dep add <query-ticket> <index-ticket>     # Query API waits for the index PR to merge
```

Tips for Tickets that run well unattended:

- One PR's worth of work each. A Ticket ends as exactly one pull request.
- Name the seams: the files, the public interface, the tests the acceptance criteria expect. The session cannot ask a colleague.
- Put decisions in the Ticket. A session records what it decided under "Decisions I made" in its plan; anything it cannot settle becomes an "Open question" that comes to you.

## 2. Open the Shell

From a herdr pane in the Target repo:

```bash
orqa
```

The Shell lists the open Epics with their Tickets, and the open Tickets with no Epic. Type `/` to pick a command and `@` to pick an Epic or Ticket by its id or part of its title; Tab or Enter fills in the one under the cursor. See [[The Shell]].

## 3. Start the run

```
/start-epic @<epic>
```

Every Ticket of the Epic runs, at most `max_tickets` at once (3 by default, set on the Run page of `/config`). Or run Tickets you name, with or without an Epic:

```
/start-ticket @a @b @c
```

This is a **Ticket run**: a queue you add to with more `/start-ticket` and take from with `/remove-ticket` while it runs. Only one run of either kind is live in a Target repo at a time.

## 4. Watch, and answer Questions

Each Ticket gets a herdr tab with one pane per Stage. In the Shell, TICKETS shows where each Ticket is and RECENT shows one line per event. When the Orchestrator cannot act alone it puts a **Question** to you above the input line: a plan to approve, a session waiting at a prompt, a Stage's own question, a stuck session the Judgment was unsure about. See [[Questions]].

With a TypeSafe key most of this is decided for you: plans that cover the Ticket are approved, stuck sessions are nudged, and disputed Findings are scored. Without one, every plan and every stuck session is a Question.

## 5. Merge the PRs

When a Ticket's Rounds end, a pull request opens and the Ticket shows as **to merge**. Review and merge it on GitHub. Orqadence polls PRs every 30 seconds: on the merge it closes the Ticket, removes its worktree and starts the Tickets that were waiting on it.

A PR that gets review comments or conflicts with the default branch can be sent back with `/address @<ticket>`: a fresh session applies the comments, rebases if needed, and pushes to the same PR.

## 6. The end

When every Ticket has its PR or is Parked, the **Epic summary** opens by itself: each Ticket's PR, Rounds, Findings fixed, skipped and left on the PR, the Parked Tickets with their reasons, and the run's cost and time. `/summary` opens it again later. When every Ticket is closed, the Epic is done.

## Stopping and resuming

- `/stop-work` stops scheduling. Agent panes keep running and the run is saved to `.orqadence-local/state.json`.
- `/exit` or Ctrl-C twice leaves the Shell; during a run it asks first. Leaving never kills agent panes.
- `/continue` resumes the saved run. A checklist lets you pick which Tickets to resume where they were and which to reset to a fresh Stage (Space toggles a row). With herdr's integration installed, a Stage's session is resumed by its id; without it the Stage starts fresh.
- `/continue @<ticket>` unparks one Ticket at its Stage and puts its Question to you first.

## What happens inside a Ticket

| Stage | Runs on (default) | What it does |
|---|---|---|
| Implement | claude | In the Ticket's worktree: writes a plan in plan mode, waits for approval, implements test-first, reviews itself against the Ticket, commits |
| Review | codex | Read-only, from the Ticket's run directory: reviews the diff against the base into Findings with a severity (high, medium, low) |
| Debate | claude Moderator, side A claude, side B codex | Numbers the Findings, adds an over-engineering audit, has both sides argue each medium and low Finding, settles disputes with TypeSafe, writes the Verdict. A high Finding is always fix |
| Fix | claude | Applies the fix items, commits, and on the last Round runs `orqa-create-pr` to push and open the PR |

Rounds of Review, Debate and Fix repeat until a Verdict has no fix items or 3 Rounds are reached. Fix items of the last Round that no Review re-checked are listed on the PR as leftovers. The PR body carries the Verdict history: every skipped Finding with its reason.

The Review's session cannot write to the worktree, and the Debate's side commands run headless and read-only; the Orchestrator compares the worktree before and after the Debate and resets any change.
