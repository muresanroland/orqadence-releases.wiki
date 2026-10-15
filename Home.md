<p align="center">
  <img src="https://raw.githubusercontent.com/muresanroland/orqadence-releases/main/assets/brand/orqadence-banner.gif" alt="Orqadence — terminal orchestrator" width="640">
</p>

Orqadence drives a [beads](https://github.com/gastownhall/beads) Epic through a fixed multi-agent pipeline, from Tickets to open pull requests, with every agent visible in [herdr](https://herdr.dev).

Each Ticket gets its own git worktree and its own herdr tab, and passes through four Stages:

1. **Implement**: an agent writes a plan, which is approved before any edit, then implements it test-first and commits.
2. **Review**: a second agent, on another model, reviews the diff into Findings.
3. **Debate**: a neutral Moderator has two sides, on models from different families, argue each Finding; each ends as fix or skip.
4. **Fix**: an agent applies the fix items.

Review, Debate and Fix repeat for up to 3 Rounds, then a pull request opens. You merge it, or with Agent merge on Orqadence does. Orqadence then closes the Ticket, cleans up its worktree and starts the Tickets that were waiting on it.

You drive all of it from the **Shell**, a full-terminal screen that `orqa` opens inside a herdr pane. It lists your Epics and Tickets, takes slash commands, and puts a **Question** to you whenever the Orchestrator cannot act alone.

## Start here

1. [[Requirements and Dependencies]]: every tool Orqadence needs, how to install and log in to each.
2. [[Installation]]: install `orqa` and updates.
3. [[Setting Up a Target Repo]]: the Setup wizard, which `orqa` opens in a folder not set up yet.
4. [[Running an Epic]]: create an Epic and its Tickets, open the Shell, watch, merge.

## Using it day to day

- [[The Shell]]: the screen, its keys, the `/` and `@` pickers, the demo.
- [[Shell Commands]]: every slash command.
- [[Questions]]: plan approvals, stuck sessions, Wakes, Away and Parked Tickets.
- [[Configuration]]: `/config`, the App, model and effort per Stage, your Personal overrides, TypeSafe, Run, On call.
- [[Skills]]: the Shipped skills, Delegate skills per job, your own skills.
- [[Usage Limits]]: what happens when an App hits its provider's limit.
- [[On Call]]: your phone rings when a Question waits.
- [[Files and State]]: what lives in `.orqadence/` and `.orqadence-local/`, Saved runs.
- [[Troubleshooting]]: preflight messages and common fixes.
- [[Glossary]]: the vocabulary, from `CONTEXT.md`.

## Features

- [[Brainstorm]]: chart an idea into Tickets or a Map from the Shell, and work the Map's Waypoints with you.
- [[Ticket Labels and Extra Review]]: `orqa:<name>` labels that change how a Ticket runs, PR templates, a second review per area.
- [[Manual Work]]: what a session cannot do itself, filed for you as steps, a wizard or a prompt.
- [[Rebase and Address PR Comments]]: a conflicting PR rebased, and its PR comments and failing checks fixed or answered, by themselves or on your command.
- [[Agent Merge]]: the Orchestrator merges Ticket PRs unless a human must.
- [[Release]]: a run that ends by raising the version and opening the version PR.
- [[Graphify]]: a code graph kept current in the checkout and every worktree.

## Coming

The [[Roadmap]] lists the work not yet shipped, among it [[App Homes]]: every session on its own curated config, apart from your global one.

## Links

- Repository: https://github.com/muresanroland/orqadence-releases
- Releases: https://github.com/muresanroland/orqadence-releases/releases
- License: PolyForm Noncommercial 1.0.0. Free for personal, hobby, research and nonprofit use. Commercial use needs a separate license; contact [@muresanroland](https://github.com/muresanroland).
