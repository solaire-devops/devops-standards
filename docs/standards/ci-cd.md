# CI/CD Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.2 |
| **Source** | `docs/standards/ci-cd.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Build, test, and deployment pipelines. The examples use GitHub Actions |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [version-control.md](./version-control.md), [security.md](./security.md#dependencies-and-supply-chain), [containers.md](./containers.md), [change-management.md](./change-management.md), [cloud-access.md](./cloud-access.md) |

## Purpose

Pipelines are the source of truth for whether a change is safe to merge and release. These rules keep them fast, reproducible, and hard to abuse.

## From pull request to production

![The path of a change: pull request checks, release and a single build, deployment to UAT, the production gate, and deployment to production with health checks and rollback](./diagrams/ci-cd-pipeline.png)

The diagram summarizes this standard together with [version-control.md](./version-control.md), [change-management.md](./change-management.md), and [cloud-access.md](./cloud-access.md). Where they differ, the text wins. Source: [ci-cd-pipeline.svg](./diagrams/ci-cd-pipeline.svg).

## Pipeline principles

- **CI runs the same commands developers run locally.** Put non-trivial logic in a script that can be run and tested on a workstation, not inside a pipeline file.
- **One required status check** protects the protected branches. Add jobs to the `needs` of that check, never to branch protection individually.
- **Fast feedback first.** Run formatting, linting, and unit tests early, and slower integration, end-to-end, and scanning jobs after or in parallel.
- **Clean checkouts.** Install from the lockfile with a frozen install. Don't depend on state left by a previous run.
- **Build once, promote the artifact.** Don't rebuild between environments. Promote the same versioned, immutable image or package.
- **Set a timeout on every job** and a `concurrency` group, so a newer run cancels a stale pull-request run. Deployments serialize instead of cancel.
- Failing checks block merge. Don't skip checks or hooks to get green. Fix the cause.
- Keep test reports and artifacts for a short retention period, and keep personal data out of them.

## Environments and promotion

- Define in **one place**, in the repository's pipeline configuration or a script that has its own test, which branch may change which environment. Don't restate the rule in documents.
- Gate production with a protected environment: required reviewers and a deployment branch rule.
- Deploy to a non-production environment first, verify, then promote.
- Run migrations before the new application version starts, and keep the previous version compatible. See [data-and-api.md](./data-and-api.md#migrations).
- Every deployment is traceable to a commit and a version tag, and rollback is a redeploy of the previous artifact.

## GitHub Actions

### Structure

- File names are `kebab-case.yml`. Start the file with a comment that says what triggers it and what it does. Set a `name:` for the workflow and for each job.
- Put reusable steps in composite actions (`.github/actions/<name>/`) and reusable pipelines in `workflow_call` workflows. Don't copy a block between workflows.
- Keep `run:` scripts short. Anything over about 15 lines becomes a script in the repository that can be run and tested locally. Use `set -euo pipefail` for multi-line Bash.
- Use `actionlint` and a workflow security scanner such as `zizmor` in CI **[automated]**.

### Security

- **Least-privilege `permissions`.** Set `permissions: contents: read` at the top of the workflow and widen it for a single job only when needed (`id-token: write` for cloud sign-in, `pull-requests: write` for comments).
- **Pin every third-party action to a full commit SHA**, with the version in a comment: `uses: actions/checkout@<40-character-sha> # v4.2.2`. A tag can be moved. A SHA can't. Enable Dependabot or Renovate for `github-actions` so pinned SHAs get update pull requests.
- **Cloud access uses OIDC role assumption**, never long-lived keys stored as secrets. Scope roles per environment and branch.
- **Never interpolate untrusted values into `run:`.** Anything under `github.event.*` (titles, branch names, commit messages, labels) or `github.head_ref` can carry a shell command. Pass it through `env:` and quote the variable:

  ```yaml
  env:
    BASE_REF: ${{ github.base_ref }}
  run: git diff --name-only "origin/${BASE_REF}...HEAD"
  ```

- Use `pull_request`, never `pull_request_target`, for anything that checks out or runs pull-request code. CI that uses no secrets runs safely for forks.
- Mask anything sensitive you generate (`::add-mask::`). Never `echo` a secret or enable `set -x` around one.
- Don't pass secrets as command-line arguments. They show up in process lists and logs.

## Dependency and security scanning

Run these in CI **[automated]**:

| Check | Example tools |
| --- | --- |
| Dependency vulnerabilities | `npm audit`, `pip-audit`, Dependabot alerts |
| Secret scanning | gitleaks |
| Static analysis | Bandit (Python), `eslint-plugin-security`, CodeQL |
| Infrastructure policy | Checkov, tflint |
| Container image scan | The registry's scanner, Trivy |
| Workflow lint | actionlint, zizmor |

Treat high and critical findings in reachable code as blockers. Record decisions for the rest.

## Pre-commit hooks

A `.pre-commit-config.yaml` that runs the fast subset locally (formatter, linter, secret scan) saves review time. CI remains the source of truth, so a hook is never the only check **[target]**.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-09 | Benjie Velarde | Added a diagram of the path from pull request to production |
