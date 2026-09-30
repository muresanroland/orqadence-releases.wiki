# Configuration

```
/config
```

Opens a settings modal docked beside the live Shell. Every change saves at once to `.orqadence/config.json` (committed) or `.orqadence-local/config.json` (per person), and the save line says which. During a run, the Stages that start after a change use it; running ones keep theirs.

## Keys

| Key | Does |
|---|---|
| ↑ ↓ | Move between pages on the left, or settings on an open page |
| Enter or → | Open a page; on a setting, change it |
| Space | Toggle a switch |
| ← or Esc | Back; Esc on the page list closes `/config` |
| Type | Filter an open pick list |

A named model is probed with a one-line prompt before it is saved; it saves only if the App answers. Esc drops a probe.

## Pages

### The Pipeline's Stages

One page per section: **Plan + Implement**, **Review**, **Debate**, **Fix**, **Address**. Each row has an App, a model and an effort:

| Row | `config.json` key | Note |
|---|---|---|
| Implement | `implement` | Plans in plan mode, then implements test-first, reviews itself and commits. Also a **plan model** other than Implement's (`plan_model`), which runs on claude only |
| Review | `review` | Reviews the diff into Findings |
| Review if limited | `review_if_limited` | Runs the Review when the Review's App is Limited and you answer to review with it; `none` leaves wait or open the PR unreviewed |
| Moderator | `moderator` | The Debate's pane: runs the Debate and settles each Finding |
| Debate side A | `side_a` | Argues each Finding, headless; also runs the over-engineering audit |
| Debate side B | `side_b` | Argues each Finding, headless, on a model from another family than side A |
| Fix | `fix` | Fixes the Findings to fix, then opens the PR |
| Address | `address` | Resolves a PR's merge conflicts or review comments |

A change that breaks a check is refused and says why: the Review on Implement's model (no second model would review), the Debate's sides in one family, an App that cannot run that row. On codex only Implement, the Review, its fallback and the Debate's sides can run.

Each Stage's page also picks the **Delegate skill** for each of its jobs. See [[Skills]].

### Apps

Which Apps are installed (on `PATH`) and their models. Six Apps are known: `claude`, `codex`, `pi`, `opencode`, `copilot`, `cursor`.

### Skills

The skills Orqadence installed, with their pinned sources: `a` adds one by source, `u` updates the one under the cursor, `U` updates all, `d` removes one (its jobs go to none). Enter toggles, for you alone, whether the jobs may pick and the Stages load your **personal skills**: `~/.claude/skills`, `~/.agents/skills` and Claude Code plugins'. Off, only Orqadence's, the repo's own and the Apps' built-in ones.

### TypeSafe

On or off; asks the key when there is none. Also the two Judgment floors, typed as a number from 0 to 1, empty for the default:

| Floor | Key | Default | Meaning |
|---|---|---|---|
| Wake floor | `wake_floor` | 0.7 | The Wake Judgment acts on its pick at or above this confidence; below, the Wake is a Question |
| Plan floor | `plan_floor` | 0.65 | A plan is approved when "covers the Ticket" and "in scope" score at least this and "asks a question" below 0.5 |

### Run

`max_tickets`: how many Tickets a run has in the Pipeline at once. Default 3, at least 1, empty puts the default back. The live run takes a change up at once.

### On call

The Moshi token, the minutes a Question waits before the phone rings (default 5), and "Send a test push". Per person, in `.orqadence-local/config.json`. See [[On Call]].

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
  "address":   { "app": "claude", "model": "default", "effort": "default" },
  "typesafe": true,
  "max_tickets": 3
}
```

A missing row or field is its default. Edit it with `/config` rather than by hand: `/config` validates and probes.

## Environment variables

| Variable | Effect |
|---|---|
| `TYPESAFE_API_KEY` | TypeSafe on, without the kept key |
| `MOSHI_WEBHOOK_TOKEN` | On call's token, winning over the saved one |
| `HERDR_ENV` | Set to `1` by herdr in its panes; the preflight requires it |
| `ORQADENCE_INSTALL_DIR` | Where the install script puts `orqa` |

## Coming

Planned features each add a page to `/config`: Ticket labels, Rebase, Address PR comments (with Agent merge), Release, graphify and Brainstorm. See the [[Roadmap]].
