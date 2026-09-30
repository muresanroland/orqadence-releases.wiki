# Graphify (coming)

> Planned: Epic `harness-u4f`, 5 Tickets. See the [[Roadmap]].

[graphify](https://pypi.org/project/graphifyy/) builds a knowledge graph of a codebase that agents query instead of grepping. Orqadence will keep two graphs with one tool:

- **The code graph**: `graphify update .`, AST only, no LLM, about four seconds. Kept current in the checkout and in every worktree Orqadence creates, without asking. A new worktree copies the checkout's graph and updates it.
- **The Docs pass**: graphify's LLM pass over the repo's docs and images, which adds what they say to the code graph. It runs only when a new `vX.Y.Z` tag whose X or Y differs from the last one handled reaches the default branch, and you say yes to the Question. It runs in its own herdr tab, in an App's session you can watch.

`graphify-out/` stays gitignored.

## Setup

- `orqa init` asks whether to turn it on, installs graphify and builds the first code graph.
- Install by hand: `uv tool install graphifyy`.
- `/config` gets a **graphify** page: the switch (`graphify`, off when unset) and the **Docs pass** row (`docs_pass`: App, model, effort; claude or codex only). The switch is a committed setting.
- The preflight warns when the switch is on and graphify is not on `PATH`; with the switch off nothing blocks.

## While the Shell runs

At open and every 24 hours the Shell refreshes the checkout's graph, upgrades graphify, and checks for a new minor tag; a [[Release]] that pushes one triggers the Docs pass Question at the next check. The Docs pass Question holds up no work and never rings On call.
