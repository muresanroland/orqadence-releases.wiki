# Manual Work

**Manual work** is something a code-editing Stage or a Brainstorm session needs done that it cannot do itself, above all anything that needs a credential: a repo secret or variable, a workflow run, a third-party dashboard, a cloud account, terraform against real state. Unlike a Question, it asks for an action, not an answer.

## What a session files

A session loads the shipped `orqa-manual-work` skill (adapted from mattpocock's wizard skill) and files an item in its Run directory, `manual-work/<n>/`:

- `manual-work.md`, always: a first line naming the Ticket (or Waypoint), the Stage and whether it blocks, then **What**, **Why**, **How** and **Report back** (the facts the session needs from you, never a secret's value);
- `wizard.sh` when the task suits a guided script you run: dashboards, secrets and logins;
- `prompt.md` when it suits a separate agent session outside Orqadence that has your CLI logins.

The session writes every file and never does the work itself. Claude sessions are denied `gh secret`, `gh variable`, `gh workflow run` and `gh api` writes to repo settings, so a denied attempt always becomes Manual work. The Setup wizard's Tools step and Apply file their own items the same way, in `.orqadence-local/runs/setup/`.

## Blocking and non-blocking

- **Blocking**: the session cannot go on without it. It writes `STATUS: manual` and the item's folder, and waits in its pane. Its Ticket waits on a **MANUAL WORK** Question showing What, Why, How and the folder. The options are **done**, **done, with facts of your own** (a line you type) and **park**. Your facts go into the session's pane as `Manual work <n> done: <facts>`, it carries on, and the item is marked done. Under Away the Ticket parks instead, as for a Stage's question.
- **Non-blocking**: the work goes on. The pull request lists the item under open Manual work, and it stays open until you mark it done, even after the PR merges.

## Where it lives

An item is filed in its Run directory, `.orqadence-local/runs/<id>/manual-work/<n>/`. Once its work is concluded it moves, folder and all, to `.orqadence-local/manual-work/<id>/<n>/`, so the open items of finished work sit in one place you can browse. It moves when all of these hold:

- its Ticket or Waypoint is closed in bd (a Ticket closes when its PR merges); for the Setup wizard's items, under `setup`, the wizard has finished;
- no open bd issue is blocked by that Ticket.

Orqadence checks when it closes a merged Ticket and each time the Shell opens; an item held back moves at a later check. An item that would take a number already used there gets the next free one.

## `/manual-work`

```
/manual-work
```

Opens a modal over every open item, in a Run directory or moved: one row per item with its Ticket or Waypoint, What and folder, then **[ Mark done ]** and **[ Close ]**. Space checks a row; Enter adds a bd comment with each checked item's What and deletes its folder; Esc changes nothing. A blocking item shows but cannot be checked: its Question marks it done. It works with or without a live run.

## Where it shows

- The Fix, Rebase and Address PR comments Stages get the open items as an Input, so they never file one twice and the PR body stays current.
- The Epic summary and the Brainstorm summary list the Manual work not yet done.
- On call pushes a blocking item, since it is a Question. See [[On Call]].
- A Brainstorm's Waypoint and research sessions file items in the Waypoint's Run directory, `.orqadence-local/runs/<waypoint>/`. See [[Brainstorm]].
