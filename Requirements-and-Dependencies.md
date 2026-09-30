# Requirements and Dependencies

Orqadence is one binary, `orqa`, that drives other tools. Nothing is bundled: each tool below is installed and logged in on its own, and `orqa init` checks for them in a preflight (see [[Troubleshooting]]).

## Platform

| | |
|---|---|
| Release binaries | macOS on Apple Silicon (`aarch64-apple-darwin`), Linux x86_64 (`x86_64-unknown-linux-gnu`) |
| Other platforms | Build from source with Rust 1.89 or newer (see [[Installation]]); a source build never self-updates |
| Terminal | Any terminal that runs herdr; the Shell is a full-screen terminal UI with mouse-wheel scrolling |

## Required tools

### <img src="https://www.google.com/s2/favicons?domain=herdr.dev&sz=64" alt="herdr" width="22" align="top"> herdr

Runs every agent in a visible pane. Orqadence must be started from a pane inside herdr: the preflight checks that `HERDR_ENV` is `1`, which herdr sets in its panes. Each Ticket gets its own herdr tab with one pane per Stage.

```bash
curl -fsSL https://herdr.dev/install.sh | sh
```

Homebrew, Nix and manual installs are in herdr's docs at https://herdr.dev/docs/. After installing, run `herdr` to start a session, open a pane and run `orqa` there.

`orqa init` also offers to install **herdr's integration** for `claude` and `codex` (`herdr integration install <app>`). It writes a hook script and registers it in the App's settings so herdr learns each session's id. Without it, `/continue` cannot resume a Stage's session by id and starts that Stage fresh.

### <img src="https://github.com/gastownhall.png?size=44" alt="beads" width="22" align="top"> beads (`bd`)

The issue tracker. The Epic and its Tickets are beads issues; Orqadence reads them with `bd` and closes each Ticket when its PR merges.

```bash
brew install beads                  # macOS or Linux
# or
npm install -g @beads/bd
# or
curl -fsSL https://raw.githubusercontent.com/gastownhall/beads/main/scripts/install.sh | bash
```

Then, once, in the Target repo:

```bash
bd init
```

`orqa init` offers to run `bd init` for you when the repo has no workspace. Beads keeps its data in a local Dolt database; no separate Dolt install is needed.

### <img src="https://github.com/git.png?size=44" alt="git" width="22" align="top"> git

Branches and worktrees. Every Ticket runs in a worktree under `.orqadence-local/worktrees/` on its own branch. The repo needs a remote on GitHub, checked at preflight:

```bash
git remote add origin git@github.com:<owner>/<repo>.git
```

### <img src="https://github.com/cli.png?size=44" alt="GitHub CLI" width="22" align="top"> GitHub CLI (`gh`)

Opens pull requests, polls them for merges every 30 seconds, and reads review comments for `/address`.

```bash
brew install gh          # or see https://cli.github.com for Linux packages
gh auth login
```

Preflight checks `gh auth status`.

### <img src="https://www.google.com/s2/favicons?domain=code.claude.com&sz=64" alt="Claude Code" width="22" align="top"> Claude Code (`claude`)

The default App for Implement, the Debate's Moderator and side A, Fix and Address. Requires a Pro, Max, Team, Enterprise or Console account.

```bash
curl -fsSL https://claude.ai/install.sh | bash     # macOS, Linux, WSL
# or
brew install --cask claude-code
# or
npm install -g @anthropic-ai/claude-code
```

Run `claude` once and follow the browser prompt to log in. Check with `claude --version`.

**Plugin warning**: preflight warns when the `superpowers` Claude Code plugin is enabled, because its SessionStart hook can stall Stages. Disable it in `claude` with `/plugin` while running Orqadence.

### <img src="https://github.com/openai.png?size=44" alt="Codex CLI" width="22" align="top"> Codex CLI (`codex`)

The default App for the Review and the Debate's side B. On codex only Implement, the Review, the Review's fallback and the Debate sides can run; the Moderator, Fix and Address stay on another App.

```bash
npm install -g @openai/codex
# or
brew install --cask codex
```

Run `codex` and pick **Sign in with ChatGPT**, or configure an API key as its docs describe.

## Optional tools

### <img src="https://www.google.com/s2/favicons?domain=typesafe.ai&sz=64" alt="TypeSafe" width="22" align="top"> TypeSafe API key

With a key, a typed model ("the Judgment") approves plans that cover the Ticket, decides what to do with a stuck session, and settles Findings the Debate's two sides still dispute. Without it, Orqadence works the same but asks you instead: every plan and every stuck session becomes a Question in the Shell, and a disputed Finding is skipped and listed on the PR.

Get a key at https://typesafe.ai (docs: https://docs.typesafe.ai). Then either:

- export `TYPESAFE_API_KEY` in the shell that starts `orqa`; it is on without asking; or
- answer yes at `orqa init` and paste the key; it is kept in `.orqadence-local/typesafe-key`, readable only by you; or
- turn it on later on the TypeSafe page of `/config`, which asks for the key.

When on, `init` also installs the `orqa-typesafe-ai` skill into the repo, which the Debate's Moderator uses.

### Other Apps

Any Stage can be moved to another agent CLI on the Apps and Stage pages of `/config`. Each App must be on `PATH` and logged in; the Apps page shows which are installed.

| App | Binary | Install |
|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=code.claude.com&sz=64" alt="" width="22" align="top"> `claude` | `claude` | above |
| <img src="https://github.com/openai.png?size=44" alt="" width="22" align="top"> `codex` | `codex` | above |
| <img src="https://github.com/badlogic.png?size=44" alt="" width="22" align="top"> `pi` | `pi` | `npm install -g @mariozechner/pi-coding-agent` |
| <img src="https://www.google.com/s2/favicons?domain=opencode.ai&sz=64" alt="" width="22" align="top"> `opencode` | `opencode` | `curl -fsSL https://opencode.ai/install \| bash` |
| <img src="https://github.com/github.png?size=44" alt="" width="22" align="top"> `copilot` | `copilot` | `npm install -g @github/copilot` |
| <img src="https://github.com/getcursor.png?size=44" alt="" width="22" align="top"> `cursor` | `cursor-agent` | `curl https://cursor.com/install -fsS \| bash` |

Check each App's own docs for the current install command and login; the table is a starting point.

### <img src="https://www.google.com/s2/favicons?domain=getmoshi.app&sz=64" alt="Moshi" width="22" align="top"> Moshi (On call)

Rings your phone when a Question has waited unanswered. See [[On Call]].

1. Install the Moshi app on your phone: https://getmoshi.app
2. In Moshi, Settings > Notifications, copy the webhook token.
3. Give it to `orqa init` when asked "Ring your phone through Moshi when a Question waits?", or type it on the On call page of `/config`, or set `MOSHI_WEBHOOK_TOKEN` in the environment.
4. On the On call page of `/config`, pick "Send a test push".

To answer from the phone you SSH into the Mac (System Settings > General > Sharing > Remote Login) and attach to herdr. Away from home, put both devices on a <img src="https://github.com/tailscale.png?size=44" alt="Tailscale" width="22" align="top"> [Tailscale](https://tailscale.com) tailnet.

### <img src="https://www.google.com/s2/favicons?domain=pypi.org&sz=64" alt="graphify" width="22" align="top"> graphify (coming)

The planned [[Graphify]] feature keeps a code graph of the Target repo. `orqa init` will offer to install it; by hand:

```bash
uv tool install graphifyy
```

## Skills fetched at `init`

`orqa init` installs a default Delegate skill for each job the Stage skills delegate, pinned by commit and cloned with `git` from these repositories. No action is needed; they are listed so you know where the text comes from.

| Job | Default skill | Source |
|---|---|---|
| test-first | `orqa-tdd` | mattpocock/skills |
| self-review | `orqa-code-review` | mattpocock/skills |
| working-mode | `orqa-ponytail` | DietrichGebert/ponytail |
| prose | `orqa-caveman` | JuliusBrussee/caveman |
| review | none (Codex's own `review-agent` is an option) | |
| audit | `orqa-ponytail-review` | DietrichGebert/ponytail |
| merge-conflicts | `orqa-resolving-merge-conflicts` | mattpocock/skills |

See [[Skills]] for what each job does and how to change the pick.

## Checklist

Run these from a herdr pane inside the Target repo; each should succeed before `orqa init`:

```bash
echo $HERDR_ENV          # 1
bd version
git remote -v            # a GitHub remote
gh auth status
claude --version
codex --version
```
