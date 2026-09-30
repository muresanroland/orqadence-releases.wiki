# Glossary

The vocabulary, from the repo's `CONTEXT.md`. Terms marked *(coming)* belong to planned features on the [[Roadmap]].

**Orqadence**: the installed tool as a whole, the Orchestrator and the Shell.

**Target repo**: the repository whose Epic is being worked on. Orqadence runs from inside it.

**Shell**: the full-terminal screen `orqa` opens. It lists the Epics and Tickets, takes slash commands, runs the Orchestrator in its own process, and shows every event and Question.

**Orchestrator**: the deterministic process that owns Ticket state, pane placement and Stage transitions. Its only judgment calls are bounded, logged Judgments through a typed model; it never composes text.

**Epic**: the beads epic handed to Orqadence. Its child Tickets are the whole scope of one run.

**Ticket**: a beads issue, the unit that moves through the Pipeline. It ends as one pull request and closes only when that PR is merged.

**Ticket run**: a run over Tickets you name instead of an Epic: a queue you add to and take from while it runs.

**Pipeline**: the fixed sequence of Stages every Ticket passes through: Implement, Review, Debate, Fix, then a PR.

**Stage**: one step of the Pipeline, carried out by a fresh agent session in its own pane.

**Round**: one pass of Review, Debate and Fix. Rounds repeat until a Verdict has no fix items or the cap of 3 is reached.

**App**: an agent CLI a Stage can run on (claude, codex, pi, opencode, copilot, cursor), picked per Stage.

**Stage skill**: a skill Orqadence ships holding the instructions for one Stage. Once installed in a Target repo, the installed copy is the one that runs and may be edited there.

**Delegate skill**: a third-party skill a Stage skill runs for one job (test-first, self-review, working-mode, prose, review, audit, merge-conflicts), chosen per job by you.

**Shipped skill**: any skill Orqadence ships and installs for a Target repo. Its name starts with `orqa-`.

**Skill manifest**: the repo's record of the skills Orqadence installed and which is each job's Delegate skill (`.orqadence/skills.json`).

**Stage result**: the recorded outcome of a Stage: its status and, as appropriate, Findings, a Verdict, a PR, a Plan or a question.

**Run directory**: the Ticket's directory under `.orqadence-local/runs/`, holding its Stages' result files, diffs and Debate transcripts.

**Plan**: what an Implement session writes before it may edit: the changes and tests it intends, the decisions it made, and an open question only when it has one.

**Finding**: one claimed problem with a Ticket's changes, raised by the Review or the over-engineering audit, with a severity.

**Moderator**: the neutral session that runs the Debate between side A and side B. It never argues a position of its own.

**Verdict**: the Debate's result: every Finding marked fix or skip, with a severity and the reason. A high Finding is always fix.

**Judgment**: the Orchestrator's answer to a Wake or a Plan, from a typed model (TypeSafe) over the evidence, acted on at or above a confidence floor.

**Wake**: the Orchestrator's request for judgment about a Stage that cannot advance by rule, answered by a Judgment or by you through a Question.

**Nudge**: one canned prompt sent into a woken session, at most once: "write the result" or "carry on".

**Question**: what the Shell puts to you when the Orchestrator cannot act alone. It holds only its Ticket and is never saved.

**Parked**: a Ticket taken out of the Pipeline to wait for you. Other Tickets keep running.

**Away**: what you declare when nobody will answer for a while. A Stage's question then parks its Ticket instead of waiting.

**On call**: what the Shell turns on by itself when a Question has waited five minutes: your phone rings, and you answer in the Shell.

**Limited**: a Ticket held because its Stage's App hit its provider's usage limit.

**Ticket tab**: the herdr tab of one running Ticket, one pane per Stage.

**PR comment**: what a reviewer, human or bot, leaves on a Ticket's open PR. Unlike a Finding, it comes from outside Orqadence.

**Epic summary**: the Shell's read-only page over one run: each Ticket's PR, Rounds and Findings, the Parked Tickets, the cost and time.

**Tools**: the one seam every external command (herdr, bd, gh, git) goes through; tests put a fake behind it.

---

**Ticket label** *(coming)*: a bd label `orqa:<name>` changing how its Ticket runs. An **Area label** names the one type of work; a **Modifier label** only changes an App, model or effort. A **Human-merge label** keeps the PR for a human.

**Extra review** *(coming)*: a second review an Area label adds, with its own skill, after the Review.

**Manual work** *(coming)*: something a session cannot do itself, filed for you as steps, a wizard or a prompt. It asks for an action, not an answer.

**Rebase** *(coming)*: the Stage that brings a conflicting PR back onto the default branch.

**Address PR comments** *(coming)*: the Stage that fixes the approved PR comments and failing checks and answers the rest.

**Agent merge** *(coming)*: the switch that lets the Orchestrator merge a Ticket's PR on a quiet head.

**No-review pull request** *(coming)*: the version PR, or one changing only Markdown and skills, labelled `orqa:no-review`.

**Release** *(coming)*: the Stage that ends a run carrying the **Release label** `orqa:release` by raising the version and opening the version PR.

**Brainstorm** *(coming)*: planning work with you before it is built. An **Idea** is the issue opened for your text; a **Map** is the epic charted from it; a **Waypoint** is one question on the Map, closed by a decision; a **Research Waypoint** is answered by research alone, in the background. The **Brainstorm summary** is the page at the end.

**Docs pass** *(coming)*: graphify's LLM pass over the repo's docs, run on a new major or minor tag when you say yes.
