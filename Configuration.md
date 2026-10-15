# Configuration

```
/config
```

Opens a settings modal docked beside the live Shell. During a run, the Stages that start after a save use it; running ones keep theirs.

## Keys

| Key | Does |
|---|---|
| ↑ ↓ | Move between pages on the left, or settings on an open page |
| Enter or → | Open a page; on a setting, change it |
| Space | Toggle a switch |
| Tab | Move the setting's marker between the REPO and YOURS columns |
| `s` | Save every pending change |
| ← or Esc | Back; Esc on the page list closes `/config` |
| Type | Filter an open pick list |

Every setting and Delegate pick is **pending until `s` saves it**, and a pending setting is marked as such. Adding, updating or removing a skill on the Skills page takes effect at once, and Esc or Discard cannot undo it: removing one also deletes its files and resets the job picks that named it. Esc with changes pending opens a modal listing them, with **Save**, **Discard** and **Cancel**. Each change is saved to its own file, read afresh at the save.

A named model is probed with a one-line prompt first, off the screen; it becomes pending only if the App answers. A change that breaks a check is refused and says why: the Review on Implement's model (no second model would review), the Debate's sides in one family, an App that cannot run that row.

## REPO and YOURS

A setting that can be a **Personal override** shows two columns: **REPO**, what the committed `.orqadence/config.json` says, and **YOURS**, your override in `.orqadence-local/config.json`, when you have one. A marker shows which one a change goes to. Tab moves the marker, and any pending edit with it, to the other column. Moving it off YOURS drops your override (pending, like any change); moving it back before a save keeps it.

A Personal override is read over the repo's value on your machine only. It never leaves the machine and is never reviewed, so it covers only what does not change the text a Stage runs:

- A **row** is overridden whole: App, model and effort together, and on Implement its plan model too. This covers every Stage row, the Debate's sides and Review if limited.
- Every **other key** (a cap, a switch, a floor) is overridden one key at a time. `review_bots` is replaced whole.
- **Never** a Ticket label, a skill, a Delegate skill pick, the Release template or a secret. Those stay committed and reviewed. A Ticket's label still goes over your override.

Settings with no REPO column are yours alone: the TypeSafe key, On call and the Brainstorm's Remote Control. Settings with no YOURS column are the repo's alone: the labels, the skills, the Delegate skill picks and the Release template.

## Commit changes to repo?

When a save wrote repo settings, `/config` asks **Commit changes to repo?**, listing them. Yes opens a **Settings pull request**: only that save's settings, put onto the default branch as it stands in a worktree of its own, never your checkout's other changes. It carries the GitHub label `orqa:no-review`, so the review bots skip it. One Settings pull request is open in a Target repo at a time, whoever opened it; a later yes waits for it to merge or close.

The Shell watches it while it is open. Under [[Agent Merge]] the Shell merges it once its checks are green. Once it merges, by Orqadence or by hand, the checkout's uncommitted copies that match it are discarded when no run is live, so a `git pull` brings them back. No leaves the changes uncommitted in the checkout.

## Pages

Sixteen pages, in this order on the left: **Plan + Implement**, **Review**, **Debate**, **Fix**, **Quality**, **Rebase**, **Address PR comments**, **Release**, then, after a rule, **Apps**, **Skills**, **Labels**, **TypeSafe**, **Run**, **On call**, **graphify** and **Brainstorm**.

### The Stage pages

Each row has an App, a model and an effort:

| Row | `config.json` key | Page | Default App | Note |
|---|---|---|---|---|
| Implement | `implement` | Plan + Implement | claude | Plans in plan mode, then implements test-first, reviews itself and commits. A **plan model** other than Implement's (`plan_model`) runs on claude only |
| Review | `review` | Review | codex | Reviews the diff into Findings |
| Review if limited | `review_if_limited` | Review | none | Runs the Review when the Review's App is Limited and you answer to review with it; `none` leaves wait or open the PR unreviewed |
| Moderator | `moderator` | Debate | claude | The Debate's pane: runs the Debate and settles each Finding |
| Debate side A | `side_a` | Debate | claude | Argues each Finding, headless; also runs the over-engineering audit |
| Debate side B | `side_b` | Debate | codex | Argues each Finding, headless, on a model from another family than side A |
| Fix | `fix` | Fix | claude | Fixes the Findings to fix, then opens the PR |
| Quality | `quality` | Quality | claude | Judges the Ticket's diff for simplicity, by its quality job's Delegate skill (`orqa-quality-review` by default), and fixes its presumptive blockers in the worktree, before the PR opens. The page's switch, `quality_on` at the top of `config.json`, is off by default; a Target repo needs `orqa-stage-quality` on its default branch before turning it on |
| Rebase | `rebase` | Rebase | claude | Rebases a PR that conflicts with main, keeping both sides' intent or asking you |
| Address PR comments | `address_pr_comments` | Address PR comments | claude | Fixes a PR's comments and failing checks, and pushes to the same PR |

Model and effort default to `default`, the App's own. On codex only Implement, the Review, Review if limited and the Debate's sides can run; every other App runs every row.

Each Stage's page also picks the **Delegate skill** for each of its jobs: test-first, self-review, working-mode and prose on Plan + Implement, review on Review, audit on Debate, quality on Quality, merge-conflicts on Rebase, and pr-comments on Address PR comments. The pick is saved in `.orqadence/skills.json`, the Skill manifest, and reaches Tickets once it is merged on their base. See [[Skills]].

The **Rebase** page also holds "Rebase PRs that conflict with main by themselves?" (`rebase_auto`). The **Address PR comments** page holds "Open PR comments and failing checks for approval by themselves?" (`address_pr_comments_auto`), the approval modal's countdown minutes (`address_pr_comments_countdown`, 0 waits) and the runs per PR (`address_pr_comments_runs`), then, under **AGENT MERGE**:

| Setting | Key | Default | Meaning |
|---|---|---|---|
| Merge Ticket PRs by themselves? | `agent_merge` | off | Only with `address_pr_comments_auto` on; turning that off turns this off |
| coderabbit, greptile | `review_bots` | none | The review bots the repo has: Agent merge waits for their review |
| bot wait minutes | `bot_wait` | 30 | How long Agent merge waits for a ticked bot; past it the merge is a Question |

See [[Rebase and Address PR Comments]] and [[Agent Merge]].

### Release

"Turn on releases (the `orqa:release` label)?" (`release_on`, off by default). Off, the label is ignored. Below the switch, the Release template (`release`): see [[Release]].

### Apps

Which Apps are installed (on `PATH` when `/config` opened) and their models. Six Apps are known: `claude`, `codex`, `pi`, `opencode`, `copilot`, `cursor`. The Shell installs herdr's integration for each.

### Skills

The skills Orqadence installed, with their pinned sources: `a` adds one by source, `u` updates the one under the cursor, `U` updates all, `d` removes one (its jobs go to none). A row above them turns your **personal skills** on or off, for you alone: `~/.claude/skills`, `~/.agents/skills` and Claude Code plugins'. On, the jobs may pick them and the Stages load them; off, only Orqadence's, the repo's own and the Apps' built-in ones.

### Labels

The Ticket labels of `config.json`. On the list, `a` adds a label, `e` or Enter opens it, `r` renames it (its PR template mapping follows), `d` deletes it (its PR template file stays). An open label shows its kind (area or modifier), its skills, its guidance, its PR template, whether a human merges its PRs (`human_merge`), an Area label's **Extra review** (skill, position, Debate on or off, App, model, effort) and the Stage rows it overrides. See [[Ticket Labels and Extra Review]].

`/config` keeps the GitHub labels in step: a label it adds, renames or turns from Area to Modifier is made or set again on GitHub, as are `orqa:release` and `orqa:breaking` when it turns releases on.

### TypeSafe

On or off (`typesafe`, on by default); Enter turns it, asking first to turn it off. The key, yours alone, kept in `.orqadence-local/typesafe-key`; `/config` asks for it when there is none. Then the two Judgment floors, typed as a number from 0 to 1, empty for the default:

| Floor | Key | Default | Meaning |
|---|---|---|---|
| Wake floor | `wake_floor` | 0.7 | The Wake Judgment acts on its pick at or above this; below, the Wake is a Question |
| Plan floor | `plan_floor` | 0.65 | A plan is approved when "covers the Ticket" and "in scope" reach it and "asks a question" stays below 0.5 |

### Run

| Setting | Key | Default | Meaning |
|---|---|---|---|
| tickets at once | `max_tickets` | 3 | Tickets in the Pipeline at once, in an Epic run or a Ticket run |
| PR sessions at once | `max_pr_sessions` | 2 | Rebase and Address PR comments sessions at once, together, apart from `max_tickets` |

The live run takes a change up at once.

### On call

The Moshi token, the minutes a Question waits before On call starts (default 5), and "Send a test push". Yours alone, in `.orqadence-local/config.json`. See [[On Call]].

### graphify

"Turn on graphify (the code graph and the Docs pass)?" (`graphify`, off by default), and the **Docs pass** row (`docs_pass`: App, model, effort), which runs on claude or codex only. The Shell installs graphify; `/config` never does. Turned on, its Settings pull request writes graphify's section into the agent doc. See [[Graphify]].

### Brainstorm

Four rows, each with App, model and effort: `brainstorm_chart` (charts an Idea into a Map or Tickets, with you), `brainstorm_waypoint` (works a Waypoint with you), `brainstorm_research` (a Research Waypoint in the background) and `brainstorm_epic` (writes the build Epics and opens the docs pull request). Then `max_research`, the Research Waypoints running at once (default 2), and **Remote Control**, yours alone: on, the charting, Waypoint and build-Epic sessions on claude start with `--remote-control`, so you can answer them from claude.ai/code or the Claude app. Research and the Ticket Stages never get it. It needs your claude.ai login. See [[Brainstorm]].

## `config.json`

A minimal committed file:

```json
{
  "implement": { "app": "claude", "model": "default", "effort": "default" },
  "review":    { "app": "codex",  "model": "default", "effort": "default" },
  "moderator": { "app": "claude", "model": "default", "effort": "default" },
  "side_a":    { "app": "claude", "model": "default", "effort": "default" },
  "side_b":    { "app": "codex",  "model": "default", "effort": "default" },
  "fix":       { "app": "claude", "model": "default", "effort": "default" },
  "typesafe": true,
  "max_tickets": 3
}
```

A missing row or key is its default. A `config.json` that still has an `address` row from an older Orqadence uses it for both `rebase` and `address_pr_comments`. Edit it with `/config` rather than by hand: `/config` validates and probes.

Every top-level key:

| Key | Default | Page |
|---|---|---|
| `implement`, `review`, `moderator`, `side_a`, `side_b`, `fix`, `rebase`, `address_pr_comments` | See the Stage table | The Stage pages |
| `review_if_limited` | none | Review |
| `docs_pass` | claude | graphify |
| `brainstorm_chart`, `brainstorm_waypoint`, `brainstorm_research`, `brainstorm_epic` | claude | Brainstorm |
| `typesafe` | true | TypeSafe |
| `wake_floor` | 0.7 | TypeSafe |
| `plan_floor` | 0.65 | TypeSafe |
| `max_tickets` | 3 | Run |
| `max_pr_sessions` | 2 | Run |
| `rebase_auto` | false | Rebase |
| `address_pr_comments_auto` | false | Address PR comments |
| `address_pr_comments_countdown` | 5 | Address PR comments |
| `address_pr_comments_runs` | 3 | Address PR comments |
| `agent_merge` | false | Address PR comments |
| `review_bots` | `[]` | Address PR comments |
| `bot_wait` | 30 | Address PR comments |
| `release_on` | false | Release |
| `release` | Detected by the Setup wizard | Release |
| `graphify` | false | graphify |
| `max_research` | 2 | Brainstorm |
| `labels` | The labels picked at setup | Labels |

## `.orqadence-local/config.json`

Yours alone, never committed:

| Key | Holds |
|---|---|
| `overrides` | Your Personal overrides, shaped like the repo's `config.json` |
| `on_call` | The Moshi `token` and the `minutes` |
| `personal_skills` | Whether your personal skills are on |
| `brainstorm_remote_control` | The Brainstorm's Remote Control |

A file that cannot be read stops what reads it, naming the file, as a broken repo `config.json` does.

## Environment variables

| Variable | Effect |
|---|---|
| `TYPESAFE_API_KEY` | The TypeSafe key, winning over the kept one |
| `MOSHI_WEBHOOK_TOKEN` | On call's token, winning over the saved one |
| `HERDR_ENV` | Set to `1` by herdr in its panes; the preflight requires it |
| `ORQADENCE_INSTALL_DIR` | Where the install script puts `orqa` |
| `VISUAL`, `EDITOR` | The editor Ctrl+G opens from `/brainstorm`'s idea modal |
