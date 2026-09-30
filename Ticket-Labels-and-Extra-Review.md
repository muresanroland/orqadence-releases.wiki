# Ticket Labels and Extra Review (coming)

> In progress: Epic `harness-brd`, 17 Tickets. See the [[Roadmap]].

A **Ticket label** is a bd label `orqa:<name>` the Target repo has configured. It changes how its Ticket runs: the skills and guidance the Stages that write its code get, the App, model or effort of any Stage, the template its PR is written from, and possibly an **Extra review**.

Only labels starting `orqa:` count, and only the Ticket's own, never its Epic's. Every other bd label (triage labels, your own) is ignored.

## Two kinds

- An **Area label** names the one type of work a Ticket does. A Ticket carries at most one. Work that spans areas is an Epic with a Ticket per area.
- A **Modifier label** only changes which App, model or effort runs a Stage, and combines with an Area label.

Two Area labels, clashing Modifiers, or an unknown `orqa:` label become a Question before the Ticket goes on, answered by `bd label remove`.

## The shipped set

`orqa init` lists these with their skills, all checked; uncheck the ones the repo will not use. Their skills are installed through the Skill manifest, pinned like the job defaults.

| Label | Kind | Skills | Guidance | Extra review |
|---|---|---|---|---|
| `orqa:fe` | area | anthropics frontend-design | front-end work; the PR carries screenshots of every changed screen | |
| `orqa:be` | area | addyosmani api-and-interface-design | keep the contract explicit | |
| `orqa:db` | area | supabase postgres-best-practices, addyosmani deprecation-and-migration | expand/contract migrations, locks, a rollback path | |
| `orqa:security` | area | addyosmani security-and-hardening | an "Ask First" item goes in the Plan as an Open question | getsentry security-review, every Round, Debate on |
| `orqa:architecture` | area | mattpocock codebase-design, domain-modeling | record decisions as ADRs and terms in `CONTEXT.md` | |
| `orqa:infra` | area | hashicorp terraform style and test, docker build strategies, kubernetes, ci-cd, github-actions-hardening | offline-only: never plan, apply, push or read a secret; anything needing a credential is Manual work | `infra-review`, every Round, Debate off |
| `orqa:codex-review` | modifier | | | pins the Review to codex; a codex limit is waited out with no Question and no fallback |

## What a label configures

In `config.json`, a top-level `labels` object keyed by name:

```json
"labels": {
  "security": {
    "kind": "area",
    "skills": ["orqa-security-and-hardening"],
    "guidance": "An Ask First item goes in the Plan under Open question.",
    "rows": { "implement": { "model": "opus" } },
    "pr_template": "security.md",
    "extra_review": { "skill": "orqa-security-review", "position": "every", "debate": true }
  },
  "codex-review": { "kind": "modifier", "rows": { "review": { "app": "codex" } } }
}
```

Only `kind` is required. A row field set on a label wins over the repo's row; an empty one falls through. The same checks apply (the Debate sides in different families, an App that can run the row).

## The Extra review

A second review an Area label adds, with its own skill, App, model and effort: the Review's instructions with the label's review skill. Position: **every** Round after the Review (the default), the **first** Round only, or **before the PR**, once after the last Round, when the last Fix commits without opening the PR, then the Extra review, its Debate and a final Fix run. With Debate on, its Findings join the Review's in the Debate; off, they go straight to the Fix as items marked "not debated". Like the Review it never changes the code. A Round opened unreviewed skips it too.

A skill can carry a `fetch.sh` run before each Extra review, so `infra-review` can cache providers and modules and validate offline.

## PR templates

`orqa init` writes `.github/pull_request_template.md` (What, Why, Impact, Testing, Ticket) and one per checked Area label in `.github/PULL_REQUEST_TEMPLATE/` with the label's own section: Screenshots, Contract, Schema, Threat note, Structure, Infra. A repo that already has templates is asked whether to build on them. At PR time the Fix Stage gets the resolved template and `orqa-create-pr` fills it, under an "Orqadence run" heading. For `orqa:fe` the last Fix captures every changed screen and the PR carries the screenshots.

## In `/config`

A **Ticket labels** page: the list, add, rename and delete, each label's kind, guidance and skills, its row overrides, its Extra review and its PR template. The preflight checks a label's tools: `orqa:infra`'s block the start when missing, `orqa:fe` warns on an old `gh`.

## Using it

```bash
bd create --parent "$epic" --type=task --title="Login rate limit" --labels orqa:security ...
bd label add <ticket> orqa:codex-review
```

The Ticket's Implement, Fix and Address sessions get the label's skills and guidance, and the Epic's description as context; a security Ticket's Review is followed by the security review each Round.
