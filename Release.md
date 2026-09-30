# Release (coming)

> Planned: Epic `harness-ajt`, 5 Tickets. See the [[Roadmap]].

A run can end in a **Release**: once every Ticket is merged, a Stage raises the Target repo's version, adds a changelog entry when the repo keeps one, and opens the version PR. When that PR is merged, a Question asks whether to tag the new version; yes pushes the tag, and either answer ends the run.

## Opting in

Two things:

1. **The switch**: "Turn on releases (the orqa:release label)?" at `orqa init`, yes by default, or the Release page of `/config`. Off, the label is ignored.
2. **The Release label**, `orqa:release`, on the Epic or on any Ticket of a Ticket run:

```bash
bd label add <epic> orqa:release
```

An Epic's run raises the **minor** version; a Ticket run the **patch** version. Unlike a Ticket label it is read on the Epic, not its Tickets, and changes how the run ends, not how a Ticket runs.

## The Stage

`stage-release` is a Shipped skill run on the `release` row (App, model, effort, on the Release page). It finds where the repo keeps its version (a `Cargo.toml`, a `package.json`, a `VERSION` file...), raises it, writes the changelog entry, opens the PR and writes `VERSION: x.y.z` in its result. It belongs to the run, not to a Ticket, and can be resumed and Limited like a Stage. A repo that keeps its version only in tags gets no PR, only the tag Question.

## The end of the run

For a run carrying the label the Epic summary opens only once the Release ends, with a Version line, and the Epic closes naming the version. Under [[Agent Merge]] the version PR carries `orqa:no-review`, merges on green and is tagged without the Question.

The [[Brainstorm]]'s Epic-writing session asks which of its Epics carry `orqa:release` when releases are on.
