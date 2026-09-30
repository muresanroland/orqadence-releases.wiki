# Brainstorm (coming)

> Planned: Epic `harness-1n3`, 19 Tickets. It builds on [[Ticket Labels and Extra Review]], [[Manual Work]], [[Graphify]], [[On Call]] and [[Release]]. See the [[Roadmap]].

A **Brainstorm** is planning work with you before anything is built. One session turns your idea into Tickets, or, when the work is big, into a **Map**: a beads epic holding where the work is headed, the decisions so far, and the open questions as **Waypoints**. Each Waypoint then gets a session of its own, the ones that need you one after another, the research ones alongside, until the last Waypoint writes the Epic (or Epics) that build what was decided.

It is Orqadence's own take on mattpocock's wayfinder, run from the Shell, beside any Epic or Ticket run.

## Starting

```
/brainstorm
```

Opens the **idea modal**, docked like a plan: "What is the idea? Paste or write it here", a multi-line input (Ctrl+J for a new line, pastes keep their newlines), and Ctrl+G to write it in your editor instead (`$VISUAL`, then `$EDITOR`, then `code -w`, `vi` or `nano`). **Start** creates an **Idea** in beads (labelled `brainstorm:idea`, in progress while charted) and a worktree on branch `brainstorm/<idea>`, then runs the **charting session** in a pane beside the Shell.

## Charting

The `brainstorm-chart` session names the Destination with you first, then goes breadth-first, asking one question at a time through the App's own question tool. Two outcomes:

- **Tickets**: the idea came out small. The session creates the Tickets in bd, with acceptance criteria and at most one Area label each, commits its doc changes and opens one docs PR when there are changes. The Shell opens a **Tickets modal**: a checkbox row per Ticket; **Start tickets** runs `/start-ticket` on the checked ones.
- **A Map**: an epic labelled `brainstorm:map` with Destination, Notes, Decisions so far, Not yet specified and Out of scope, its Waypoints as children labelled `brainstorm:grilling`, `brainstorm:prototype`, `brainstorm:task` or `brainstorm:research`, and exactly one `brainstorm:epic` Waypoint blocked by every other. The Shell opens the **start-Map modal**: the Destination, the counts ("N Waypoints: a with you, b research, 1 writes the Epic"), a checkbox "start the research in the background", buttons **Start Map** and **Cancel**. Cancel keeps the Map; `/continue @<map>` starts it later.

The Idea closes naming what came out. Charting never fires research.

## The Waypoint loop

While a Map is live and no session with you runs, Orqadence looks at the Map's frontier (`bd ready --parent <map>`) in map order and starts `brainstorm-waypoint` on the first Waypoint for you, in the Shell's own tab. The session claims the Waypoint, adds every closed Waypoint's decision to the Map, and works it:

- **grilling**: asks you one question at a time, recommending an answer each time, until a decision is recorded;
- **prototype**: builds a throwaway prototype in its own worktree on `prototype/<name>`, linked from the Waypoint;
- **task**: a checklist you must do is filed as [[Manual Work]];
- **research** (only when background research is off): loads `brainstorm-research` in the same session.

When the Waypoint closes, the Question **"<waypoint> closed. Next Waypoint?"** comes: **yes** (the next one, named), **no** (the Brainstorm stops, saved; `/continue @<map>` picks it up), or **yes with a prompt of your own**. `/continue @<waypoint>` starts a given Waypoint, refused when it is closed, blocked, the Epic-writing one, or research a background session is running.

Only one Brainstorm is live at a time. A session with you never Wakes: idle means it waits on you.

## Research in the background

With the checkbox on, every `brainstorm:research` Waypoint that reaches the frontier starts in its own pane in the tab `research-<map>`, up to `max_research` at once (default 2, set on the Brainstorm page of `/config`). It runs `brainstorm-research`, records what it found on the Waypoint and closes it; the next session with you reads it. Only research runs without you: anything needing a credential or a human action is Manual work.

A research session that goes idle gets the ordinary Wake. Under Away, its Question parks it and frees the slot; `/continue @<waypoint>` resumes it.

## The end

Once every other Waypoint is closed, `brainstorm-epic` runs: it writes the build Epics and their Tickets (asking which carry `orqa:release` when releases are on), commits the docs, opens the docs PR, and closes the Map naming the Epics. The Shell polls that PR; on its merge the input line suggests `/start-epic <first Epic>` as ghost text, which Tab fills in.

The **Brainstorm summary** opens: each Epic in build order with its Tickets and labels, then the Manual work not yet done, and **[Start Epic]**, disabled while another run is live or the docs PR is not merged. `/summary @<map>` opens it again.

## On the Shell

- A **BRAINSTORM** box with a yellow border, right of TICKETS from 120 columns, groups the live Map's Waypoints: with you, researching, held, next, last. A charting Idea and every saved or done Brainstorm is one line with its state.
- RECENT names a Waypoint `bsg.5 <title>`, so it is never taken for the Epic's Ticket 5. Everything the Brainstorm's is yellow.
- `/continue @` lists Ideas and Maps; `@` offers them.
- The `/config` **Brainstorm page** holds four rows with App, model and effort (`brainstorm_chart`, `brainstorm_waypoint`, `brainstorm_research`, `brainstorm_epic`) and `max_research`.
- Usage limits: a limit on the session with you asks whether to pause or stop; research is Limited like a Stage.
- The Brainstorm branch is rebased on `/continue`, with a Question when a conflict cannot keep both sides.

## Skills

Six Shipped skills, installed by `orqa init` and editable in the repo: `brainstorm-chart`, `brainstorm-waypoint` (with `LOGIC.md` and `UI.md` for prototypes), `brainstorm-research`, `brainstorm-epic`, and the two every session loads, `brainstorm-grilling` and `brainstorm-domain-modeling` (which writes `CONTEXT.md` and ADRs in the worktree). Ported from mattpocock's skills with attribution. None takes a Delegate skill.

## Files

- Brainstorm state: its own file in `.orqadence-local/brainstorms/<idea>/`, never in `state.json`.
- Result files: `chart.md`, `waypoint-<n>.md`.
- `brainstorm:*` issues never appear in TICKETS and never enter the Pipeline.
