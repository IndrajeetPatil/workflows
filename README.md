# Reusable GitHub Actions Workflows

> [!WARNING]
> These workflows are for repositories owned by
> [@IndrajeetPatil](https://github.com/IndrajeetPatil). They enforce that owner
> guard, so they fail in any other account's repositories, and they are not
> intended as general-purpose templates. This documentation describes how the
> owner's repositories use them; it is not a set-up guide for other users.

Reusable workflows for package checks, documentation, web applications, and
presentations.
Callers pin every reusable workflow to the full commit SHA of a tagged GitHub
release; every non-documentation merge to `main` produces a new release after
passing this repository's security and prek checks.

![Five workflow families in equal panels: Python package checks, R package checks, Quarto presentations, generic link and commit checks, and web application testing and audits.](docs/figures/workflow-families.webp)

| Family | Purpose | Workflows |
| --- | --- | --- |
| Python | Package tests, mutation testing, quality checks, and docs | [Python catalogue](docs/workflow-catalogue.md#python-packages) |
| R | Package checks, benchmarks, sites, coverage, and releases | [R catalogue](docs/workflow-catalogue.md#r-packages) |
| Presentations | Quarto RevealJS builds and deployment | [Presentation catalogue](docs/workflow-catalogue.md#presentations) |
| Generic | Documentation, link, commit, and hook checks | [Generic catalogue](docs/workflow-catalogue.md#generic) |
| Web applications | Playwright end-to-end tests, Lighthouse audits, and Vite+ hooks | [Web application catalogue](docs/workflow-catalogue.md#web-applications) |

## Quick start

A caller workflow in one of the owner's repositories looks like this:

```yaml
on:
  pull_request:
    branches: [main]

jobs:
  check-formatting:
    uses: IndrajeetPatil/workflows/.github/workflows/check-formatting.yaml@<commit-sha> # v1.0.0
```

Grant the caller only the token permissions its selected workflow needs. See
[usage and security](docs/using-workflows.md) for inputs, selected-action
policies, and secret handling, and [security practices](docs/security.md) for
the security model used by these workflows and their callers.

## Detailed guides

- [Security practices](docs/security.md): workflow controls, caller
  responsibilities, and security boundaries.

- [Using reusable workflows](docs/using-workflows.md): call pattern,
  SHA-pinned releases, selected-action policies, and secret handling.

- [Workflow catalogue](docs/workflow-catalogue.md): every reusable workflow and
  its inputs across [Python packages](docs/workflow-catalogue.md#python-packages),
  [presentations](docs/workflow-catalogue.md#presentations),
  [generic checks](docs/workflow-catalogue.md#generic),
  [web applications](docs/workflow-catalogue.md#web-applications), and
  [R packages](docs/workflow-catalogue.md#r-packages).

- [R package workflows](docs/r-packages.md): dependency caches, hard-dependency
  checks, benchmarks, and the CRAN release boundary.

## License

[MIT](LICENSE)
