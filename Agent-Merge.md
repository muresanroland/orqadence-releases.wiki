# Agent Merge (coming)

> Planned: Epic `harness-72t`, 8 Tickets, after [[Ticket Labels and Extra Review]], [[Release]] and [[Rebase and Address PR Comments]]. Decision: ADR 0007, superseding ADR 0002's human-only merge. See the [[Roadmap]].

Today every PR is merged by a human, and the skills say so ("You never merge"). **Agent merge** is the Target repo's switch that lets the Orchestrator merge a Ticket's PR itself, once Address PR comments' flow has finished on a quiet head:

- checks green;
- the repo's review bots done;
- every PR comment fixed or answered.

Anything still open (an open PR comment, a silent bot after `bot_wait`) is a Question: **merge** or **park**. Under Away the Question is put to TypeSafe. A refused merge parks the Ticket. Never by a Stage session: only the Orchestrator merges, with the repo's merge method.

## Human-merge labels

A label configured `human_merge` keeps its Tickets' PRs for a human, as `security`, `db` and `infra` ship. The built-in `orqa:human-merge` does the same on one Ticket. Such a PR carries the GitHub label `orqa:human-merge` and is never merged by the Orchestrator, even under Agent merge.

## No-review PRs

The Release's version PR, or one whose every changed file is Markdown or a skill, carries the GitHub label `orqa:no-review`. `orqa init` writes the exclusion into the review bots' config (`.coderabbit.yaml`, Greptile's), so they skip it, and under Agent merge it merges once its checks are green.

## Settings

In `config.json`, on the Address PR comments page of `/config`:

| Key | Default | Meaning |
|---|---|---|
| `agent_merge` | off | The switch. Only with `address_pr_comments_auto` on; turning that off turns this off |
| `review_bots` | none | Which bots the repo has: `coderabbit`, `greptile` |
| `bot_wait` | 30 minutes | How long to wait for a listed bot before treating it as silent |

`orqa init` asks "Merge Ticket PRs by themselves? (security, db and infra Tickets still wait for you)", Enter meaning no; yes asks which bots the repo has.

## Release under Agent merge

The version PR carries `orqa:no-review`, merges on green and is tagged without the tag Question. See [[Release]].
