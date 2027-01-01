# Pin actions by SHA and add Dependabot

Issue: #8. Part of the roadmap epic #3.

## Intent

A tag such as `actions/checkout@v7` can be moved to other code, and the
release workflow runs actions in jobs that hold a write token. Every action is
pinned to a commit, and Dependabot keeps the pins from going stale.

## Goals

1. No workflow references an action by tag or branch.
2. Dependabot opens update pull requests for actions and Go modules whose
   titles meet the commit rules without editing.

## Non-goals

- Upgrading any action in this change. The pins are the commits the `v7` tags
  point at today, so CI runs the same code as before.
- Docker base images and the tool versions in the `Makefile`.
- Merging Dependabot pull requests automatically.

## Verified facts

Checked on 2027-01-01.

- `actions/checkout` `v7` and `v7.0.1` are commit
  `3d3c42e5aac5ba805825da76410c181273ba90b1`; `actions/setup-go` `v7` and
  `v7.1.0` are commit `d8cbb8045d7f43706b9177cceb36c1f91a6644d5`.
- The repository allows only rebase merges, so Dependabot's own commit subject
  is what lands on `main`.
- In dependabot-core, an explicit prefix is used as given and gets a colon
  when it ends in a letter. Without one, the style is guessed from recent
  commits. The word after the prefix is lower case when the recent
  conventional commits use lower case.
- `googleapis/release-please-action` is pinned at v5.0.0 and v5.0.4 is out, so
  Dependabot has an update to open once the config is on `main`.

## Approaches

**A. `prefix: build`, one pull request per update (chosen).** Titles read
`build: bump <name> from <old> to <new>`, and each update is one atomic commit.

**B. The same with `include: scope`.** Gives `build(deps): ...`. Dropped: the
scope says nothing "bump" does not, and uses six of the 72 characters.

**C. Grouped updates.** Fewer pull requests, but the title no longer says what
changed and one bad update blocks the rest. Three actions and one direct
module do not need it.

## Checking it

Before merge: a search for any `uses:` without a 40-character SHA and version
comment finds nothing, `make lint` passes, and CI passes on the pinned actions.

After merge: Dependabot reads its config only from the default branch, so a
real title can be seen only then. Merging closes #8 first, so the title of the
first Dependabot pull request is recorded as a comment on #8, and the issue is
reopened if it breaks the commit rules.
