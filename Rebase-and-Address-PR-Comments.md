# Rebase and Address PR Comments

Once a Ticket's pull request is open, two Stages can work on it, both outside the Pipeline and both in the Ticket's kept worktree: **Rebase**, when the PR conflicts with the default branch, and **Address PR comments**, when reviewers or checks have something to say. Each runs by itself when the Target repo turns it on, and otherwise on your command.

## The PR poll

The Orchestrator polls each open PR with one GraphQL query that tells whether the PR merged, closed or conflicts, whether its head is **quiet** (unchanged for a minute, with no check or review bot still at work on it), and which PR comments and failing checks are still open. The Release's version PR is never offered for approval.

## Rebase

Brings a Ticket's open PR back onto the default branch when it conflicts. The session fetches, rebases keeping both sides' intent with the merge-conflicts Delegate skill (`orqa-resolving-merge-conflicts` by default), runs the repo's tests, pushes with `--force-with-lease`, and checks the PR reads `MERGEABLE`. A conflict that cannot keep both intents is a Question: the hunk, what each side meant, and **ours**, **theirs** or a merge you describe. The answer resumes the rebase.

When the poll first sees a PR conflict, RECENT says so. With "Rebase PRs that conflict with main by themselves" on (`rebase_auto`, off by default) the Rebase starts at once; otherwise:

```
/rebase @<ticket>
```

`/rebase` is refused unless the last poll saw the PR conflict with main.

## Address PR comments

Acts on a Ticket's open PR once its head is quiet. It fixes the PR comments and failing checks you approved, answers the others as won't fix, and pushes to the same PR. A comment asking for the work of another open Ticket of the run or its Epic is answered "Covered by <ticket>" on the PR, not fixed. A failing check is read with `gh run view --log-failed`. The PR comments job's Delegate skill (`orqa-address-pr-comments` by default) does the fixing and answering.

It also keeps the PR body current: for an `orqa:frontend` Ticket it captures the changed screens again, after only (the before images from the last Fix stay), and it rewrites any label section its changes made stale: Contract, Schema, Structure, Threat note or Infra.

## The approval modal

The modal lists one checkbox row per open PR comment or failing check, with its summary and rating, all checked, then **[ Fix comments ]** and **[ Cancel ]**. Space unchecks a row, Enter starts Address PR comments with the checked rows approved and the rest answered as won't fix, and Esc cancels. Items you cancel are not offered again by the poll.

With "Open PR comments and failing checks for approval by themselves" on (`address_pr_comments_auto`, off by default), a quiet head with new items opens the modal for that PR. A countdown (`address_pr_comments_countdown`, 5 minutes by default, 0 for none) approves the rows as they stand when it ends; any key stops it. Under **Away** there is no modal: every item is approved and the Stage starts. With the switch off, RECENT says `<PR>: N PR comments, /address-pr-comments opens them`.

```
/address-pr-comments @<ticket>
```

Opens the modal by hand, over every item still open on the Ticket's PR, with no countdown.

The modal is not a Question: it never joins their queue and never rings On call.

## Limits and scheduling

- At most `max_pr_sessions` Rebase and Address PR comments sessions run at once (default 2), apart from `max_tickets`, and one per Ticket.
- At most `address_pr_comments_runs` automatic runs per PR (default 3). Past it, new items only get a RECENT line; `/address-pr-comments` still works by hand.
- `/retry`, `/park`, `/rebase` and `/address-pr-comments` are refused for a Ticket with a Question waiting: answer it first.
- A PR Stage's question parks the Ticket under Away. A Parked PR is still polled for its merge, and `/unpark-ticket @<ticket>` takes it back to its PR Stage, never to the Pipeline.
- Both Stages get the Ticket's label skills and guidance, and the open [[Manual Work]] items.

## With Agent merge

Under [[Agent Merge]], the Orchestrator merges a Ticket's PR once Address PR comments' flow has finished on a quiet head: checks green, the listed review bots done, and every PR comment fixed or answered. Agent merge needs `address_pr_comments_auto` on.

## In `/config` and the Setup wizard

`/config` has a **Rebase** page and an **Address PR comments** page, each with its row (App, model, effort) and switch. The Address PR comments page also holds the countdown minutes, the runs per PR, and Agent merge's switch, review bots and bot wait. `max_pr_sessions` is on the Run page. The Setup wizard's Interview asks both switches. Neither Stage runs on codex. See [[Configuration]].

## Skills

`orqa-stage-rebase` and `orqa-stage-address-pr-comments` are the Stage skills. The merge-conflicts job sits on the Rebase row, and the PR comments job on the Address PR comments row. See [[Skills]].
