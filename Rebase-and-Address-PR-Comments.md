# Rebase and Address PR Comments (coming)

> Planned: Epic `harness-2rc`, 8 Tickets. See the [[Roadmap]].

Today `/address @<ticket>` runs one Stage that resolves merge conflicts and review comments together, on your command. This Epic splits it into two Stages that can also run by themselves, both outside the Pipeline.

## Rebase

Brings a Ticket's open PR back onto the default branch when it conflicts. It fetches, rebases keeping both sides' intent with the merge-conflicts Delegate skill, runs the tests, pushes with `--force-with-lease` and checks the PR reads MERGEABLE. A conflict that cannot keep both intents is a Question: the hunk, what each side meant, and ours, theirs or a merge you describe.

Switch: "Rebase PRs that conflict with main by themselves" (`rebase_auto`, default off). Off, it runs on your command.

## Address PR comments

Acts on a Ticket's open PR once its checks and bots are done: fixes the PR comments and failing checks you approved, answers the others as won't fix, and pushes to the same PR. A comment covered by another open Ticket of the run is answered "covered by <ticket>", not fixed. A failing check is read with `gh run view --log-failed`. It also keeps the PR body current: screenshots taken again for `orqa:fe`, stale label sections refreshed.

## The PR poll

The 30-second PR poll becomes one GraphQL query per PR that also tells a **quiet head** (checks green, the repo's review bots done) and lists the PR comments and failing checks. It never touches the Release's version PR.

## The approval modal

With "Open PR comments and failing checks for approval by themselves" on (`address_pr_comments_auto`, default off), a quiet head with new items opens a modal for that PR: the Ticket and its PR, one checkbox row per item with its summary and rating, all checked, and **[Fix comments]** and **[Cancel]**. A countdown (`address_pr_comments_countdown`, default 5 minutes, 0 for none) approves the rows as they stand at zero; any key stops it. Enter approves, Esc cancels and the items are not offered again.

It is not a Question: it never joins the queue and never rings On call. Under **Away** there is no modal: every item is approved and the Stage starts. With the switch off, RECENT says `<PR>: N PR comments, /address-pr-comments opens them`.

```
/address-pr-comments @<ticket>
```

Opens the modal by hand with every item not yet fixed or answered, and no countdown. It replaces today's `/address`.

## Limits and scheduling

- At most `max_pr_sessions` Rebase and Address PR comments sessions at once (default 2), apart from `max_tickets`; one per Ticket, Rebase first.
- At most `address_pr_comments_runs` runs per PR (default 3); past it, new items only get a RECENT line, and the command still works by hand.
- A PR Stage's question parks the Ticket under Away; a Parked PR is still polled; `/continue` returns it to its PR Stage.

## In `/config` and `init`

Two pages, **Rebase** and **Address PR comments**, each with its row (App, model, effort) and switches; the Run page gains `max_pr_sessions`. `orqa init` asks the two yes/no questions, Enter meaning no. A `config.json` that still has an `address` row keeps its App, model and effort for both new rows.

## Skills

`orqa-stage-address` becomes `stage-rebase` and `stage-address-pr-comments`. `address-pr-comments` becomes a Shipped skill and the default Delegate skill of a new job on the Address PR comments row; the merge-conflicts job moves to the Rebase row.
