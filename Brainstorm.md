# Brainstorm

A **Brainstorm** is planning work with you before anything is built. One session turns your idea into Tickets, or, when the work is big, into a **Map**: a beads epic holding where the work is headed, the decisions so far, and the open questions as **Waypoints**. Each Waypoint then gets a session of its own, the ones that need you one after another, the research ones alongside, until the last Waypoint writes the Epics that build what was decided.

It is Orqadence's own take on mattpocock's wayfinder, run from the Shell beside any Epic or Ticket run. Only one Brainstorm is live at a time.

## Starting

```
/brainstorm
```

Opens the **idea modal**: write or paste the idea (Ctrl+J for a new line, pastes keep their newlines), or press Ctrl+G to write it in your editor instead (`$VISUAL`, then `$EDITOR`, then `code -w`, `vi` or `nano`). **Start** creates the **Idea** in beads (labelled `brainstorm:idea`, in progress, titled by the text's first line), its worktree in `.orqadence-local/worktrees/<idea>` on a new branch `brainstorm/<idea>`, and its state in `.orqadence-local/brainstorms/<idea>/`, then runs the **charting session** in a pane beside the Shell. Esc or Cancel changes nothing. The Shell must run in a herdr pane: the session's pane splits it.

## Charting

The `orqa-brainstorm-chart` session names the Destination with you first, then goes breadth-first, asking one question at a time through the App's own question tool. It writes `chart.md`, its result file, and ends in one of two ways:

- **Tickets**: the idea came out small. The session creates the Tickets in bd, each with acceptance criteria and at most one Area label, or an Epic with a Ticket per area when the work spans areas. With releases on, it asks whether the work ends in a Release, yes by default, and on yes labels every Ticket, and the Epic, `orqa:release`. It commits its doc changes and opens one docs pull request when there are any. The Shell opens the **Tickets modal**: a checkbox row per Ticket, then **Start tickets**, which runs `/start-ticket` on the checked ones, and **Cancel**, which leaves them open in bd. Start tickets is refused while an Epic run is live, and until the docs pull request has merged.
- **A Map**: an epic labelled `brainstorm:map` whose description holds the Destination, Notes, Decisions so far, Not yet specified and Out of scope. Its Waypoints are its children, each carrying one type label: `brainstorm:grilling` (a decision made with you, the default), `brainstorm:prototype` (a rough artifact to react to), `brainstorm:task` (work that must happen before a decision) or `brainstorm:research` (a fact found without you). Exactly one more, labelled `brainstorm:epic`, writes the Epics and is blocked by every other. The Shell opens the **start-Map modal**: the Destination, the Waypoints counted, a checkbox to start the research in the background, then **Start Map** and **Cancel**. Cancel keeps the Map, and `/continue-brainstorm @<map>` starts it later.

The Idea closes naming what came out. Charting never starts research.

### Proposed labels

When no configured Ticket label fits a Ticket's type of work, the charting or Epic-writing session proposes one in a `LABEL:` line of its result and leaves the Ticket without an Area label. The **proposed-label modal** opens with a row per line. On each row you accept the label (written to config.json as an Area label with its guidance and skills, then put on its Tickets), pick a configured label in its place, or pick none. Only **Apply** writes config.json and bd; the session never does. **Cancel** keeps the lines in the Brainstorm's state, and `/continue-brainstorm @<idea>` or `@<map>` opens them again.

## The Waypoint loop

While a Map is live and no session with you runs, Orqadence takes the Map's frontier in Map order and starts `orqa-brainstorm-waypoint` on the first Waypoint for you, in a pane beside the Shell. The session claims the Waypoint, adds every closed Waypoint's decision to the Map, and works it:

- **grilling**: asks you one question at a time, recommending an answer each time, until a decision is recorded;
- **prototype**: loads `orqa-brainstorm-prototype`, which builds a throwaway prototype in a worktree of its own on a `prototype/<idea>-<name>` branch. The branch commits a `run-prototype.sh` that installs what it needs and starts the prototype; the session runs it in the herdr tab `proto-<name>`, so you switch tabs instead of typing. A UI prototype's variants switch with ← and → (Ctrl+N and Ctrl+P where the arrows move a cursor), on the web, desktop, mobile, a TUI or a CLI alike. The Waypoint's comment holds the one-line run, and once it closes, `/prototype @<waypoint>` runs it again in a tab;
- **task**: what you must do is filed as [[Manual Work]];
- **research**, when background research is off: loads `orqa-brainstorm-research` in the same session.

Each session writes `waypoint-<n>.md` as its result file. When the Waypoint closes, its pane closes and the Question **"<waypoint> closed. Next Waypoint?"** comes:

- **yes**: the next one on the Map, named;
- **no**: the Brainstorm stops, saved, and `/continue-brainstorm @<map>` picks it up;
- **yes, with a prompt of your own** in place of the default.

A session with you never Wakes and never times out: idle means it waits on you. It ends once its result checks out in bd, or when its pane or its agent is gone.

## Research in the background

With the checkbox on, every `brainstorm:research` Waypoint that reaches the frontier starts in its own pane in the herdr tab `research-<map>`, up to `max_research` at once (default 2, on the Brainstorm page of `/config`); the others wait in Map order. Each runs `orqa-brainstorm-research`: it writes its findings to `docs/research/<name>.md` on the Brainstorm branch, records the resolution on the Waypoint, closes it, and creates the Waypoints its findings raise. The next session with you reads what it found. Only research runs without you: anything needing a credential or a human action is Manual work.

A research session is a Stage of the Brainstorm's own Orchestrator, so it gets the ordinary Wake. While you are Away its question parks it and frees the slot, and the other research goes on; `/continue-brainstorm @<waypoint>` resumes it, its Question first.

## Continuing

`/continue-brainstorm` takes one Brainstorm issue:

| Form | Does |
|---|---|
| `/continue-brainstorm @<idea>` | Resumes a stopped charting |
| `/continue-brainstorm @<map>` | Resumes research parked at a long usage limit, then opens the Map's Continue form, the start-Map modal with your last answer |
| `/continue-brainstorm @<waypoint>` | Starts or resumes that Waypoint, or a Parked Research Waypoint's session; refused when it is closed, blocked, or the Epic-writing one |
| `/continue-brainstorm @<idea>` or `@<map>` of a done Brainstorm | Opens its proposed labels not yet answered |

Continuing another Brainstorm while one is live asks to stop the live one first. The commands that take Epics or Tickets refuse a Map, Waypoint or Idea and name `/continue-brainstorm`.

Before a session starts, the Brainstorm branch is rebased on the default branch in its worktree, unless a research or Waypoint session of the Map is running. A rebase that conflicts is aborted and becomes a Question: resolve it yourself in the worktree and run the command again, or **carry on from the old base**.

## The end

Once every other Waypoint is closed, `orqa-brainstorm-epic` runs and writes `epic.md`. It writes the build Epics and their Tickets, each Epic blocked in bd on the earlier ones it builds on, so `/start-epic` takes them in order. With releases on, it asks which Epics carry `orqa:release`. It commits the docs, opens the docs pull request, and closes the Map naming the Epics. The Shell polls that PR and, under Agent merge, merges it once it is green and its head has held a minute. Until it merges, `/start-epic` and `/start-ticket` on its work are refused. Once it merges, the input line suggests `/start-epic <first Epic>` as ghost text, which Tab fills in.

The **Brainstorm summary** opens: each Epic in build order with its Tickets and their labels, then the Manual work not yet done, and **[Start Epic]** and **[Close]**. Start Epic is refused while another run is live or the docs pull request is not merged. `/summary @<map>` opens it again, and so does `/summary` alone while there is no run to show.

## Usage limits

A limit on the session with you asks:

- **pause**: the Brainstorm is Limited, and its session is told to continue at the reset;
- **stop**: the Brainstorm ends, saved, and `/continue-brainstorm @<map>` resumes the session.

Research is Limited like a Stage: no new research starts on that App until the reset, and a long limit parks it, saved, for `/continue-brainstorm @<map>`. See [[Usage Limits]].

## On the Shell

- A **BRAINSTORM** box with a yellow border, right of TICKETS from 120 columns, groups the live Map's Waypoints: with you, researching, held, next and last. A charting Idea, and each saved or done Brainstorm, is one line with its state.
- RECENT names a Waypoint by its id suffix and title, so it is never taken for a Ticket. Everything the Brainstorm's is yellow.
- `@` after `/continue-brainstorm` lists the saved Maps and their Waypoints, the charting Ideas, and the done Brainstorms with labels to answer.
- Brainstorm issues never appear in TICKETS and never enter the Pipeline.

## In `/config`

The **Brainstorm** page holds its four rows, `max_research` and Remote Control: see [[Configuration]].

## Skills

Seven Shipped skills, installed by the Setup wizard and editable in the repo: `orqa-brainstorm-chart`, `orqa-brainstorm-waypoint`, `orqa-brainstorm-prototype` (with `LOGIC.md` and `UI.md`), `orqa-brainstorm-research`, `orqa-brainstorm-epic`, and the two every session loads, `orqa-brainstorm-grilling` and `orqa-brainstorm-domain-modeling`, which writes `CONTEXT.md` and ADRs in the worktree. They are adapted from mattpocock's skills, with their licence. The Brainstorm's own jobs never take a Delegate skill; only the prose job, and working-mode for prototypes, use yours. See [[Skills]].

## Files

- The Brainstorm's state and result files (`chart.md`, `waypoint-<n>.md`, `epic.md`): `.orqadence-local/brainstorms/<idea>/`, with `state.json` and the research's `research.json`. Never in the run's `state.json`.
- Manual work a Waypoint files: `.orqadence-local/runs/<waypoint>/manual-work/`.
