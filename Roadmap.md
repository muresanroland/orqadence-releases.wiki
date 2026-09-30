# Roadmap

Every feature below is specified as a beads Epic in the Orqadence repo, with its Tickets written to run through Orqadence itself. The vocabulary is already in `CONTEXT.md` (see [[Glossary]]) and the decisions in `docs/adr/`. None of it is in a release yet; each page says what will change when it lands. Status as of 30 September 2026.

| Order | Epic | Page | Status |
|---|---|---|---|
| 1 | Committed `.orqadence` and `.orqadence-local` (`harness-7ji`) | [[Files and State]] | Shipped |
| 2 | Notice modal, `/config` errors, update notice (`harness-tee`) | [[The Shell]] | Shipped |
| 3 | Ticket labels, PR templates and the Extra review (`harness-brd`) | [[Ticket Labels and Extra Review]] | In progress |
| 4 | Manual work (`harness-a19`) | [[Manual Work]] | Planned |
| 5 | Rebase and Address PR comments (`harness-2rc`) | [[Rebase and Address PR Comments]] | Planned |
| 6 | graphify (`harness-u4f`) | [[Graphify]] | Planned |
| 7 | On call (`harness-we9`) | [[On Call]] | Shipped |
| 8 | Release (`harness-ajt`) | [[Release]] | Planned |
| 9 | Brainstorm (`harness-1n3`) | [[Brainstorm]] | Planned |
| | Agent merge (`harness-72t`), after 3, 5 and 8 | [[Agent Merge]] | Planned |
| | App homes (`harness-07p`) | [[App Homes]] | Planned |

The order is the build order: each Epic assumes the ones before it are merged.

## In one paragraph each

**Ticket labels** let a bd label `orqa:<name>` change how a Ticket runs: the skills and guidance its code-editing Stages get, the App, model or effort of any Stage, the PR template, and an Extra review such as a security review after the Review. **Manual work** is what a session cannot do itself, above all anything needing a credential, filed for you as steps, a wizard or a prompt, and marked done from `/manual-work`. **Rebase and Address PR comments** split today's `/address` into two Stages that can run by themselves: a rebase when a PR conflicts with main, and an approval modal listing the PR comments and failing checks to fix. **graphify** keeps a code graph of the Target repo current in the checkout and every worktree, with an LLM pass over the docs offered on each new minor version. **Release** ends a run carrying `orqa:release` by raising the version and opening the version PR. **Brainstorm** turns an idea into Tickets, or into a Map of Waypoints worked with you one session at a time, research running alongside, until the Epics are written. **Agent merge** lets the Orchestrator merge a Ticket's PR once checks are green, the bots are done and every comment is handled, unless a Human-merge label says a human must. **App homes** give each App a config directory of its own, so sessions never load your global setup.

## Following along

```bash
bd list --type=epic --status=open       # the Epics
bd show harness-1n3                     # one Epic and its Tickets
```

The reasoning behind each decision is on the closed Waypoints of the map `harness-bsg`: `bd show harness-bsg.<n> --json --include-comments`.
