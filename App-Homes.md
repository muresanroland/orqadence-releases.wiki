# App Homes (coming)

> Planned: Epic `harness-07p`, 4 Tickets. See the [[Roadmap]].

Today every Stage session loads your global agent setup: `~/.claude/CLAUDE.md`, your user skills, enabled plugins and their hooks, global MCP servers, and codex's `~/.codex` config. A session should see only the Target repo plus what Orqadence curates for it, and never read or write your global config.

## The plan

- Each App gets an **App home**, a config directory of its own at `~/.harness/apps/<app>`, shared by every Target repo and set up by the Setup wizard. One login per App, once: `claude` and `codex` each keep their own auth in that home (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`).
- Only the Skill manifest's skills load. `~/.agents/skills`, which codex, pi, copilot and cursor read whatever their config dir, is switched off skill by skill wherever the App has a switch; `/config` says which Apps still leak.
- Plugins are picked per Stage in `/config` and loaded with `--plugin-dir`; a Delegate skill picked from a plugin ticks its plugin on that job's Stage.
- Global MCP servers drop out; the repo's `.mcp.json` still loads.

Sessions saved in the global home before the switch resume fresh. opencode and cursor cannot be isolated this way and are noted as such.

The first Ticket is a spike: a claude and a codex session started unattended in a fresh App home.
