# Skills

Every agent session reads its instructions from skills in the Target repo. Orqadence ships some, installs others, and lets you swap the ones that do a job.

## Stage skills

Shipped by Orqadence and installed by the Setup wizard into `.orqadence/skills/`, one per Stage plus the PR opener:

| Skill | Stage |
|---|---|
| `orqa-stage-implement` | Implement: plan first, then test-first implementation, self-review, commit |
| `orqa-stage-review` | Review, and an Extra review: read-only, Findings with a severity |
| `orqa-stage-moderate` | Debate: the Moderator, side A and side B, the over-engineering audit, the Verdict |
| `orqa-stage-fix` | Fix: apply the fix items; on the last Round, open the PR |
| `orqa-stage-quality` | Quality: judge the Ticket's diff for simplicity, fix and commit its presumptive blockers before the PR |
| `orqa-stage-rebase` | Rebase: bring a conflicting PR back onto the default branch |
| `orqa-stage-address-pr-comments` | Address PR comments: fix the approved PR comments and failing checks, answer the rest |
| `orqa-create-pr` | Run by Fix: find and run the repo's checks, push, open the PR. Never merges |

Each Stage skill tells the session what to write in its **result file** in the Ticket's Run directory. The Orchestrator reads only its first line: `STATUS: done`, `STATUS: failed`, `STATUS: question` (with the question and its options), `STATUS: plan`, or `STATUS: manual` (with the folder of the [[Manual Work]] it waits on).

## Other Shipped skills

| Skill | What it is for |
|---|---|
| `orqa-frontend-review` | `orqa:frontend`'s Extra review: the changed screens against the Web Interface Guidelines |
| `orqa-contract-review` | `orqa:backend`'s Extra review: a breaking or additive verdict per changed endpoint, with oasdiff on an OpenAPI spec |
| `orqa-db-review` | `orqa:database`'s Extra review: squawk on the migrations, schema design, expand/contract |
| `orqa-security-review` | `orqa:security`'s Extra review |
| `orqa-infra-review` | `orqa:infra`'s Extra review: offline checks only |
| `orqa-kubernetes` | One of `orqa:infra`'s skills, for Kubernetes work |
| `orqa-address-pr-comments` | The pr-comments job's default Delegate skill |
| `orqa-resolving-merge-conflicts` | The merge-conflicts job's default Delegate skill |
| `orqa-quality-review` | The quality job's default Delegate skill: the Quality Stage's standards |
| `orqa-manual-work` | How a session files [[Manual Work]] instead of doing it |
| `orqa-code-graph` | How Implement finds its way through the worktree's code graph, when [[Graphify]] is on |
| `orqa-brainstorm-chart` | [[Brainstorm]]: charts an Idea into Tickets or a Map |
| `orqa-brainstorm-waypoint` | Works one Waypoint with you: grilling, a prototype or a task |
| `orqa-brainstorm-prototype` | Builds a prototype Waypoint's prototype, with `LOGIC.md` and `UI.md` (per platform) beside it, and its `run-prototype.sh` |
| `orqa-brainstorm-research` | Answers a Research Waypoint alone |
| `orqa-brainstorm-epic` | Writes a Map's build Epics and opens the docs pull request |
| `orqa-brainstorm-grilling`, `orqa-brainstorm-domain-modeling` | Loaded by every Brainstorm skill |
| `orqa-setup` | The Setup wizard's Interview |

`orqa-security-review` and `orqa-kubernetes` are installed when their label is picked. Several are adapted from other projects, and each carries that project's LICENSE beside it.

## Your copies

Once installed, the Shipped skills are the repo's: edit them and commit them. A Ticket runs the skills of its base branch, so an edit reaches Tickets once it is merged.

When a new release ships newer ones, the Shell offers each in a modal. A skill you left unedited starts checked. An edited one starts unchecked, and leaving it unchecked keeps it for the whole team; only `orqa init --force` writes a kept skill. The choice goes out as a Settings pull request. See [[Setting Up a Target Repo]].

A skill Orqadence has stopped shipping is removed by the Setup wizard. `orqa-stage-release` is retired: the [[Release]] runs no session.

## Delegate skills and jobs

A Stage skill or Brainstorm skill delegates some jobs to a skill chosen per job by you. The skill that runs the job still owns its result; with no Delegate skill for a job it follows its own instructions.

| Job | Used by | Default | Alternatives suggested |
|---|---|---|---|
| test-first | Implement | `orqa-tdd` (mattpocock) | obra/superpowers and addyosmani/agent-skills test-driven-development |
| self-review | Implement | `orqa-code-review` (mattpocock) | obra/superpowers requesting-code-review |
| working-mode | Implement, a Waypoint's prototype | `orqa-ponytail` (DietrichGebert) | multica-ai karpathy-guidelines |
| prose | Implement, the Brainstorm skills | `orqa-caveman` (JuliusBrussee) | caveman-commit |
| review | Review | none | Codex's built-in `review-agent`, obra/superpowers requesting-code-review |
| audit | Debate side A | `orqa-ponytail-review` (DietrichGebert) | |
| merge-conflicts | Rebase | `orqa-resolving-merge-conflicts` (shipped) | warpdotdev/common-skills resolve-merge-conflicts |
| pr-comments | Address PR comments | `orqa-address-pr-comments` (shipped) | |
| quality | Quality | `orqa-quality-review` (shipped) | DietrichGebert ponytail-review |

The Brainstorm's own jobs, grilling, domain modeling, research and prototyping, never take a Delegate skill.

Pick a job's skill on its Stage's page in `/config`. The choice is saved in `.orqadence/skills.json`, the Skill manifest; a newly installed skill reaches Tickets once its commit is merged on their base.

A job can pick from:

- the skills Orqadence installed;
- the repo's own skills in `.agents/skills` or `.claude/skills`;
- an App's built-in ones;
- your personal skills (`~/.claude/skills`, `~/.agents/skills`, Claude Code plugins'), once you turn them on for yourself on the Skills page of `/config`.

## Label skills

A Ticket label gives the Stages that write its code skills of its own, installed through the Skill manifest from the Catalog and pinned by commit:

| Label | Skills |
|---|---|
| `orqa:frontend` | `orqa-frontend-design` (anthropics) |
| `orqa:backend` | `orqa-api-and-interface-design` (addyosmani) |
| `orqa:database` | `orqa-supabase-postgres-best-practices` (supabase), `orqa-deprecation-and-migration` (addyosmani) |
| `orqa:security` | `orqa-security-and-hardening` (addyosmani) |
| `orqa:architecture` | `orqa-codebase-design`, `orqa-domain-modeling` (mattpocock) |
| `orqa:infra` | `orqa-ci-cd-and-automation` (addyosmani), `orqa-github-actions-hardening` (github), and, where the repo uses them, `orqa-terraform-style-guide`, `orqa-terraform-test` (hashicorp), `orqa-docker-build-strategies` (docker), `orqa-kubernetes` (shipped) |

The Catalog also holds skills per cloud provider (AWS, Azure, Vercel, Netlify, Cloudflare, Render, Pulumi), which the Setup wizard picks where the repo uses them. It installs nothing outside the Catalog. See [[Ticket Labels and Extra Review]].

## Installing, updating and removing

On the Skills page of `/config`:

- `a` adds a skill by source, `owner/repo/path/to/skill`, cloned with git and pinned to its commit, installed as `orqa-<name>`;
- `u` updates the skill under the cursor to its source's latest commit, `U` all of them;
- `d` removes one; any job that picked it goes to none.

Every skill Orqadence installs is named `orqa-<name>`, so none shares a name with a skill of the repo's or your own. A personal skill that shadows an installed one on Claude is a Question when a Ticket starts.
