# Roadmap

Everything on the earlier roadmap has shipped: Ticket labels and the Extra review, Manual work, Rebase and Address PR comments, graphify, On call, the Release, the Brainstorm, Agent merge, Saved runs and the Setup wizard. Each has its page under **Features** in the sidebar, and the [Releases](https://github.com/muresanroland/orqadence-releases/releases) page says what each version brought.

This page lists only the work not yet merged. Status as of 15 October 2026.

| Work | Kind | Page | Status |
|---|---|---|---|
| App homes (`harness-07p`) | Epic | [[App Homes]] | Specified, not started |
| Decision models for the Judgment (`harness-d04`) | Map | | Being charted |
| Coding standards at setup (`harness-dvh`) | Map | | Being charted |
| More customizable Stages (`harness-e9f`) | Map | | Being charted |
| Personal preferences for Moshi notifications (`harness-mdk`) | Map | | Being charted |

An Epic is specified with its Tickets, ready to run through Orqadence itself. A Map is a [[Brainstorm]] still being charted: its decisions are made one Waypoint at a time, and its last Waypoint writes the Epic that builds them.

## In one paragraph each

**App homes** give each App a config directory of its own, so a Stage session never loads your global agent setup: only the Target repo and what Orqadence curates for it.

**Decision models for the Judgment** let a Wake's action and a Plan's criteria be answered by a decision model other than TypeSafe, Glide first, in its place or beside it.

**Coding standards at setup** give a Target repo its coding standards when the Setup wizard sets it up, so the Review has documented standards to check against: what the file holds, who writes it, and how the Stages read it.

**More customizable Stages** let you shape the Stages your Tickets pass through: what each Stage does, what it reads and which Stages run, without editing the Shipped skills by hand.

**Personal preferences for Moshi notifications** let each person choose what [[On Call]] pushes to their phone and when, kept in their own `.orqadence-local/config.json`.

## Following along

```bash
bd list --type=epic --status=open       # the open Epics and Maps
bd show harness-07p                     # one Epic and its Tickets
```
