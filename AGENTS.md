# Repository guidelines

This repository contains reusable GitHub Actions workflows for repositories
owned by `IndrajeetPatil`.

## Scope

- Callers pin every reusable workflow call to the full commit SHA of a tagged
  GitHub release (`#<space>vX.Y.Z`), with no `@main` or other unpinned
  exceptions. Every merge to `main` that changes workflows (or other
  non-documentation files) must be followed by a new GitHub release so callers
  can adopt updates deliberately; do not create a new release when all commits
  on `main` ahead of the latest release are documentation-only. A ruleset
  requires a pull request with passing Gitleaks, zizmor, and prek checks.

- Keep reusable workflow files limited to `workflow_call`. The repository-local
  `security.yml` and `prek.yml` workflows are the only intentional exceptions
  and run only for pull requests targeting `main`; `prek.yml` is also
  reusable.

- Keep `submit-cran.yaml` two-stage: non-default release branches may submit to
  CRAN but must not create tags or GitHub Releases; the default branch may
  create the release after merge but must not resubmit to CRAN. The release tag,
  tarball, and NEWS must come from the original submitted pull-request head, not
  from unrelated changes later added to `main`. Release notes must copy the
  matching `NEWS.md` section rather than use generated notes.

- Preserve the owner guard as the first step in every job.

- Every non-template repository runs its hooks in CI by calling `prek.yml`,
  or `prek-web-app.yml` when its hooks need the locked web-app dependencies,
  from a caller workflow whose filename, job ID, and `name:` match the called
  reusable workflow. Neither sets `SKIP`: a hook that should not run is left out
  of that repository's hook config instead. Keep the two identical apart from
  the Vite+ step. Neither passes `GH_TOKEN` or any other secret to hooks,
  which run code the pull request controls. Hooks install their tools without
  a token, such as from an anonymous release download verified against a
  pinned SHA-256, and run only offline checks; checks that need the token run
  in their own workflow step that invokes a pinned tool directly.

- Keep the `quarto call axe` accessibility check in both presentation
  workflows on every pull request. It is skipped on pushes because callers'
  default branches accept changes only through pull requests. Retry only
  incomplete scans (exit 2), never findings (exit 1).

- Before changing a reusable workflow interface or permissions, search the
  `IndrajeetPatil` account's repositories for callers and verify their granted
  scopes.

- Add a `workflow_call` input or secret only when a calling repository needs
  it, not in anticipation of future use. Every input is untrusted data that
  widens the attack surface, so remove any that no caller still passes.

- When a workflow starts using a new third-party action, add it to the Actions
  policy paragraph under "Call a workflow" in `docs/using-workflows.md`:
  callers that allow only selected actions must add it to their policy.

## Security requirements

- Pin every external action to a full commit SHA and retain the most specific
  release version available in an inline comment. Do not use sliding major-version
  tags (e.g. `v2`) if a more specific version tag exists (e.g. `v2.14.0`).

- Keep `.github/workflows/actions.lock` in sync with every workflow action
  dependency. Generate it with GitHub's `gh actions-lock` extension; it records
  transitive dependencies and source repository identity. Never edit it by hand.

- Default `GITHUB_TOKEN` to `contents: read`. Give a job only the additional
  write scopes it needs, and isolate deploy or release credentials from jobs
  that build or test repository code.

- Set `persist-credentials: false` on checkout unless the job intentionally
  pushes with the checkout credential. Document that exception.

- Treat inputs and event data as untrusted. Pass dynamic values through
  environment variables, quote them in scripts, and validate constrained
  values before use.

- Set a finite `timeout-minutes` on every job.

- Prefer runner-provided tools over additional third-party actions when the
  built-in tool provides the required behavior.

- Install standalone release binaries only with a pinned version and a pinned
  SHA-256 checksum of the downloaded archive, verified before extraction.
  Cross-check the checksum against the release's published checksums when one
  exists, and update version and checksum together.

- Keep the pull-request security gate fail-closed: scan the complete Git history
  with Gitleaks and run zizmor in pedantic mode across every workflow.

The presentation workflows pin their Quarto extensions
(`mcanouil/quarto-revealjs-a11y` and `IndrajeetPatil/quarto-read-aloud`)
to exact commit SHAs of their latest releases via GitHub archive zip URLs
(`quarto add https://github.com/<owner>/<repo>/archive/<commit-sha>.zip --no-prompt`),
retaining release tags in inline comments. Do not add vendored archives or
custom checksum infrastructure for these extensions.

## Python toolchain and test matrix

- Omit the `version` input of `astral-sh/setup-uv`. Let the action install the
  newest uv version satisfying the caller's `required-version`, or the latest
  release when no requirement is declared. Keep the action itself pinned to a
  full commit SHA with its release version in the inline comment.

- Require a dedicated uv `test` dependency group in every Python package
  calling `python-test.yaml`. Keep the group name fixed and exclude default
  groups so the test matrix never installs unrelated development tools.

- Test every supported Python version on Ubuntu. Only the latest stable Python
  release also runs on macOS and Windows; older releases and prereleases run on
  Ubuntu only.

- When adopting a new stable Python release, replace the previous macOS and
  Windows matrix entries. Update consumers' required status checks to the new
  job names after validating them, rather than retaining obsolete platform jobs
  to satisfy stale branch-protection settings.

## Dependency cache isolation

- Preserve `dependencies: '"hard"'` for `pkgdown-no-suggests.yaml`
  and the `R-CMD-check.yaml` hard mode.

- Keep their dependency caches enabled under namespaces distinct from each
  other and from the normal Suggests-enabled jobs, derived from the caller's
  `DESCRIPTION`.
  The action's fallback cache key omits the lockfile hash, so a shared or static
  namespace can restore packages that are no longer hard dependencies and
  invalidate the hard-only check.

- Do not routinely set the hard-only caches to `false`; that forces every run
  to rebuild the hard-dependency graph. Preserve the dependency-metadata hash
  in `cache-version`, and increment its static generation prefix only when all
  hard-only caches must be invalidated.

- Only `prek.yml` and `prek-web-app.yml`, which install every hook, may keep
  `j178/prek-action`'s cache enabled. Its key covers just the hook config and
  runner image, so any other workflow that installs a subset of hooks sets
  `cache: false`; otherwise its partial cache wins the shared key and the full
  hook run rebuilds every environment on each pull request.

- Set `cache: always` on every `setup-r-dependencies` step so the package
  cache is saved right after installation. The default `true` saves only when
  the whole job succeeds, so a failing check reinstalls every dependency on
  each rerun.

## Releases

Every new commit on `main` that changes workflows (or other non-documentation
files) must lead to a new GitHub release with an appropriate SemVer tag
(`vX.Y.Z`) chosen by the agent. Do **not** create a new release when all
commits on `main` ahead of the latest release are documentation-only (for
example, `docs(...)` commits touching only `README.md`, `AGENTS.md`, `docs/`,
or prompts and skills):

- **Patch (`vX.Y.Z+1`):** dependency and hook updates (`chore(deps):`), bug
  fixes, and internal hygiene changes (including removing unused inputs or
  secrets that no caller passes).

- **Minor (`vX.Y+1.0`):** new reusable workflows, or backwards-compatible new
  inputs, checks, or capabilities.

- **Major (`vX+1.0.0`):** breaking interface changes, removed inputs or secrets
  that at least one caller passes, removed workflows, or new required caller
  permissions.

After merging any non-documentation pull request into `main` (or whenever
`main` has non-documentation commits ahead of the latest release), verify the
merge commit on `origin/main` and create the release on that exact commit with
concise notes summarizing all changes since the previous release:

```bash
gh release create vX.Y.Z --target <merge-commit-sha> \
  --title "vX.Y.Z" --notes "<summary>"
```

## Validation

Install the Git hooks once with `prek install`. They run the hooks in
`prek.toml` on every commit and check commit messages against Conventional
Commits; `prek.yml` runs the same hooks on every pull request. Run them from
a feature branch: `no-commit-to-branch` fails on `main` by design.

Lists sit one entry per line. Tombi (`tombi.toml`) formats TOML and keeps an
array expanded when its last item has a trailing comma; ryl (`.ryl.toml`)
forbids YAML flow sequences and mappings such as `[main]` or `{ os: ... }`.

Run these checks before publishing workflow changes:

```bash
prek run --all-files
actionlint
gitleaks git --log-opts="--all" --no-banner --redact .
uvx zizmor@1.33.1 --pedantic .github/workflows/
git diff --check
```

Also run `make actions-lock-verify` after dependency or workflow changes.

Also inspect the complete diff and confirm that no standalone workflow trigger
was introduced beyond the PR-only `security.yml` and `prek.yml` exceptions.

## Learn from mistakes

When a check fails, a reviewer raises a finding, or you notice a mistake in
your own work, fix it. If `AGENTS.md`, a skill, its scripts or templates, a
prompt, or a doc gave missing, ambiguous, or wrong guidance, correct that
guidance in the same pull request, stating the general rule rather than the
incident. Never weaken a quality gate instead.

## Pull requests

- Write every commit message and PR title as a Conventional Commit,
  `type(scope): description`, lowercase and imperative, with an allowed type
  (`build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
  `revert`, `style`, `test`). Keep the PR title and body in sync with the
  net diff.

- Open every PR ready for review with `gh pr create`, never as a draft.

- Never add agent or tool attribution to commits, PRs, or comments.

- After opening or pushing, wait for hosted CI to finish. Inspect failed jobs,
  fix the cause, run the local checks described under Validation, push,
  and repeat. Skipped, queued, or failing required checks are not success.

- Codex reviews every pull request automatically and decides itself whether
  later pushes need another review, so wait for its result instead of
  requesting one. Fix merited findings, reply to and resolve addressed
  threads, and continue until Codex approves the current head with no
  unresolved findings; if it chooses not to re-review a small follow-up push,
  an earlier Codex thumbs-up with no findings still counts.

- Never write `@codex` anywhere in a pull request title, body, or comment, not
  even inside backticks: Codex treats any mention as a task request and skips
  its automatic review. Say "a Codex review request" instead.

- If Codex reports exhausted usage, leave the PR open and report it; no other
  reviewer or silence counts as approval. Once usage refreshes, comment
  `@codex review` once; only this case needs the comment.

- Once CI is green and the review gate is met, squash-merge. Recheck the
  head, threads, and checks immediately before merging, and never bypass
  branch protections. After the merge lands on `main`, create the GitHub
  release for the merge commit per [Releases](#releases) when the changes are
  not documentation-only.

- Update a PR branch from `main` only to resolve conflicts or pick up a change
  the PR depends on, never just to bring it up to date.

- Report local validation, hosted CI, review, and merge state separately. If
  an external blocker stops completion, leave the PR open and say so.
