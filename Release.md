# Release

A run can end in a **Release**. Once every Ticket of the run is merged, Orqadence raises the Target repo's version, adds a changelog entry when the repo keeps one, and opens the version pull request. When that PR is merged, a Question asks whether to tag the new version; yes pushes the tag, and either answer ends the run.

The Release is no Stage and runs no session: the Orchestrator does every step itself, by the **Release template**. It has no row on `/config` and no skill. It belongs to the run, not to a Ticket, and runs outside the Pipeline.

## Opting in

Two things:

1. **The switch**, `release_on`: asked by the Setup wizard's Interview, or turned on the Release page of `/config`. Off, the label is ignored.
2. **The Release label**, `orqa:release`, on the Epic, or on any Ticket of a Ticket run:

```bash
bd label add <epic> orqa:release
```

By default an Epic's run raises the **minor** version and a Ticket run the **patch** version. The **Breaking label**, `orqa:breaking`, read where the Release label is, makes it the **major**: X.Y.Z becomes X+1.0.0, whatever the template's bump says. Both labels are read on the Epic, never its Tickets, or on any Ticket of a Ticket run, and are read again when the Release starts, so a label added mid-run counts. On GitHub only the version PR carries them.

When releases are on, the Setup wizard and `/config` keep the GitHub labels `orqa:release` and `orqa:breaking`.

## The Release template

The `release` object of `.orqadence/config.json`. It is the repo's own, never a Personal override, and `/config`'s Release page edits it.

| Field | Holds | Default |
|---|---|---|
| `version_files` | Each file the repo keeps its version in, with the pattern that finds it | detected |
| `lock` | The command that refreshes the lockfile | detected |
| `changelog` | Its `path`, `heading` and `entry` | detected; heading `## [{version}] - {date}`, entry `- {title} ({pr})` |
| `tag` | The tag's form | `v{version}` |
| `bump` | What an Epic run (`epic`) and a Ticket run (`ticket`) raise: `major`, `minor` or `patch` | `minor`, `patch` |

The Setup wizard's Apply detects the template from the repo's files when releases are on:

| Version file | Lock command, when its lockfile exists |
|---|---|
| `Cargo.toml` (`[package]` or `[workspace.package]`) | `cargo update --workspace --offline` for `Cargo.lock` |
| `package.json` | `npm install --package-lock-only`, or `pnpm install --lockfile-only` |
| `pyproject.toml` (`[project]` or `[tool.poetry]`) | `uv lock` for `uv.lock` |
| `VERSION` | none |

The changelog is the first of `CHANGELOG.md`, `CHANGES.md`, `HISTORY.md` or `NEWS.md` at the root or in `docs/`, its heading copied from the file's first versioned heading. Orqadence never creates a changelog.

## The steps

1. The base version is the highest of the version files on origin's default branch and the highest tag of the template's form.
2. It is raised by the run's bump, or to the next major with `orqa:breaking`.
3. In a worktree off origin's default branch, every version file is written, the lock command runs, and the changelog gets a heading dated today with a line per merged Ticket and its PR.
4. The diff is checked, then committed, pushed, and the version PR opened. It is a No-review pull request, labelled `orqa:no-review`.

A repo that keeps its version only in tags gets no PR, only the tag Question.

## Questions

- **Tag the version**: "Tag `<version>` and push it?" once the version PR is merged. Yes fetches, tags and pushes; no ends the run and prints the commands to tag it by hand.
- **The version PR closed unmerged**: run the Release again, or end without a Release.
- **A step that failed**: a lock command that failed, or a change besides the Release's own files. The options are retry or park. Any other failed step parks the Release. A Parked Release stops the run as `/stop-work` does, and the Release is saved for the resumed run.

These Questions have no Ticket to park, so under Away they wait.

## The end of the run

For a run carrying the Release label, the Epic summary opens only once the Release ends, with a Version line.

Under [[Agent Merge]] the version PR merges once its checks are green and is tagged without the Question; only a tag that fails then asks.

When releases are on, the [[Brainstorm]] asks too. Charting that ends in Tickets asks whether the work ends in a Release, and on yes labels every Ticket, and their Epic when there is one, `orqa:release`. The session that writes a Map's Epics asks which of them carry it.
