# CI/CD Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.3 |
| **Source** | `docs/standards/ci-cd.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Build, test, and deployment pipelines. The examples use GitHub Actions |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [version-control.md](./version-control.md), [security.md](./security.md#dependencies-and-supply-chain), [containers.md](./containers.md), [change-management.md](./change-management.md), [cloud-access.md](./cloud-access.md), [testing.md](./testing.md), [0002. Dynamic application security testing](../decisions/0002-dynamic-application-security-testing.md) |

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

## Quality and security gates

A **gate** stops the pipeline when it fails: the pull request can't merge, or the artifact can't move to the next environment. Each gate runs at the earliest stage where it has something to check.

| Stage | Gate | Example tools | Fails on |
| --- | --- | --- | --- |
| Pull request | Format and lint | The stack's formatter and linter | Any finding |
| Pull request | Unit and integration tests | The stack's test runner | Any failing test |
| Pull request | Static analysis (SAST) | CodeQL, Bandit (Python), `eslint-plugin-security` | High or critical findings in reachable code |
| Pull request | Dependency vulnerabilities (SCA) | `npm audit`, `pip-audit`, Dependabot alerts | High or critical advisories in reachable code |
| Pull request | Secret scanning | gitleaks | Any finding |
| Pull request | Infrastructure policy | Checkov, tflint | High or critical findings |
| Pull request | Workflow lint | actionlint, zizmor | Any finding |
| Build | Container image scan | The registry's scanner, Trivy | High or critical vulnerabilities with a fix available |
| UAT | End-to-end tests | The stack's end-to-end runner | Any failing test |
| UAT | Dynamic analysis (DAST) | OWASP ZAP baseline scan | High-risk alerts |
| Production | Change request and approval | See [change-management.md](./change-management.md) | No approved change request, or no environment approval |
| Production | Health checks after deployment | See [observability.md](./observability.md) | Failed checks, which trigger a rollback |

1. Gates **MUST** run in the pipeline, and pull request gates **MUST** be part of the one required status check **[automated]**.
2. A finding below the blocking level, or a blocking finding that isn't exploitable, is recorded as a decision: a suppression with a reason next to the code, or an entry in the scanner's ignore file with a reason and an expiry date. See [Suppressions](./general.md#suppressions).
3. The image scan runs on the artifact that will be deployed, after it is built, not on the source.
4. Gate results from the release are linked from the change request as test evidence. See [change-management.md](./change-management.md#release-package).
5. What happens to a finding after release, or below the blocking level, is in [vulnerability-management.md](./vulnerability-management.md).

### Test coverage

Coverage is reported on every pull request, but it isn't a gate. A percentage target rewards tests that touch lines without checking behavior. See [testing.md](./testing.md#what-to-test). A gate on the coverage of changed lines **MAY** be added later through a decision record **[target]**.

### Dynamic analysis

Dynamic analysis tests the running application from the outside, the way an attacker would. See [0002. Dynamic application security testing](../decisions/0002-dynamic-application-security-testing.md).

1. Every release **MUST** pass a ZAP baseline scan against UAT before it can be promoted to production **[target]**. The baseline scan only observes traffic and doesn't attack the application.
2. A full active scan **SHOULD** run against UAT on a schedule, at least monthly, and before a major release. It is too slow, and too likely to change data, to run on every release.
3. Scans of pages behind sign-in use dedicated UAT test accounts, never real users' accounts.
4. Dynamic analysis **MUST NOT** run against production.
5. The scan's rules file is kept in the repository, so changes to what fails the scan are reviewed in a pull request.
6. The DevSecOps lead owns the scan configuration and triages its findings.

## Pre-commit hooks

A `.pre-commit-config.yaml` that runs the fast subset locally (formatter, linter, secret scan) saves review time. CI remains the source of truth, so a hook is never the only check **[target]**.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-09 | Benjie Velarde | Added a diagram of the path from pull request to production |
| 0.3 | 2026-12-09 | Benjie Velarde | Gathered the quality and security gates into one table, added dynamic analysis (DAST), and stated that coverage is reported, not gated |
