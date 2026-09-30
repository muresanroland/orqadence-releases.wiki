# Skills

Every agent session reads its instructions from skills in the Target repo. Orqadence ships some, installs others, and lets you swap the ones that do a job.

## Stage skills

Shipped by Orqadence and installed by `orqa init` into `.orqadence/skills/`, one per Stage plus the PR opener:

| Skill | Stage |
|---|---|
| `orqa-stage-implement` | Implement: plan first, then test-first implementation, self-review, commit |
| `orqa-stage-review` | Review: read-only, Findings with severity |
| `orqa-stage-moderate` | Debate: the Moderator, side A and side B, the audit, the Verdict |
| `orqa-stage-fix` | Fix: apply the fix items, on the last Round open the PR |
| `orqa-stage-address` | Address: review comments and merge conflicts on an open PR |
| `orqa-create-pr` | Run by Fix: find and run the repo's checks, push, open the PR. Never merges |

Once installed they are the repo's: edit them, commit them. A Ticket runs the skills of its base branch, so an edit reaches Tickets once it is merged. Running `orqa init` again asks before touching them: cancel, refresh only the ones not edited since install, or overwrite everything.

Each Stage skill tells the session what to write in its **result file** in the Ticket's run directory. The Orchestrator reads only that file's first line: `STATUS: done`, `STATUS: failed`, `STATUS: question` (with the question and its options), or `STATUS: plan`.

## Delegate skills and jobs

A Stage skill delegates some jobs to a third-party skill, chosen per job by you. The Stage skill still owns the result; with no Delegate skill for a job it follows its own instructions.

| Job | Used by | Default | Alternatives suggested |
|---|---|---|---|
| test-first | Implement | `orqa-tdd` (mattpocock) | `obra/superpowers` test-driven-development, `addyosmani/agent-skills` test-driven-development |
| self-review | Implement | `orqa-code-review` (mattpocock) | `obra/superpowers` requesting-code-review |
| working-mode | Implement | `orqa-ponytail` (DietrichGebert) | `multica-ai` karpathy-guidelines |
| prose | Implement, Fix | `orqa-caveman` (JuliusBrussee) | `caveman-commit` |
| review | Review | none | Codex's built-in `review-agent`, `obra/superpowers` requesting-code-review |
| audit | Debate side A | `orqa-ponytail-review` (DietrichGebert) | |
| merge-conflicts | Address | `orqa-resolving-merge-conflicts` (mattpocock) | `warpdotdev/common-skills` resolve-merge-conflicts |

Pick a job's skill on its Stage's page in `/config`. The choice is saved in `.orqadence/skills.json` (the Skill manifest) and applies at once; a newly installed skill reaches Tickets once its commit is merged on their base.

A job can pick from:

- the skills Orqadence installed;
- the repo's own skills in `.agents/skills` or `.claude/skills`;
- an App's built-in ones;
- your personal skills (`~/.claude/skills`, `~/.agents/skills`, Claude Code plugins'), once you turn them on for yourself on the Skills page of `/config`.

## Installing, updating and removing

On the Skills page of `/config`:

- `a` adds a skill by source, `owner/repo/path/to/skill`, cloned with git and pinned to its commit, installed as `orqa-<name>`;
- `u` updates the skill under the cursor to its source's latest commit, `U` all of them;
- `d` removes one; any job that picked it goes to none.

Every skill Orqadence installs is named `orqa-<name>`, so none shares a name with a skill of the repo's or your own. The preflight warns when a personal skill shadows an installed one on Claude.

## Coming

- [[Brainstorm]] adds six Brainstorm skills: `brainstorm-chart`, `brainstorm-waypoint`, `brainstorm-research`, `brainstorm-epic` and the shared `brainstorm-grilling` and `brainstorm-domain-modeling`.
- [[Manual Work]] adds `manual-work`, loaded by every code-editing Stage.
- [[Ticket Labels and Extra Review]] installs a skill set per Area label, and `infra-review`.
- [[Rebase and Address PR Comments]] splits `orqa-stage-address` into `stage-rebase` and `stage-address-pr-comments`, and ships `address-pr-comments`.
- [[Release]] adds `stage-release`.
