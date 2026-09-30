# Shell Commands

Type `/` in the Shell to see this list and filter it. Arguments in `<>` are required and `[]` optional; `@` picks an Epic or Ticket.

| Command | What it does |
|---|---|
| `/start-epic <epic>` | Run every Ticket of an open Epic, at most `max_tickets` at once (3 unless `/config` says otherwise) |
| `/start-ticket <ticket>…` | Start a **Ticket run** over one or more Tickets (`/start-ticket @a @b @c`), with or without an Epic. It stays live until every PR is merged, closing each Ticket as its PR merges. While it runs, `/start-ticket` adds Tickets to it |
| `/remove-ticket <ticket>` | Take a Ticket out of the live Ticket run: a queued or Parked one, or one whose PR is open (the PR stays open). `/start-ticket` adds it back where it left off. A working Ticket is refused (`/park` it first), and so is one another Ticket of the run waits on |
| `/continue [<ticket>]` | Resume the saved run, after `/stop-work` or a restart, through a checklist of its Tickets (Space marks one to reset to a fresh Stage). With a Ticket: unpark that Ticket at its Stage and put its Question to you first |
| `/stop-work` | Stop scheduling. Agent panes keep running and the state is saved |
| `/retry <ticket>` | Rerun the Ticket's failed Stage in a fresh session |
| `/park <ticket>` | Take the Ticket out of the Pipeline; the others keep going |
| `/address <ticket>` | Act on the review comments or merge conflicts on the Ticket's open PR: a fresh session applies the comments, rebases if the PR conflicts with the default branch, and pushes to the same PR |
| `/questions` | Show the Questions you hid with Esc |
| `/config` | Pick the App, model and effort each Stage runs on, and everything else in [[Configuration]] |
| `/away` | Toggle Away: a Stage's question parks its Ticket, with a bd comment, until you `/continue @<ticket>` it. See [[Questions]] |
| `/summary [<epic>]` | Show the run's PRs, Rounds, Findings, cost and time: an Epic's, or alone the live, saved or last run's, Ticket runs too. It also opens by itself once every Ticket has its PR or is Parked |
| `/demo` | Play a made-up run to see the Shell at work. Nothing starts and nothing is written |
| `/stop-demo` | End the demo; the Shell is back as it was. `/stop-work` does the same |
| `/exit` | Leave the Shell; during a run it asks first. Ctrl-C twice does the same. Agent panes keep running |

`/retry`, `/park` and `/address` are refused for a Ticket that has a Question waiting; answer it first.

## Coming

The planned features add commands. See each page for when they land:

| Command | Feature |
|---|---|
| `/brainstorm` | [[Brainstorm]]: chart an idea into Tickets or a Map |
| `/continue @<map>`, `/continue @<waypoint>`, `/summary @<map>` | [[Brainstorm]] |
| `/manual-work` | [[Manual Work]]: the open items, to mark done |
| `/address-pr-comments @<ticket>` | [[Rebase and Address PR Comments]]: opens the approval modal by hand; replaces today's `/address` |
