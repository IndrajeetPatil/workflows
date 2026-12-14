# Using reusable workflows

This page documents how the owner's repositories call these workflows. They are
not a public template: calls from other accounts' repositories fail at the owner
guard.

External actions are pinned to full commit SHAs, with the release versions in
inline comments. The machine-generated [workflow dependency lockfile](../.github/workflows/actions.lock)
also records the verified commit and source repository identity for direct and
transitive action dependencies. The workflows default to read-only token
access, disable persisted checkout credentials except for the one intentional
push job, and bound every job with a timeout. Write credentials are isolated
in deployment and release jobs rather than exposed while repository code and
dependencies are built or tested.

The repository's only standalone workflows are
[`security.yml`](../.github/workflows/security.yml) and
[`prek.yml`](../.github/workflows/prek.yml). Both run on pull requests to
`main`. `security.yml` scans the complete Git history with Gitleaks and audits
every workflow with zizmor in pedantic mode so future changes cannot silently
weaken these controls. `prek.yml` runs the repository's own
[prek](https://prek.j178.dev/) hooks: actionlint, zizmor, Gitleaks, spelling,
Markdown lint, actions.lock verification, and file hygiene checks. It is also
the reusable prek workflow for every non-template repository; web apps whose
hooks need their locked dependencies call `prek-web-app.yml` instead.

![Security by design: every job starts with the owner guard; actions are SHA-pinned, tokens are read-only by default, checkout credentials are disabled, untrusted inputs are validated, jobs have finite timeouts, and write credentials are isolated to release work. The separate pull-request security gate runs Gitleaks across full history and zizmor in pedantic mode.](figures/security-design.webp)

## Account restriction

Every job begins with a guard that fails when `github.repository_owner` is not
`IndrajeetPatil`, before checking out or executing caller code. Diagnostic steps
that run after failure also require that owner. This restricts the caller
repository's owner; it does not require the PR author or triggering actor to be
the account owner. Because the workflows are public, another account can invoke
them, but its jobs fail at the guard before package or deployment work runs.

## Call a workflow

A repository owned by `IndrajeetPatil` references a reusable workflow like
this:

```yaml
on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  check-formatting:
    uses: IndrajeetPatil/workflows/.github/workflows/check-formatting.yaml@<commit-sha> # v1.0.0
```

For workflows with inputs:

```yaml
jobs:
  R-CMD-check:
    uses: IndrajeetPatil/workflows/.github/workflows/R-CMD-check.yaml@<commit-sha> # v1.0.0
    with:
      hard: true
```

Name each caller workflow file, job ID, and `name:` to match the reusable
workflow it calls (except multi-caller variants such as
`R-CMD-check-hard.yaml`). When a caller workflow defines a top-level
`concurrency.group` for a reusable workflow that also defines one (such as
`e2e.yaml`, `frontend-qa.yaml`, `lighthouse.yaml`, `prek.yml`, or
`prek-web-app.yml`), keep the caller's group name distinct (for example,
`<name>-caller-${{ github.ref }}`) so the called workflow does not cancel its
caller.

Pin every reusable workflow call to the full commit SHA of its latest tagged
GitHub release, with the release tag in an inline comment (`# vX.Y.Z`). Never
use `@main` or another mutable branch or tag reference; every action and
workflow reference must be SHA-pinned with no exceptions.

Resolve the latest release commit SHA via the GitHub CLI:

```bash
tag=$(gh release view --repo IndrajeetPatil/workflows --json tagName --jq .tagName)
gh api "repos/IndrajeetPatil/workflows/commits/${tag}" --jq .sha
```

Callers that run zizmor should enforce full-SHA pinning across every action and
reusable workflow:

```yaml
# .github/zizmor.yml
rules:
  unpinned-uses:
    config:
      policies:
        "*": hash-pin
```

Callers must also grant only the permissions required by the selected
workflow. GitHub can maintain or reduce permissions through a reusable-workflow
chain, but a called workflow cannot elevate scopes that its caller did not
grant.

A reusable workflow runs under the **caller's** Actions policy. A caller that
allows only selected actions must allow `IndrajeetPatil/*`, the actions in the
selected workflow's direct and transitive dependency graph, and GitHub-owned
actions. The generated [`actions.lock`](../.github/workflows/actions.lock) is
the complete dependency inventory. Direct third-party action publishers
currently include `astral-sh/setup-uv`, `CodSpeedHQ/action`,
`codecov/codecov-action`, `crate-ci/typos`,
`JamesIves/github-pages-deploy-action`, `j178/prek-action`,
`lycheeverse/lychee-action`, `posit-dev/setup-air`,
`quarto-dev/quarto-actions`, `r-lib/actions`, and `voidzero-dev/setup-vp`.

Avoid `secrets: inherit` when a workflow needs only one named secret. Pass that
secret explicitly so unrelated repository or organisation secrets are not made
available to the called workflow.
