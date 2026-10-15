# Questions

A **Question** is what the Shell puts to you when the Orchestrator cannot act alone. It shows above the input line, one at a time, oldest first, with a count of the others waiting. A Question holds only its own Ticket; the rest of the run keeps going. Questions are never saved: on resume each is derived again from the live session or the Stage's result file.

## Answering

With a Question showing and the input line empty:

| Key | Does |
|---|---|
| ↑ ↓ or ← → | Move between the options |
| `1`–`9` | Jump to an option |
| Enter | Answer with the option under the cursor |
| `y` / `n` | Answer a yes/no confirmation |
| Esc | Hide a Ticket's Question (`/questions` brings it back); cancel a confirmation |
| Any other character | Start a line of your own text: feedback on a plan, an answer to a Stage's question, the facts for Manual work, or a prompt into a stuck session. Enter sends it, Esc goes back |
| PageUp PageDown, Home, End, Tab | Page and jump through a long plan or Wake tail in the docked modal |

Most Questions offer **open the pane**, which focuses the session's herdr pane so you can read or type there directly.

## The kinds

### Plan to approve

An Implement session writes a plan before it may edit: the changes and tests it intends, the decisions it made, and an open question only when it has one. With TypeSafe on, the plan Judgment approves it when it covers every acceptance criterion, stays in scope and asks nothing. Otherwise it comes to you with the plan in the docked modal.

Options: **approve**, **feedback of your own** (typed; the session revises the plan and presents it again), **resend the feedback** that could not be sent, **park**, **open the pane**. An open question in the plan always comes to you.

A plan that fails (the session edited before approval, or could not write one) is a **plan failure**: open the pane, park, retry, resend the feedback.

### A Stage's own question

A Stage writes `STATUS: question` with its options when the Ticket, the docs and its inputs leave something open: for example a conflict during a Rebase that cannot keep both sides' intent. The options are the Stage's own, plus a line of your text. The answer goes into the session's pane as a prompt and the Stage carries on.

### Manual work

A Stage that filed [[Manual Work]] it cannot go on without writes `STATUS: manual`, and its Ticket waits on a Question showing the item's What, Why, How and folder. Options: **Done**, **Park**, or a line of your text with the facts the session asked for, which counts as done. The answer goes into the session's pane and it carries on.

### A Wake

The Orchestrator wakes when a Stage cannot advance by rule: the session went idle without writing its result file, or stopped to ask and nobody is there. With TypeSafe on, the Wake Judgment scores five actions and acts on the best when its score reaches the floor set in `/config`; otherwise the Wake is a Question showing the pane's tail and the Judgment's pick.

Options: **write the result** (a canned nudge into the session, once), **carry on** (the session decides for itself, once), **retry** (a fresh session for the Stage), **park**, **wait**, **open the pane**, and a prompt of your own.

### A blocked session

The session waits at a prompt only you can answer, such as a permission in the App. Options: **open the pane**, **park**, **I answered it**.

### At a Ticket's start

Before any Stage: a job's Delegate skill picked in `/config` is not yet merged on the Ticket's base, or one of your personal skills shadows a committed one. The options say what to do (run without it, run with the base's, park). The same kind of Question comes when an Extra review skill's `fetch.sh` fails.

### Ticket labels that clash

A Ticket with two Area labels, Modifier labels that clash, or an `orqa:` label the repo has not configured is asked about before it goes on. The options are the label to keep, or the one to remove, each saying the `bd label remove` it runs, then **park**. See [[Ticket Labels and Extra Review]].

### The Review's App at its limit

Asked once for the run when the Review's App hit its usage limit; the answer stands for every Ticket reaching the Review until the reset. See [[Usage Limits]].

### The merge

Under [[Agent Merge]], a PR whose PR comments are still open once Address PR comments is done with it, or whose listed review bot has not reviewed within `bot_wait` minutes, lists what is open. Options: **merge**, **park**, and for a silent bot **keep waiting**. While you are Away, a Judgment answers it in your place.

### The Release

A run carrying `orqa:release` ends in a [[Release]], which can ask:

- **The tag**: once the version PR merges (or at once, in a repo that keeps its version only in tags), "Tag v1.2.0 and push it?" **yes** pushes the tag; **no** shows how to tag it by hand. Either answer ends the run.
- **The version PR closed unmerged**: **run the Release again**, or **end without a Release**.
- **A Release step that failed**, such as its lock command or a change besides its own files: **retry** or **park**.

### Brainstorm

A [[Brainstorm]] asks with no run needed:

- **Next Waypoint?**: when a Waypoint closes, "<waypoint> closed. Next Waypoint?" **yes** starts the next one, named; **no** stops the Brainstorm, saved; or **yes** with a prompt of your own.
- **A usage limit**: the session with you hit its App's limit. **pause** waits for the reset and tells the session to continue then; **stop** saves the Brainstorm for `/continue-brainstorm @<map>`.
- **A rebase conflict**: rebasing the Brainstorm's branch on `/continue-brainstorm` conflicted. Resolve it yourself, with the Brainstorm stopped, or carry on from the old base.

### Confirmations

Yes/no, jumping the queue: leaving during a run, stopping one Brainstorm to continue another, running graphify's Docs pass on a new version tag (see [[Graphify]]). `y` or `n`.

## Parked Tickets

A Ticket is **Parked** when a Wake or you settled on park, or when its Stage asked a question, or waited on Manual work, while you were Away. It leaves the Pipeline and waits; the other Tickets keep going. A bd comment on the Ticket says why.

`/unpark-ticket @<ticket>` unparks it at its Stage and puts its Question to you first. `/retry @<ticket>` runs the Stage again in a fresh session.

A Ticket Parked from Rebase or Address PR comments, or from its merge, keeps its PR, still polled for its merge, and unparking takes it back there, never to the Pipeline. Parked because GitHub refused the merge, unparking tries the merge again. Once its run is stopped, continuing the Saved run takes it back still Parked, and naming it in `/continue-ticket` unparks it.

## Away

```
/away
```

Turn Away on when nobody will answer for a while, such as overnight. A Stage's question, Manual work a Stage waits on, a plan's open question, or one at a Ticket's start then parks its Ticket instead of waiting, with a bd comment, and is put to you when you `/unpark-ticket @<ticket>`. A PR's new comments are approved without the modal, and under Agent merge a Judgment answers the merge Question. The Release's Questions, with no Ticket to park, wait. Nothing else changes: Judgments still answer what they can, and the other Tickets keep running. The status row shows AWAY. `/away` again turns it off.

Away wins over On call: nothing rings while Away is on.

## On call

When a Question has waited five minutes unanswered and you are not Away, the Shell goes On call and rings your phone. See [[On Call]].
