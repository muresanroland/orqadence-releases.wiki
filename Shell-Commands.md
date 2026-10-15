# Shell Commands

Type `/` in the Shell to see this list and filter it. Arguments in `<>` are required and `[]` optional; `@` picks an Epic, a Ticket or a Brainstorm.

| Command | What it does |
|---|---|
| `/start-epic <epic>` | Run every Ticket of an open Epic, at most `max_tickets` at once (3 unless `/config` says otherwise). An Epic with a Saved run resumes it, as `/continue-epic` does |
| `/start-ticket <ticket>…` | Start a **Ticket run** over one or more Tickets (`/start-ticket @a @b @c`), with or without an Epic. It stays live until every PR is merged, closing each Ticket as its PR merges. While it runs, `/start-ticket` adds Tickets to it. A Ticket a Saved run holds leaves it and goes on where it stopped |
| `/remove-ticket <ticket>` | Take a Ticket out of the live Ticket run: a queued or Parked one, or one whose PR is open (the PR stays open). `/start-ticket` adds it back where it left off. A working Ticket is refused (`/park` it first), and so is one another Ticket of the run waits on |
| `/continue-epic [<epic>]` | Resume a Saved Epic run, or with no argument the one stopped last: each Ticket at its saved Stage, Parked ones still Parked. Refused while a run is live |
| `/continue-ticket <ticket>…` | Resume Tickets of Saved runs (`/continue-ticket @a @b`), each where it stopped, into one new Ticket run or into the live Ticket run. A Parked one you name arrives unparked, its Question first. A Saved Ticket run's own row in the `@` list (`@tickets-…`) resumes that run whole while no run is live. Refused under a live Epic run |
| `/unpark-ticket <ticket>…` | Unpark Parked Tickets of the live run (`/unpark-ticket @a @b`), each at its Stage. Their next Questions come to you first, in the order named, and Away turns off. Past `max_tickets` the rest wait for a slot |
| `/continue-brainstorm <id>` | Resume a Brainstorm: `@<idea>` its stopped charting, `@<map>` the Map (its parked research, then its Continue form), `@<waypoint>` that Waypoint; a done Brainstorm's `@<idea>` or `@<map>` opens its unanswered proposed labels. See [[Brainstorm]] |
| `/brainstorm` | Open the idea modal to chart an idea into Tickets or a Map, with you. See [[Brainstorm]] |
| `/prototype <waypoint>` | Run a Brainstorm prototype again, after its Waypoint closed: its branch checked out in a worktree and its `run-prototype.sh` run in the herdr tab `proto-<name>`. A worktree it added goes when the tab closes or the Brainstorm is done. See [[Brainstorm]] |
| `/stop-work` | Stop the run. Agent panes keep running and the run is kept as a Saved run |
| `/retry <ticket>` | Rerun the Ticket's Stage in a fresh session |
| `/park <ticket>` | Take the Ticket out to wait for you; the others keep going |
| `/rebase <ticket>` | Rebase the Ticket's open PR onto main, keeping both sides' intent or asking you. Refused unless the last poll saw it conflict with main. See [[Rebase and Address PR Comments]] |
| `/address-pr-comments <ticket>` | Open the approval modal over every PR comment and failing check still open on the Ticket's PR, with no countdown: Space unchecks a row, Enter starts Address PR comments, Esc cancels. See [[Rebase and Address PR Comments]] |
| `/questions` | Show the Questions you hid with Esc |
| `/manual-work` | Open the Manual work still open in every Run directory, to mark done. See [[Manual Work]] |
| `/config` | Pick the App, model and effort each Stage runs on, and everything else in [[Configuration]] |
| `/away` | Toggle Away: a Stage's question parks its Ticket, with a bd comment, until you `/unpark-ticket @<ticket>` it, and a PR's new comments are approved without the modal. See [[Questions]] |
| `/summary [<epic>]` | Show the run's PRs, Rounds, Findings, cost and time: an Epic's, or alone the live, saved or last run's, Ticket runs too. `/summary @<map>` opens a Map's Brainstorm summary. It also opens by itself once every Ticket has its PR or is Parked, or, for a run carrying `orqa:release`, once its Release ends |
| `/demo` | Play a made-up run to see the Shell at work. Nothing starts and nothing is written |
| `/stop-demo` | End the demo; the Shell is back as it was. `/stop-work` does the same |
| `/exit` | Leave the Shell; during a run it asks first. Ctrl-C twice does the same. Agent panes keep running |

`/retry`, `/park`, `/rebase` and `/address-pr-comments` act on a Ticket of the live run. With no run live they are refused, and so is a Ticket that has a Question waiting: answer it first.

An Epic or Ticket is refused by `/continue-brainstorm`, and a Map, Waypoint or Idea is refused by the commands that take Epics or Tickets.
