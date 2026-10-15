# Glossary

The vocabulary, from the repo's `CONTEXT.md`.

## Orqadence and its parts

**Orqadence**: the installed tool as a whole, the Orchestrator and the Shell.

**Target repo**: the repository whose Epic is being worked on. Orqadence runs from inside it.

**Shell**: the full-terminal screen `orqa` opens. It lists the Epics and Tickets, takes slash commands, runs the Orchestrator in its own process, and shows every event and Question.

**Orchestrator**: the deterministic process that owns Ticket state, pane placement and Stage transitions. Its only judgment calls are bounded, logged Judgments through a typed model; it never composes text.

**App**: an agent CLI a Stage can run on (claude, codex, pi, opencode, copilot, cursor), picked per Stage.

**Tools**: the one seam every external command (herdr, bd, gh, git) goes through; tests put a fake behind it.

**Tool client**: the typed functions Orqadence calls one external tool through, over Tools: they build its commands and read its replies.

## Setting up

**Setup wizard**: what `orqa` opens in a folder not set up, and what `orqa init` re-runs in a Target repo that is. Its skills, Ticket labels and Extra reviews come only from the Catalog. Re-run, it proposes additions and removals and lands its changes as a Settings pull request.

**Catalog**: the vetted list compiled into Orqadence that the Setup wizard picks from: the tools and their install commands per OS, the skills per kind of work and cloud provider, and the Ticket labels with their guidance and Extra review.

**Interview**: the Setup wizard's App session that asks about the stack and Orqadence's switches and writes the setup's picks. A skill, label or Extra review it names outside the Catalog is rejected.

**Settings pull request**: the No-review pull request the Shell opens to commit what a `/config` save wrote to the Target repo, what a re-run of the Setup wizard changed, or the Shipped skill update you answered. It holds only those settings, put onto the default branch as it stands. One is open at a time; a later one waits for it. Under Agent merge the Shell merges it.

**Personal override**: one setting of the repo's `config.json` that one person keeps for themselves, in `.orqadence-local/config.json`. It covers only what does not change the text a Stage runs: a Stage's App, model and effort, always the three together (on Implement its plan model too), and the run's caps and switches. Never a skill, a Delegate pick, a label or a secret. A Ticket's label still goes over it.

## Skills

**Stage skill**: a skill Orqadence ships holding the instructions for one Stage. Once installed in a Target repo, the installed copy is the one that runs and may be edited there.

**Brainstorm skill**: a skill Orqadence ships holding the instructions for one kind of Brainstorm session, such as charting a Map or answering a Research Waypoint. A Target repo changes a Brainstorm by editing the installed copy.

**Delegate skill**: a skill a Stage skill or Brainstorm skill runs for one job (test-first, self-review, working-mode, prose, review, audit, merge-conflicts, pr-comments), chosen per job by you. The skill that runs it still owns its result.

**Shipped skill**: any skill Orqadence ships and installs for a Target repo: the Stage skills, the Brainstorm skills, `orqa-create-pr`, the Extra review skills and the rest. Its name starts with `orqa-`. A newer one a release ships is offered in the Shell, written or kept.

**Skill manifest**: the repo's record of the skills Orqadence installed and which is each job's Delegate skill (`.orqadence/skills.json`), committed beside the skill files.

## Runs and Tickets

**Epic**: the beads epic handed to Orqadence. Its child Tickets are the whole scope of one run.

**Ticket**: a beads issue, the unit that moves through the Pipeline. It ends as one pull request and closes only when that PR is merged.

**Ticket run**: a run over Tickets you name instead of an Epic: a queue you add to and take from while it runs. It ends once every Ticket in it is merged, after its Release when it carries the Release label.

**Saved run**: an Epic run or a Ticket run stopped before it ended, kept so it can go on later where it left off, each Ticket at its Stage. A Ticket belongs to one run at a time: whichever run takes it up takes it out of the Saved run that held it.

**Phase**: where a Ticket is in its run: queued, in its Pipeline at a Stage, its PR open, back at its Rebase or Address PR comments, Parked, or merged. A Parked Ticket's Phase says where it was parked from, which is where unparking takes it back.

**Pipeline**: the fixed sequence of Stages every Ticket passes through: Implement, Review, Debate, Fix, then a PR, plus an Extra review when its Area label carries one, and the Quality Stage before the PR when it is on.

**Stage**: one step of the Pipeline, carried out by a fresh agent session in its own pane.

**Round**: one pass of Review, Debate and Fix, with any Extra review beside the Review. With no Findings to argue the Debate does not run. Rounds repeat until a Verdict has no fix items or the cap of 3 is reached.

**Ticket tab**: the herdr tab of one running Ticket, one pane per Stage.

**Run directory**: the Ticket's directory under `.orqadence-local/runs/`, holding its Stages' result files, diffs and Debate transcripts.

**Stage result**: the recorded outcome of a Stage: its status and, as appropriate, Findings, a Verdict, a PR, a Plan or a question.

## Ticket labels

**Ticket label**: a bd label `orqa:<name>` the Target repo has configured, changing how its Ticket runs: the skills and guidance of the Stages that write its code, the App, model or effort of any Stage, its PR template, and possibly an Extra review. A Ticket carries at most one Area label and any number of Modifier labels.

**Area label**: the Ticket label naming the one type of work a Ticket does, such as frontend, backend, database, security, architecture or infra.

**Modifier label**: a Ticket label that only changes which App, model or effort runs a Stage, such as `orqa:codex-review`.

**Human-merge label**: a Ticket label configured `human_merge`, as security, database and infra ship, or the built-in `orqa:human-merge` on one Ticket. The Orchestrator never merges that Ticket's PR, even under Agent merge.

**No-review label**: the built-in Modifier `orqa:no-review`. The Ticket's Review, Extra review and Debate are skipped: Implement, then a Fix that opens a No-review pull request.

**Extra review**: a second review an Area label adds, with its own skill, App, model and effort. It runs after the Review in every Round, in the first Round only, or once before the PR, and its Findings join the Debate or go straight to the Fix.

## Reviewing

**Finding**: one claimed problem with a Ticket's changes, raised by the Review, an Extra review or the over-engineering audit, with a severity.

**Moderator**: the neutral session that runs the Debate between side A and side B. It never argues a position of its own.

**Verdict**: the Debate's result: every Finding marked fix or skip, with a severity and the reason. A high Finding is always fix.

**Plan**: what an Implement session writes before it may edit: the changes and tests it intends, the decisions it made, and an open question only when it has one.

## Pull requests

**PR comment**: what a reviewer, human or bot, leaves on a Ticket's open PR. Unlike a Finding, it comes from outside Orqadence.

**Rebase**: the Stage that brings a Ticket's open PR back onto the default branch when it conflicts, keeping both sides' intent or asking you. It runs outside the Pipeline, by itself or on your command.

**Address PR comments**: the Stage that fixes the PR comments and failing checks you approved on a Ticket's open PR, answers the rest, and pushes to the same PR. It runs outside the Pipeline.

**Agent merge**: the repo's switch, off by default and only with Address PR comments opened by themselves, that lets the Orchestrator merge a Ticket's PR on a quiet head: checks green, the review bots done, every PR comment fixed or answered. Never for a Human-merge label.

**No-review pull request**: the Release's version PR, a Settings pull request, a Brainstorm's docs pull request, a PR whose Ticket carries `orqa:no-review`, or one whose every changed file is Markdown or a skill. It carries `orqa:no-review`, which the review bots skip.

## Release

**Release**: the step that ends a run carrying the Release label, once every Ticket is merged. It is no Stage and runs no session: the Orchestrator raises the version by the Release template, runs the lock command, adds a changelog entry and opens the version PR. When that is merged, a Question asks whether to tag the new version.

**Release label**: `orqa:release`, on an Epic or on any Ticket of a Ticket run, asking that the run end in a Release when releases are on.

**Breaking label**: `orqa:breaking`, read where the Release label is: the Release raises the major version, whatever the template's bump says.

**Release template**: the `release` object of `.orqadence/config.json`: the version files and their patterns, the lock command, the changelog's path, heading and entry, the tag's form and what each kind of run raises. Never a Personal override.

## Brainstorm

**Brainstorm**: planning work with you before it is built. One session turns your idea into Tickets, or into a Map when the work is big; the Map's Waypoints then get a session each.

**Idea**: the beads issue a Brainstorm opens for your idea when charting starts. It closes once charting ends, naming the Map or Tickets that came out.

**Map**: the beads epic a Brainstorm charts: where the work is headed, the decisions made so far, and the Waypoints still open.

**Waypoint**: one question on a Map, closed by the decision recorded on it rather than by a PR. It never enters the Pipeline.

**Research Waypoint**: a Waypoint answered by research alone, in its own session in the background.

**Brainstorm summary**: the Shell's page at the end of a Brainstorm: each Epic in build order with its Tickets and labels, then the Manual work not yet done.

## While a run goes

**Judgment**: the Orchestrator's answer to a Wake, a Plan, or, under Agent merge while you are Away, a merge with PR comments still open, from a typed model (TypeSafe) over the evidence, acted on at or above a confidence floor.

**Wake**: the Orchestrator's request for judgment about a Stage that cannot advance by rule, answered by a Judgment or by you through a Question.

**Nudge**: one canned prompt sent into a woken session, at most once: "write the result" or "carry on".

**Question**: what the Shell puts to you when the Orchestrator cannot act alone. It holds only its Ticket and is never saved.

**Parked**: a Ticket taken out of the Pipeline to wait for you. Other Tickets keep running. `/unpark-ticket` takes it back to where it was parked from.

**Manual work**: something a session needs done that it cannot do itself, above all anything needing a credential, filed for you as steps, a wizard or a prompt. It asks for an action, not an answer.

**Away**: what you declare when nobody will answer for a while. A Stage's question then parks its Ticket instead of waiting.

**On call**: what the Shell turns on by itself when a Question has waited five minutes: your phone rings, and you answer in the Shell.

**Limited**: a Ticket held because its Stage's App hit its provider's usage limit.

**Epic summary**: the Shell's read-only page over one run: each Ticket's PR, Rounds and Findings, the Parked Tickets, the Manual work not yet done, the cost and time.

**Docs pass**: graphify's LLM pass over the repo's docs and images, run on a new major or minor tag when you say yes.
