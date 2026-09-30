# Manual Work (coming)

> Planned: Epic `harness-a19`, 6 Tickets. See the [[Roadmap]].

**Manual work** is something a code-editing Stage or a Brainstorm session needs done that it cannot do itself, above all anything that needs a credential: a CI secret, a third-party dashboard, a DNS record, a migration run against production. Unlike a Question, it asks for an action, not an answer.

## What a session files

A session loads the shipped `manual-work` skill (from mattpocock's wizard) and files an item under its run directory, `manual-work/<n>/`:

- `manual-work.md`: Ticket, Stage, whether it blocks; then **What**, **Why**, **How** and **Report back** (the facts the session needs from you);
- `wizard.sh` when the task suits a guided script you run;
- `prompt.md` when it suits a separate agent session outside Orqadence.

Claude sessions are denied `gh secret`, `gh variable` and `gh workflow run`, so those always become Manual work.

## Blocking and non-blocking

- **Blocking**: the session cannot go on without it. It ends with `STATUS: manual` and its Ticket waits on a Question titled `MANUAL WORK · <ticket> <Stage> · blocks`, showing What, Why, How and the folder. Options: **Done**, **Park**, or a line of your text with the facts, which counts as done. The facts go into the session's pane and it carries on. Under Away the Ticket parks, as a Stage's question does.
- **Non-blocking**: the work goes on. A notice says an item was filed, the PR lists it under open Manual work, and it stays open until you mark it done, even after the PR merges.

## `/manual-work`

Opens a modal over every open item of every run directory: one row per item with its Ticket or Waypoint, What and folder, a checkbox, and **[Mark done]** and **[Close]**. A blocking item is shown but cannot be checked: only its Question marks it done. Mark done leaves a bd comment with the What on the Ticket and deletes the item's folder. It works with or without a live run.

## Where it shows

- The Epic summary lists the Manual work not yet done.
- The Fix and Address Stages get the open items as an input, so the PR body stays current.
- On call rings for a blocking item, since it is a Question.
- The Brainstorm's Waypoint and research sessions file items the same way, under the Waypoint's run directory.
