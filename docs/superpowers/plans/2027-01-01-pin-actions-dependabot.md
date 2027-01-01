# Pin Actions and Dependabot Implementation Plan

**Goal:** Every workflow action is pinned to a commit, and Dependabot keeps the
pins and Go modules current with titles that meet the commit rules.

**Spec:** `docs/superpowers/specs/2027-01-01-pin-actions-dependabot-design.md`

**Context:** Branch `ci/8-pin-actions`, cut from `main`. Issue #8.

## Task 1: pin the actions

Files: `.github/workflows/ci.yml`, `.github/workflows/release.yml`

- [ ] Run the check and see it list the 12 tag references:
  `grep -rnE '^\s*(-\s+)?uses:' .github/workflows | grep -vE '@[0-9a-f]{40} # v[0-9]+\.[0-9]+\.[0-9]+$'`
- [ ] Replace each `@v7` with the SHA and version comment from the spec.
- [ ] Run the check again and see no output; run `make lint`.

## Task 2: add Dependabot

Files: `.github/dependabot.yml`, `README.md`

- [ ] Weekly `github-actions` and `gomod` entries, each with
  `commit-message.prefix: build`.
- [ ] Validate the file against the published Dependabot schema.
- [ ] Describe the updates in the README.

## Task 3: after merge

- [ ] Check the first Dependabot pull request title against the commit rules
  and record it on #8.
