# Questions

A **Question** is what the Shell puts to you when the Orchestrator cannot act alone. It shows above the input line, one at a time, oldest first, with a count of the others waiting. A Question holds only its own Ticket; the rest of the run keeps going.

## Answering

With a Question showing and the input line empty:

| Key | Does |
|---|---|
| ↑ ↓ or ← → | Move between the options |
| `1`–`9` | Jump to an option |
| Enter | Answer with the option under the cursor |
| `y` / `n` | Answer a yes/no confirmation |
| Space | Toggle a row of the `/continue` checklist |
| Esc | Hide a Ticket's Question (`/questions` brings it back); cancel a confirmation or the checklist |
| Any other character | Start a line of your own text: feedback on a plan, an answer to a Stage's question, or a prompt into a stuck session. Enter sends it, Esc goes back |
| PageUp PageDown, Home, End, Tab | Page and jump through a long plan or Wake tail in the docked modal |

Most Questions offer **open the pane**, which focuses the session's herdr pane so you can read or type there directly.

## The kinds

### Plan to approve

An Implement session writes a plan before it may edit: the changes and tests it intends, the decisions it made, and an open question only when it has one. With TypeSafe on, the plan Judgment approves it when it covers every acceptance criterion, stays in scope and asks nothing. Otherwise it comes to you with the plan in the docked modal.

Options: **approve**, **feedback of your own** (typed; the session revises the plan and presents it again), **resend the feedback** that could not be sent, **park**, **open the pane**. An open question in the plan always comes to you.

A plan that fails (the session edited before approval, or could not write one) is a **plan failure**: open the pane, park, retry, resend the feedback.

### A Stage's own question

A Stage writes `STATUS: question` with its options when the Ticket, the docs and its inputs leave something open: for example a conflict during `/address` that cannot keep both sides' intent. The options are the Stage's own, plus a line of your text. The answer goes into the session's pane as a prompt and the Stage carries on.

### A Wake

The Orchestrator wakes when a Stage cannot advance by rule: the session went idle without writing its result file, or stopped to ask and nobody is there. With TypeSafe on, the Wake Judgment scores five actions and acts on the best when its score reaches the floor set in `/config`; otherwise the Wake is a Question showing the pane's tail and the Judgment's pick.

Options: **write the result** (a canned nudge into the session, once), **carry on** (the session decides for itself, once), **retry** (a fresh session for the Stage), **park**, **wait**, **open the pane**, and a prompt of your own.

### A blocked session

The session waits at a prompt only you can answer, such as a permission in the App. Options: **open the pane**, **park**, **I answered it**.

### At a Ticket's start

Before any Stage: a job's Delegate skill picked in `/config` is not yet merged on the Ticket's base, or one of your personal skills shadows a committed one. The options say what to do (run without it, run with the base's, park).

### The Review's App at its limit

Asked once for the run when the Review's App hit its usage limit; the answer stands for every Ticket reaching the Review until the reset. See [[Usage Limits]].

### Confirmations

Yes/no, jumping the queue: leaving during a run, discarding a saved run to start another. `y` or `n`.

### The `/continue` checklist

One row per saved Ticket; Space marks a row to reset to a fresh Stage instead of resuming its session. Enter continues.

## Parked Tickets

A Ticket is **Parked** when a Wake or you settled on park, or when its Stage asked a question while you were Away. It leaves the Pipeline and waits; the other Tickets keep going. A bd comment on the Ticket says why. `/continue @<ticket>` unparks it at its Stage and puts its Question to you first. `/retry @<ticket>` runs the Stage again in a fresh session.

## Away

```
/away
```

Turn Away on when nobody will answer for a while, such as overnight. A Stage's question, or one at a Ticket's start, then parks its Ticket instead of waiting, with a bd comment, and is put to you when you `/continue @<ticket>`. Nothing else changes: Judgments still answer what they can, and the other Tickets keep running. The status row shows AWAY. `/away` again turns it off.

Away wins over On call: nothing rings while Away is on.

## On call

When a Question has waited five minutes unanswered and you are not Away, the Shell goes On call and rings your phone. See [[On Call]].
