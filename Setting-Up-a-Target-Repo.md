# Setting Up a Target Repo

A **Target repo** is the repository whose Epic you want worked on. Orqadence is run from inside it. Set it up once, from a herdr pane in the repo:

```bash
orqa init
```

`orqa` alone does the same in a folder not set up yet. Both open the **Setup wizard**, which needs a terminal. It is a full-screen wizard in five steps:

1. **Tools**: git, gh, bd, herdr, `claude` or `codex`, and graphify. What is missing is installed after one confirm. The sign-ins run in the terminal.
2. **GitHub**: create a repo, or connect one you can see, cloned or added as `origin`.
3. **Interview**: an App session reads the code and asks, one question at a time, what the project is and how its runs go. That covers TypeSafe, Rebase, Address PR comments, Agent merge, the review bots, Release, On call and graphify. It picks skills, Ticket labels and Extra reviews only from the Catalog compiled into `orqa`.
4. **Review**: check and toggle the picks, and see what was left out and why.
5. **Apply**: sets the folder up from the picks:
   - `bd init`
   - the code, when you chose to create it
   - the Shipped skills, each job's default Delegate skill and the picked skills, in `.orqadence/skills/`
   - `AGENTS.md`'s Tech stack and Build and test sections, and the beads docs setup
   - the labels and their PR templates, the switches and the release template
   - herdr's integrations and graphify
   - the initial commit, or a Settings pull request on a repo with history
   - the preflight, whose verdict stays on screen until you press Enter

Quit midway and `orqa` resumes from the step you were on.

On a repo whose `.orqadence/config.json` is committed, `init` runs the wizard as a review: it proposes additions and removals to what is installed, each with a reason, and lands the changes as a Settings pull request.

`init` is only the wizard: nothing runs after it, and without a terminal it refuses. The review's Apply also writes the review bots' exclusion and keeps the GitHub labels. Its last step is the preflight, which reports anything still missing. See [[Troubleshooting]] for each message.

`init --force` also overwrites every Shipped skill, edited and kept ones too, in the review's Settings pull request.

This machine's steps run in the Shell each time it opens. It installs herdr's integration for `claude` and `codex` when it is missing or outdated, and installs graphify when it is on and not on `PATH`. With TypeSafe on and no key it says so: type the key on `/config`'s TypeSafe page, which keeps it in `.orqadence-local/typesafe-key`, readable only by you.

## The skills it installs

Apply installs these in `.orqadence/skills/`, each linked from `.agents/skills/` and `.claude/skills/` by a relative folder link:

- the Stage skills: `orqa-stage-implement`, `orqa-stage-review`, `orqa-stage-moderate`, `orqa-stage-fix`, `orqa-stage-rebase` and `orqa-stage-address-pr-comments`;
- `orqa-code-graph`, which Implement loads when graphify is on and its worktree has a code graph;
- `orqa-create-pr`, which the Fix Stage runs to open the pull request;
- the Extra review skills `orqa-frontend-review`, `orqa-infra-review`, `orqa-db-review` and `orqa-contract-review`;
- `orqa-address-pr-comments`, `orqa-resolving-merge-conflicts` and `orqa-quality-review`, the PR comments, merge conflicts and quality jobs' defaults;
- `orqa-manual-work`, which says how a session files [[Manual Work]];
- the Brainstorm skills `orqa-brainstorm-chart`, `orqa-brainstorm-epic`, `orqa-brainstorm-waypoint`, `orqa-brainstorm-prototype` (which the waypoint skill loads for a prototype) and `orqa-brainstorm-research`, and `orqa-brainstorm-grilling` and `orqa-brainstorm-domain-modeling`, which every Brainstorm skill loads;
- each job's default Delegate skill, pinned by commit: `orqa-tdd`, `orqa-code-review`, `orqa-ponytail`, `orqa-caveman` and `orqa-ponytail-review`;
- with TypeSafe on, `orqa-typesafe-ai`.

A picked Ticket label brings its own skills too, such as `orqa-security-review` for `orqa:security` and `orqa-kubernetes` for `orqa:infra`: see [[Ticket Labels and Extra Review]].

Commit the skills and the links. They are yours to edit from then on. Every skill Orqadence installs is named `orqa-<name>`, so none collides with a skill of your own. A Stage skill the repo already has in `.agents/skills` moves into `.orqadence/skills` as it is, with a link left behind.

Apply also writes, only where missing, the beads `docs/agents` setup the skills read (`docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`) and an Agent skills block in `CLAUDE.md`, or `AGENTS.md` when there is no `CLAUDE.md`. It keeps on GitHub the labels Orqadence puts on pull requests: `orqa:human-merge`, `orqa:no-review`, each Ticket label, and with releases on `orqa:release` and `orqa:breaking`. For each review bot you listed (coderabbit, greptile), it writes the exclusion that makes the bot skip a pull request labelled `orqa:no-review`, in `.coderabbit.yaml` or `greptile.json`; a file it cannot edit is left as it is, with a note of what to add by hand.

## Shipped skill updates

The Shipped skills live in `.orqadence/skills/`, each linked from `.agents/skills/` and `.claude/skills/` by a relative folder link. A new orqa release can ship newer ones. The first time the Shell opens on such a release, it fetches origin and shows a modal listing each Shipped skill that is newer than the one recorded on origin's default branch. Each row says how the skill stands: unedited since install, edited locally, new in this version, retired by Orqadence, or now shipped in place of a fetched copy. Unedited and new rows start checked.

Space toggles a row and Enter applies. Checked skills are written. An unchecked skill is marked kept in `.orqadence/skills.json`, so the whole team keeps it, and no later update lists or writes it; only `orqa init --force` does. Both go out as a Settings pull request, never into your checkout. Esc closes the modal, and the next open asks again.

The Shell shows no modal when a skills Settings pull request is already open, from anyone; it names that PR instead. A teammate's merged update counts before you pull it. An orqa older than the version that wrote a skill never writes it and tells you to update orqa.

## What gets committed

Commit `.orqadence/` and the skill links. It holds the settings every checkout should share:

| File | Holds |
|---|---|
| `.orqadence/config.json` | The App, model and effort per Stage, TypeSafe on or off, `max_tickets` and the other caps, the Judgment floors, the switches (Rebase, Address PR comments, Agent merge, releases, graphify), the review bots, the Ticket labels and the Release template. See [[Configuration]] |
| `.orqadence/skills.json` | The Skill manifest: which skill each job delegates to, and which Shipped skills are kept |
| `.orqadence/installed-skills.json` | The record of the skills `init` installed, with their pinned sources |
| `.orqadence/skills/` | The skill files themselves |
| `.agents/skills/orqa-*`, `.claude/skills/orqa-*` | Relative links into `.orqadence/skills/` |
| `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/` | The PR templates, one per picked Area label |

A Ticket runs the skills of its base branch, so a skill edit reaches Tickets once it is merged. `init` also writes `.orqadence-local/` with a `.gitignore` of `*` inside, so that folder ignores itself; `init` adds nothing to the repo's own `.gitignore`.

## Upgrading a checkout from an older Orqadence

In a checkout an older `init` set up, `init` moves the skills it put in `.agents/skills` into `.orqadence/skills` and leaves links behind; the repo's own skills stay where they are. Skills it put at user level (`~/.agents/skills`) are copied in as they are, edits kept. An install from before the `orqa-` prefix is renamed, its links, picks and record with it: commit the rename and merge it, since a Ticket runs the skills on its base.

In a checkout an older Orqadence set up, `init` first lists the run files it left in `.orqadence/` (state, log, runs, worktrees), naming each worktree with uncommitted changes, and asks to delete them. Yes removes the worktrees, keeps their branches, and loses the saved run. No, or nobody answering, stops `init` with nothing changed.

## Next

[[Running an Epic]]
