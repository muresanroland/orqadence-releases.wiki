# Graphify

[graphify](https://pypi.org/project/graphifyy/) builds a knowledge graph of a codebase that agents query instead of grepping. With graphify on, Orqadence keeps two graphs with one tool:

- **The code graph**: `graphify update .`, AST only, no LLM, a few seconds. Kept current in the checkout and in every worktree Orqadence creates, without asking. A new worktree copies the checkout's `graphify-out/` and updates it there. The Implement Stage loads the `orqa-code-graph` skill to find its way through the worktree's graph.
- **The Docs pass**: graphify's LLM pass over the repo's docs and images, which adds what they say to the code graph. It runs only when a new `vX.Y.Z` tag whose X or Y differs from the last one handled reaches the default branch, and you say yes to its Question. A patch-only tag never counts.

`graphify-out/` stays gitignored.

## Setup

- The Setup wizard's Interview asks whether to turn graphify on. Its Tools step installs graphify by the Catalog's command (`uv tool install graphifyy`). Apply adds `graphify-out/` to `.gitignore` and writes graphify's section into the agent doc, `CLAUDE.md` or `AGENTS.md`.
- `/config` has a **graphify** page: the switch (`graphify`, off by default, a committed setting) and the **Docs pass** row (`docs_pass`: App, model and effort, on claude or codex only). Turning the switch on from `/config` writes graphify's section into the agent doc through its Settings pull request. `/config` never installs graphify.
- The preflight warns when the switch is on and graphify is not on `PATH`; nothing blocks.

## While the Shell runs

At open, and every 24 hours while it stays open, the Shell runs a pass in the checkout:

1. installs graphify when it is not on `PATH`;
2. refreshes the checkout's code graph;
3. upgrades graphify and installs its skill for claude and codex;
4. checks for a new major or minor tag merged into origin's default branch.

A failed step is one RECENT line, and the pass goes on to the next.

A new tag, such as one a [[Release]] pushed, raises the Docs pass Question. Yes starts the `docs_pass` row's App in a herdr tab labelled `graphify`, in a session you can watch. When it leaves a newer graph, the tag's X.Y is recorded in `.orqadence-local/graphify-docs-pass` and the tab closes. No also records it. A pass that does not finish records nothing, so the next check asks again, and its tab stays open so you can read why.

The Docs pass Question holds up no work and never rings On call.
