# Ticket Labels and Extra Review

A **Ticket label** is a bd label `orqa:<name>` the Target repo has configured. It changes how its Ticket runs: the skills and guidance the Stages that write its code get, the App, model or effort of any Stage, the template its pull request is written from, and possibly an **Extra review**.

Only labels starting `orqa:` count, and only the Ticket's own, never its Epic's. Every other bd label (triage labels, your own) is ignored. The Ticket's PR carries the same labels on GitHub, where the Setup wizard and `/config` keep them.

## Two kinds

- An **Area label** names the one type of work a Ticket does. A Ticket carries at most one. Work that spans areas is an Epic with a Ticket per area, the Epic's description saying what each side expects of the other.
- A **Modifier label** only changes which App, model or effort runs a Stage, and combines with an Area label.

Labels that clash are a Question before a Stage starts: two Area labels, two Modifiers setting the same row field, or an `orqa:` label with no entry in config.json (a typo). The options are the labels to keep one of, or the one to remove, and **park**. The answer removes the labels not kept in bd.

## The shipped set

The Setup wizard's Interview picks the labels the repo will use from the Catalog compiled into `orqa`, and its Review step lets you toggle them. Apply writes their entries into config.json, never overwriting one already there, installs their skills through the Skill manifest, writes their PR templates and keeps their GitHub labels.

| Label | Kind | Skills | Extra review | Human merge |
|---|---|---|---|---|
| `orqa:frontend` | area | frontend-design | `orqa-frontend-review`, debated: the Web Interface Guidelines' rules over the changed markup, components and styles | |
| `orqa:backend` | area | api-and-interface-design | `orqa-contract-review`, debated: a breaking or additive verdict per changed endpoint, oasdiff on an OpenAPI spec | |
| `orqa:database` | area | supabase-postgres-best-practices, deprecation-and-migration | `orqa-db-review`, debated: squawk on the migrations plus schema and expand/contract review | yes |
| `orqa:security` | area | security-and-hardening | `orqa-security-review`, debated | yes |
| `orqa:architecture` | area | codebase-design, domain-modeling | | |
| `orqa:infra` | area | terraform style guide and test, docker build strategies and `orqa-kubernetes` (the ones the repo uses), ci-cd-and-automation, github-actions-hardening | `orqa-infra-review`, not debated: offline checks only | yes |
| `orqa:codex-review` | modifier | | pins the Review to codex; a codex limit is waited out with no Question and no fallback | |

Each Area label also carries one line of guidance for the Stages: before and after screenshots for frontend, an explicit contract for backend, expand/contract migrations with a rollback path for database, an "Ask First" item in the Plan as an Open question for security, ADRs and `CONTEXT.md` terms for architecture, and offline-only validation for infra, where anything needing a credential is [[Manual Work]].

Two built-in Modifiers need no entry:

- `orqa:human-merge`: the Orchestrator never merges this Ticket's PR, even under [[Agent Merge]]. A label configured `human_merge`, as database, security and infra ship, does the same for all its Tickets.
- `orqa:no-review`: the Ticket's Review, Extra review and Debate are skipped; Implement is followed by a Fix that opens the PR, which is a No-review pull request the review bots skip. It is independent of a Human-merge label.

## What a label configures

In config.json, a top-level `labels` object keyed by the name after `orqa:`:

```json
"labels": {
  "security": {
    "kind": "area",
    "skills": ["orqa-security-and-hardening"],
    "guidance": "An Ask First item goes in the Plan under Open question.",
    "rows": { "implement": { "model": "opus" } },
    "pr_template": "security.md",
    "extra_review": { "skill": "orqa-security-review", "position": "every", "debate": true },
    "human_merge": true
  },
  "codex-review": { "kind": "modifier", "rows": { "review": { "app": "codex" } } }
}
```

Only `kind` is required. A row field set on a label wins over the repo's row and over a Personal override; an empty one falls through. The same checks apply as in `/config`: the Debate sides in different families, an App that can run the row. The rows that run outside a Ticket (the Docs pass and the Brainstorm's) take no label override.

The Implement, Fix, Rebase and Address PR comments sessions load the label's skills and follow its guidance, with the Epic's description as context.

## The Extra review

A second review an Area label adds, with its own skill, App, model and effort: the Review's instructions with the label's review skill. Its row is the Review's, each field the Extra review sets going over it. `position` says when it runs:

- `every`: after the Review in every Round (the default);
- `first`: the first Round only;
- `before_pr`: once after the last Round. The last Fix commits without opening the PR, then the Extra review, its Debate and a final Fix run.

With `debate` on, its Findings join the Review's in the Debate; off, they go straight to the Fix as items marked not debated. Like the Review it never changes the code, and a Round opened unreviewed skips it too.

A review skill can carry a `fetch.sh`, as `orqa-infra-review` does, run with network before each fresh Extra review session to cache providers and modules so the review validates offline. Its cache is `.orqadence-local/cache/<label>/`, shared by every worktree, and TICKETS shows the Ticket as fetching while it runs. A `fetch.sh` that fails is a Question: retry, run without it, or park. Under Away the Ticket parks.

## PR templates

The Setup wizard writes `.github/pull_request_template.md` (What, Why, Impact, Merge Danger, Testing, Ticket), small and without visuals, and for each Area label a template in `.github/PULL_REQUEST_TEMPLATE/` with the label's own section: Screenshots, Contract, Schema, Threat note, Structure or Infra. It also writes `.github/PULL_REQUEST_TEMPLATE/visual.md`, the default plus Summary and Evidence, which GitHub offers by `?template=visual.md` for a structural PR you open by hand. A repo's existing default template is kept and the label templates build on it; nothing existing is overwritten.

At PR time the Fix Stage gets the Ticket's template and `orqa-create-pr` fills it. When the diff is structural, `orqa-create-pr` adds Summary and Evidence on top of any template. For `orqa:frontend` the last Fix captures every changed screen before (the app started at the merge base) and after, and attaches both; a new screen has an after only. Attaching needs gh 2.99 or newer.

## The preflight

A missing Extra review tool or label skill blocks the run; gh older than 2.99 with `orqa:frontend` configured only warns. The tools are in [[Requirements and Dependencies]], the messages in [[Troubleshooting]].

## In `/config`

The **Labels** page lists the labels: add, rename and delete one, and set its kind, guidance, skills, row overrides, Extra review and PR template. Adding or renaming a label, or turning one from Area to Modifier, also keeps its GitHub label. Labels are never Personal overrides: they change the text a Stage runs, so they stay committed. See [[Configuration]].

## Using it

```bash
bd create --parent "$epic" --type=task --title="Login rate limit" --labels orqa:security ...
bd label add <ticket> orqa:codex-review
```
