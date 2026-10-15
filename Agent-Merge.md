# Agent Merge

By default you merge every PR. **Agent merge** is the Target repo's switch that lets the Orchestrator merge a Ticket's PR itself, once Address PR comments' flow has finished on a quiet head:

- checks green;
- the repo's review bots done;
- every PR comment fixed or answered.

It is off by default, and only works with Address PR comments opened by themselves (`address_pr_comments_auto`). Only the Orchestrator merges, with the repo's merge method; a Stage session never does. A merged Ticket closes, and the Tickets waiting on it start.

## The merge Question

Anything still open is a Question: a PR comment left open once Address PR comments is done with the PR, or a listed bot with no review `bot_wait` minutes after the PR opened. The options are **merge** or **park**, and for a silent bot **keep waiting**.

While you are Away (see [[Questions]]), a Judgment answers it over the diff and the open items: it merges at or above the Wake floor and parks otherwise.

A merge GitHub refuses parks the Ticket; unparking tries the merge again. A Ticket parked by the merge Question keeps its PR, and unparking asks again.

## Human-merge labels

A Ticket label configured `human_merge` keeps its Tickets' PRs for a human. The shipped `orqa:security`, `orqa:database` and `orqa:infra` are. The built-in `orqa:human-merge` does the same on one Ticket. Such a PR carries the GitHub label `orqa:human-merge`, and the Orchestrator never merges it, even under Agent merge. See [[Ticket Labels and Extra Review]].

## No-review pull requests

These PRs carry the GitHub label `orqa:no-review`, which the review bots are configured to skip:

- the Release's version PR;
- a Settings pull request;
- a Brainstorm's docs pull request;
- a Ticket's PR when the Ticket carries `orqa:no-review`;
- a PR whose every changed file is Markdown or a skill.

Under Agent merge a No-review pull request merges once its checks are green, unless a human must merge it. A Ticket's PR labelled only for its Markdown and skills loses the label when a later push changes other files, and then waits for the bots.

The Setup wizard writes the exclusion into the bots' config: `"!orqa:no-review"` in `reviews.auto_review.labels` of `.coderabbit.yaml`, and `orqa:no-review` in `disabledLabels` of `greptile.json`, or of `.greptile/config.json` when the repo has one. A file it cannot edit is left as it is, and it says what to add by hand.

## Settings

In `.orqadence/config.json`, on the Address PR comments page of `/config` under AGENT MERGE:

| Key | Default | Meaning |
|---|---|---|
| `agent_merge` | off | The switch. Refused while `address_pr_comments_auto` is off; turning that off turns this off |
| `review_bots` | none | The bots the repo has: `coderabbit`, `greptile` |
| `bot_wait` | 30 | Minutes to wait for a listed bot's review before the merge is a Question |

Each can also be a Personal override for you alone. See [[Configuration]].

The Setup wizard's Interview asks whether Ticket PRs merge by themselves, and which review bots the repo has.

## The Release under Agent merge

The version PR merges once its checks are green and is tagged without the tag Question. See [[Release]].
