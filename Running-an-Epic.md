# Running an Epic

## 1. Write the Epic and its Tickets in beads

Each Ticket should say what to build and how to check it: the description and acceptance criteria are the Implement session's whole scope. Blockers work as usual: a Ticket that depends on another waits until that Ticket's PR is merged.

```bash
epic=$(bd create --silent --type=epic --title="Search: index, query API, results page")
bd create --parent "$epic" --type=task --title="Index documents on save" \
  --description="..." --acceptance="..."
bd create --parent "$epic" --type=task --title="Query API" \
  --description="..." --acceptance="..." --labels orqa:backend
bd dep add <query-ticket> <index-ticket>     # Query API waits for the index PR to merge
```

Tips for Tickets that run well unattended:

- One PR's worth of work each. A Ticket ends as exactly one pull request.
- Name the seams: the files, the public interface, the tests the acceptance criteria expect. The session cannot ask a colleague.
- Put decisions in the Ticket. A session records what it decided under "Decisions I made" in its plan; anything it cannot settle becomes an "Open question" that comes to you.
- Give a Ticket at most one Area label, such as `orqa:frontend` or `orqa:database`, for the skills, guidance and Extra review of its kind of work. See [[Ticket Labels and Extra Review]].
- `orqa:no-review` on a Ticket skips its Review, Extra review and Debate: Implement, then a Fix that opens the PR.

[[Brainstorm]] can write the Epic and its Tickets with you.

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

This is a **Ticket run**: a queue you add to with more `/start-ticket` and take from with `/remove-ticket` while it runs. It ends once every Ticket in it is merged. Only one run of either kind is live in a Target repo at a time.

## 4. Watch, and answer Questions

Each Ticket gets a herdr tab with one pane per Stage. In the Shell, TICKETS shows where each Ticket is and RECENT shows one line per event. When the Orchestrator cannot act alone it puts a **Question** to you above the input line: a plan to approve, a session waiting at a prompt, a Stage's own question, a stuck session the Judgment was unsure about. See [[Questions]].

With a TypeSafe key most of this is decided for you: plans that cover the Ticket are approved, stuck sessions are nudged, and disputed Findings are scored. Without one, every plan and every stuck session is a Question.

A session that needs something it cannot do itself, such as a secret set in CI, files it as [[Manual Work]].

## 5. The pull requests

When a Ticket's Rounds end, a pull request opens and the Ticket shows as **TO MERGE**. Orqadence polls every open PR every 30 seconds, one GraphQL query each, which tells whether it conflicts with main, whether its head is quiet (unchanged for a minute, with no check or review bot still at work on it), and which PR comments and failing checks are open.

- **Rebase**: a PR that conflicts with main is rebased onto it, keeping both sides' intent or asking you. It starts by itself with `rebase_auto` on; otherwise RECENT says so and `/rebase @<ticket>` starts it.
- **Address PR comments**: on a quiet head with PR comments or failing checks open, an approval modal lists them. Enter starts the Stage, which fixes the checked ones, answers the rest as won't fix and pushes to the same PR. With `address_pr_comments_auto` on the modal opens by itself, with a countdown; otherwise `/address-pr-comments @<ticket>` opens it.

See [[Rebase and Address PR Comments]].

Then the PR is merged. You merge it on GitHub, or, with [[Agent Merge]] on, Orqadence merges it once its checks are green, the review bots have reviewed it and every PR comment is fixed or answered. Anything still open is a Question: merge or park. A Ticket carrying a Human-merge label, as `orqa:security`, `orqa:database` and `orqa:infra` do, always waits for you.

On the merge Orqadence closes the Ticket, removes its worktree and starts the Tickets that were waiting on it. MERGE TO UNBLOCK lists the PRs whose merge would start a waiting Ticket.

## 6. The end

When every Ticket's PR is merged or settled, or the Ticket is Parked, the **Epic summary** opens by itself: each Ticket's PR, Rounds, Findings fixed, skipped and left on the PR, the Parked Tickets with their reasons, the Manual work not yet done, and the run's cost and time. `/summary` opens it again later. When every Ticket is closed, the Epic is done.

A run whose Epic, or any Ticket of a Ticket run, carries `orqa:release` ends in a **Release** once every Ticket is merged, when the repo has releases on: Orqadence raises the version, adds a changelog entry and opens the version PR, then asks whether to tag the new version once it is merged. The Epic summary then waits for the Release and names the new version. See [[Release]].

## Stopping and resuming

- `/stop-work` stops scheduling. Agent panes keep running and the run is kept as a **Saved run**.
- `/exit` or Ctrl-C twice leaves the Shell; during a run it asks first. Leaving never kills agent panes, and the run is saved.
- `/continue-epic [@<epic>]` resumes a Saved Epic run, bare the one stopped last: each Ticket at its saved Stage, Parked ones still Parked.
- `/continue-ticket @a @b` resumes Tickets of Saved runs, each where it stopped, into one new Ticket run or into the live Ticket run. A Parked one you name arrives unparked, its Question first.
- `/unpark-ticket @a @b` unparks Parked Tickets of the live run, each at its Stage, their Questions first.

With herdr's integration installed, a Stage's session is resumed by its id; without it the Stage starts fresh. See [[Files and State]].

## What happens inside a Ticket

| Stage | Runs on (default) | What it does |
|---|---|---|
| Implement | claude | In the Ticket's worktree: writes a plan in plan mode, waits for approval, implements test-first, reviews itself against the Ticket, commits |
| Review | codex | Read-only, from the Ticket's Run directory: reviews the diff against the base into Findings with a severity (high, medium, low) |
| Extra review | the Review's row, unless the label sets its own | Only for a Ticket whose Area label carries one: the Review's instructions with the label's own review skill. It runs every Round, the first Round only, or once before the PR, as the label says |
| Debate | claude Moderator, side A claude, side B codex | Numbers the Findings, adds an over-engineering audit, has both sides argue each medium and low Finding, settles disputes with TypeSafe, writes the Verdict. A high Finding is always fix. With no Findings to argue the Debate does not run, and an empty Verdict stands in its place |
| Fix | claude | Applies the fix items, commits, and on the last Round runs `orqa-create-pr` to push and open the PR |
| Quality | claude | Off unless `/config` turns it on. Once, after the last Round and before the PR, in the Ticket's worktree: judges the Ticket's diff for simplicity by its quality job's Delegate skill (`orqa-quality-review` by default: a branch or layer that could go, a file pushed past 1000 lines, logic in the wrong layer), fixes and commits what it rates a presumptive blocker, and leaves the rest, with why, in its result file. Never opens the PR. Skipped under `orqa:no-review` |

Rounds of Review, Debate and Fix repeat until a Verdict has no fix items or 3 Rounds are reached. With the Quality Stage on, the last Round's Fix commits without opening the PR; the Extra review before the PR and its Debate run first when the Ticket's label has one, then the Quality Stage, then a final Fix opens the PR with the Quality Stage's commits on its branch. What the Quality Stage left is not listed on the PR. An Extra review's Findings join the Debate, or, when its label turns the Debate off, go straight to the Fix. Fix items of the last Round that no Review re-checked are listed on the PR as leftovers. The PR body carries the Verdict history: every skipped Finding with its reason.

The Review's session cannot write to the worktree, and the Debate's side commands run headless and read-only; the Orchestrator compares the worktree before and after the Debate and resets any change.
