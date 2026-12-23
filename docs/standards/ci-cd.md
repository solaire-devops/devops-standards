# CI/CD Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.5 |
| **Source** | `docs/standards/ci-cd.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Environments, build, test, and deployment pipelines. The examples use GitHub Actions |
| **Last reviewed** | 2026-12-23 |
| **Related** | [general.md](./general.md), [version-control.md](./version-control.md), [security.md](./security.md#dependencies-and-supply-chain), [containers.md](./containers.md), [change-management.md](./change-management.md), [release-management.md](./release-management.md), [test-data.md](./test-data.md), [cloud-access.md](./cloud-access.md), [testing.md](./testing.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md), [0002. Dynamic application security testing](../decisions/0002-dynamic-application-security-testing.md), [0004. Release candidate flow and production gate integrity](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md) |

## Purpose

Pipelines are the source of truth for whether a change is safe to merge and release. These rules keep them fast, reproducible, and hard to abuse.

This standard implements OLG-IT-PRC-024. The control objective is that production is reachable only through a controlled, authorized, and traceable promotion path, and that no one can move code into production without the approvals the OLG change management policy requires. Where this standard and the procedure differ, the procedure wins.

## From pull request to production

![The path of a change: pull request checks, release and a single build, deployment to UAT, the production gate, and deployment to production with health checks and rollback](./diagrams/ci-cd-pipeline.png)

The diagram summarizes this standard together with [version-control.md](./version-control.md), [change-management.md](./change-management.md), and [cloud-access.md](./cloud-access.md). Where they differ, the text wins. Source: [ci-cd-pipeline.svg](./diagrams/ci-cd-pipeline.svg).

> **The diagram shows the order before [decision 0004](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md).** It merges to the protected branch before UAT. Under the rules below, the release candidate is built and accepted in UAT first, and the merge to `main` follows acceptance. The diagram will be redrawn when the decision is accepted.

## Pipeline principles

- **CI runs the same commands developers run locally.** Put non-trivial logic in a script that can be run and tested on a workstation, not inside a pipeline file.
- **One required status check** protects the protected branches. Add jobs to the `needs` of that check, never to branch protection individually.
  - The check **MUST** fail when a job it depends on fails, is cancelled, or is skipped without a recorded reason. A job that GitHub skips counts as passing unless the aggregating job tests for it, so run the aggregator with `if: always()` and inspect each result **[automated]**.
  - A workflow with a `paths` filter that doesn't run leaves a required check pending forever. Don't path-filter a workflow that provides a required check, or make the aggregator the only required check and let it decide what applies.
- **Fast feedback first.** Run formatting, linting, and unit tests early, and slower integration, end-to-end, and scanning jobs after or in parallel.
- **Clean checkouts.** Install from the lockfile with a frozen install. Don't depend on state left by a previous run.
- **Build once, promote the artifact.** Don't rebuild between environments. Promote the same versioned, immutable image or package.
- **Set a timeout on every job** and a `concurrency` group, so a newer run cancels a stale pull-request run. Deployments serialize instead of cancel.
- Failing checks block merge. Don't skip checks or hooks to get green. Fix the cause.
- **Never skip a gate.** A manual override, or a re-run with a gate skipped, is prohibited. Where a gate truly must be bypassed, the exception route applies and the bypass is recorded on the [Deployment Record](#deployment-record). A bypass is always a security-control exception: it is approved by the IT Director, recorded in the OLG IT Exception Register, and expires within three months. See [Governance](../governance/README.md#olg-procedures).
- **Log every run:** who triggered it, which artifact, and to which environment. Pipeline logs are kept as the OLG logging and monitoring policy requires.
- **Scan build logs for secrets.** A secret that appears in a log is treated as compromised and rotated. See [security.md](./security.md#secrets).
- Pipelines authenticate as **service identities**, never as a person. Each is registered with a named owner, scoped to the minimum for its environment, and recertified quarterly. See [Transitional arrangements](#transitional-arrangements).
- Keep test reports and artifacts for a short retention period, and keep personal data out of them.

## Environments and promotion

- Define in **one place**, in the repository's pipeline configuration or a script that has its own test, which branch may change which environment. Don't restate the rule in documents.
- Gate production with a protected environment: required reviewers and a deployment branch rule.
- Deploy to a non-production environment first, verify, then promote.
- Run migrations before the new application version starts, and keep the previous version compatible. See [data-and-api.md](./data-and-api.md#migrations). Where a change carries a database element, the [production database change rules](./data-and-api.md#production-database-changes) apply in parallel at each environment.
- Every deployment is traceable to a commit and a version tag, and rollback is a redeploy of the previous artifact.
- **Code reaches production only by promotion through this path.** Deploying from a workstation or a feature branch is prohibited. Developers hold no standing production deployment rights.
- **No step is skipped to meet a date.** An emergency change compresses approval, not validation. See [change-management.md](./change-management.md#emergency-changes).

### The environments

| Environment | Purpose | Data allowed | What deploys to it |
| --- | --- | --- | --- |
| Development | Active development and unit testing | Synthetic only | Developers |
| Test | Functional, regression, and integration testing | Synthetic. Masked only where authorized | The pipeline, on merge |
| UAT | Business acceptance, and validation of the release candidate | Synthetic by default. Masked where authorized. A target of an active scan holds synthetic data only | The pipeline, on a release candidate tag |
| Staging | Production-like validation, performance, and rollback rehearsal | Masked or synthetic | The pipeline, on business acceptance |
| Production | The live service | Production data | The deployment service identity, on an approved change request |

Data rules are in [test-data.md](./test-data.md).

**Staging is required** for a Significant Release, and for any release that carries a Balance-Affecting change or an irreversible database change. See [release-management.md](./release-management.md#scope). Any other release **MAY** go from UAT acceptance to production. The skip is recorded on the change request.

### Environment separation

Production and non-production are separated by network, identity, and credential.

| Control | Requirement |
| --- | --- |
| Network | A non-production environment has no route to a production database or service |
| Identity | Production uses distinct identities. A non-production credential can't authenticate to production |
| Credentials | Secrets are scoped to one environment in the approved vault. One secret never spans environments |
| Data | Production data enters a lower environment only through an authorized masked refresh. See [test-data.md](./test-data.md) |
| Configuration | Environment-specific configuration is held outside the artifact, so the same artifact promotes unchanged |
| Visual distinction | A non-production environment is visibly different in its interface, so nobody acts in the wrong one |
| Outbound communication | A non-production environment can't send email, SMS, or push notifications to real player contacts, or reach a live payment or game-provider endpoint. It is blocked at the environment, **and** addresses are substituted in the data. Both are required |
| Third parties | Non-production uses provider sandbox endpoints, never live ones |

1. No non-production system **MUST** hold production credentials or connectivity to a production database **[review]**.
2. The outbound block is the separation control most often missing. Substitution removes real addresses, and the block means a real address that appears by any other route still can't receive a message. An outbound message to a real player from a non-production environment is raised as a security incident.
3. Each environment has an entry in the environment register: its purpose, systems hosted, data permitted, evidence of network isolation and of the outbound block, the endpoints configured, the visual distinction, who or what may deploy, and the access recertification date.

### Release candidates

Proposed in [decision 0004](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md). The branches involved are in [version-control.md](./version-control.md#releases).

1. **A release candidate tag triggers UAT.** A tag of the form `vMAJOR.MINOR.PATCH-rc.N` on a `release/` branch builds the artifact once, scans it, and deploys it to UAT **[automated]**. The candidate is the only artifact that proceeds. A merge to `main` **MUST NOT** deploy to UAT.
2. **The release candidate is the release.** After UAT acceptance, the commit that was built is merged to `main`, and the final tag `vMAJOR.MINOR.PATCH` is placed **on that same commit**, not on the merge commit. A fix found in UAT is committed to the release branch and gets the next candidate number. `main` is not touched until a candidate is accepted.
3. **Deploy by digest, not by tag.** Deployments name the image by its digest. The pipeline records the digest that UAT accepted, and the production run **MUST** refuse any other **[automated]**. Tags in the registry are immutable, and are never moved or deleted.
4. **Verify what was built.** The production run verifies that the digest carries a provenance attestation from this repository's pipeline, for example a GitHub artifact attestation or a cosign signature **[target]**. Digest matching is enforced now, and attestation is verified where the platform supports it. See [vulnerability-management.md](./vulnerability-management.md#software-inventory-and-supply-chain) and [Transitional arrangements](#transitional-arrangements).
5. **The final tag must lead back to `main`.** The pipeline checks that the tagged commit is an ancestor of `main`, so an artifact that was never merged can't be released.
6. **Rebuild when the candidate goes stale.** A candidate older than the period set by the repository (default 30 days) is rebuilt from a current base image and goes through UAT again.

### Production gate

The production run is the last control, so it checks what people would otherwise have to remember. It **MUST** fail closed, without starting a deployment, when any check below fails.

1. **A change request.** The run takes a change request ID as an input. It asks the change management tool whether the request is approved, whether the run is inside the approved window, and whether the version and digest match the request. A standard change is checked the same way against its approved entry. See [change-management.md](./change-management.md#implementation) **[target]**. Until the tool has an interface the pipeline can call, a DevOps reviewer checks the request by hand and records it in the environment approval. That is a transition step, not the end state.
2. **The accepted artifact.** The digest is the one UAT accepted. See [Release candidates](#release-candidates).
3. **An approving reviewer.** A member of the DevOps user type, other than the person who started the run, approves the protected environment. See [cloud-access.md](./cloud-access.md#pipeline-roles).
4. **The branch.** The run was started from `main` or from the final tag.
5. **The window.** The window is outside a freeze. The pipeline enforces this where it technically can **[target]**. Where it can't, the Change Manager confirms it at readiness. See [release-management.md](./release-management.md#freeze-calendar).

Who does what at each stage of a production deployment:

| Stage | Owner | Action |
| --- | --- | --- |
| Readiness | Change Manager | Confirms the change request is approved, test evidence and business acceptance are attached, and the window is outside a freeze |
| Artifact and rollback | DevOps | Confirms the digest matches the one UAT accepted, and that the rollback, including any database recovery, can be executed |
| Gate | Pipeline | Fails closed on the checks above |
| Deploy | Deployment service identity | Runs, started by authorized personnel who didn't author the change |
| Health and bake | DevOps | Watches the health signals for the bake period |
| Verify | Change Tester | Confirms the change is live and behaving as expected |
| Record and close | Change Manager | Completes the Deployment Record, and closes the change request with the deployment and verification evidence |

### After the deployment

1. **Define "healthy" before the release.** The change request names the checks, the thresholds (for example error rate and latency from the service's dashboard), and a bake time, such as 15 minutes, during which they are watched. See [observability.md](./observability.md).
2. **Roll back without waiting for approval** when a check fails, by redeploying the previous digest. Where the platform supports it, use an automatic rollback such as the ECS deployment circuit breaker **[target]**.
3. **A migration is not rolled back by a redeploy.** The previous version keeps working with the new schema, so the redeploy is safe. Take a backup or snapshot before a production migration, and say in the change request whether the migration can be reversed. Where a release carries an irreversible database change, the recovery arrangement in [data-and-api.md](./data-and-api.md#production-database-changes) governs, and the rollback plan states it.
4. **A failed verification means rollback.** The documented rollback runs, and the change request returns to Work in Progress. It doesn't close.

### Deployment record

Every production deployment **MUST** produce a Deployment Record that links the artifact version and digest, the approved change request, the deploying identity, and the outcome. The pipeline fills in what it knows **[automated]**.

| Field | Filled in by |
| --- | --- |
| Change request reference | Change Manager (it is also the gate input) |
| Release reference | Release Manager |
| Artifact version and digest | DevOps. The digest must match the one UAT accepted |
| Provenance attestation verified | DevOps, where supported |
| Tag is an ancestor of `main` | Pipeline |
| Deployment window, confirmed outside a freeze | Change Manager |
| Independent approver | Change Manager. Not the person who started the run |
| Triggered by | DevOps. Not the author of the change |
| Deploying identity | Pipeline |
| Gate results, pass or fail for each | Pipeline |
| Gate bypass applied (yes or no), with the exception reference and approver | DevOps |
| Start and end time | Pipeline |
| Health signals and the bake period result | DevOps |
| Rollback executed (yes or no), with the reason | DevOps |
| Deployment verification result | Change Tester |
| Outcome: success, rolled back, or failed | Change Manager |

## GitHub Actions

### Structure

- File names are `kebab-case.yml`. Start the file with a comment that says what triggers it and what it does. Set a `name:` for the workflow and for each job.
- Put reusable steps in composite actions (`.github/actions/<name>/`) and reusable pipelines in `workflow_call` workflows. Don't copy a block between workflows.
- Keep `run:` scripts short. Anything over about 15 lines becomes a script in the repository that can be run and tested locally. Use `set -euo pipefail` for multi-line Bash.
- Use `actionlint` and a workflow security scanner such as `zizmor` in CI **[automated]**.

### Security

- **Least-privilege `permissions`.** Set `permissions: contents: read` at the top of the workflow and widen it for a single job only when needed (`id-token: write` for cloud sign-in, `pull-requests: write` for comments).
- **Pin every third-party action to a full commit SHA**, with the version in a comment: `uses: actions/checkout@<40-character-sha> # v4.2.2`. A tag can be moved. A SHA can't. Enable Dependabot or Renovate for `github-actions` so pinned SHAs get update pull requests.
- **Cloud access uses OIDC role assumption**, never long-lived keys stored as secrets. Scope roles per environment and branch. The trust policy rules are in [cloud-access.md](./cloud-access.md#pipeline-roles).
- Store cloud and deployment values as **environment** secrets and variables on the protected environment, not as repository secrets, so only a run that passed the environment's gate can read them.
- Set the repository and organization default for the workflow token to read-only, so a workflow that doesn't declare `permissions` gets no write access.
- Require approval to run workflows from outside collaborators and from first-time contributors.
- **Never interpolate untrusted values into `run:`.** Anything under `github.event.*` (titles, branch names, commit messages, labels) or `github.head_ref` can carry a shell command. Pass it through `env:` and quote the variable:

  ```yaml
  env:
    BASE_REF: ${{ github.base_ref }}
  run: git diff --name-only "origin/${BASE_REF}...HEAD"
  ```

- Use `pull_request`, never `pull_request_target`, for anything that checks out or runs pull-request code. CI that uses no secrets runs safely for forks.
- Mask anything sensitive you generate (`::add-mask::`). Never `echo` a secret or enable `set -x` around one.
- Don't pass secrets as command-line arguments. They show up in process lists and logs.

### Gate integrity

The gate is made of files and settings, so changing them is a change to production control. The people who build the application **MUST NOT** be able to change the gate alone.

1. **Review by the DevOps team.** A `CODEOWNERS` file names the DevOps team as the owner of `.github/` (workflows, composite actions, `dependabot.yml`), of the infrastructure code, and of `CODEOWNERS` itself, and branch protection requires a code owner's approval **[automated]**.
2. **No bypass.** Administrators follow the same branch rules as everyone else. Required approvals are dismissed when new commits are pushed, and the last pusher can't be the approver **[automated]**.
3. **Few administrators.** Only the DevOps lead and the DevSecOps lead administer the repository and its environments. Development teams and vendors hold write access, not admin. Changes to environment settings and branch rules are reviewed in the quarterly access review. See [cloud-access.md](./cloud-access.md#granting-reviewing-and-removing-access).
4. **Environments exist before a workflow names them.** GitHub creates an unprotected environment the first time a workflow refers to one. The production run checks the environment's reviewers and branch rule before it asks for credentials, and stops when they are missing.
5. **Allowed actions.** Allow only actions from the organization, from verified creators, or from a named list, and require full-SHA pinning in the repository settings where the platform offers it.
6. **Manual runs are limited.** `workflow_dispatch` on a deployment workflow is limited to the protected branch. The only manual actions are redeploy, rollback, and a smoke test, and each goes through the same gate.

## Quality and security gates

A **gate** stops the pipeline when it fails: the pull request can't merge, or the artifact can't move to the next environment. Each gate runs at the earliest stage where it has something to check.

| Stage | Gate | Example tools | Fails on |
| --- | --- | --- | --- |
| Pull request | Format and lint | The stack's formatter and linter | Any finding |
| Pull request | Unit and integration tests | The stack's test runner | Any failing test |
| Pull request | Static analysis (SAST) | CodeQL, Bandit (Python), `eslint-plugin-security` | High or critical findings. A false positive is suppressed with a reason |
| Pull request | Dependency vulnerabilities (SCA) | `npm audit`, `pip-audit`, Dependabot alerts | High or critical advisories. One that isn't reachable is recorded as not affected, with a reason and an expiry date |
| Pull request | Dependency licence scan | The stack's licence checker | A disallowed licence |
| Pull request | Secret scanning | gitleaks | Any finding. Runs on every push, not only on pull requests |
| Pull request | Infrastructure policy | Checkov, tflint | High or critical findings |
| Pull request | Workflow lint and security scan | actionlint, zizmor | Any finding |
| Build | Artifact build and digest capture | The build job | A failed build, or a digest that wasn't recorded |
| Build | Container image scan | The registry's scanner, Trivy | High or critical vulnerabilities in the base or application layers |
| UAT | End-to-end tests | The stack's end-to-end runner | Any failing test |
| UAT | Dynamic analysis (DAST) baseline | OWASP ZAP baseline scan | A new high or critical finding against the candidate |
| Production | Production gate | See [Production gate](#production-gate) | An unapproved change request, an invalid window, a digest mismatch, or no independent approver |
| Production | Health checks after deployment | See [observability.md](./observability.md) | Failed checks, which trigger a rollback |

1. Gates **MUST** run in the pipeline, and pull request gates **MUST** be part of the one required status check **[automated]**. That includes the infrastructure, workflow, and container checks, wherever the workflow that runs them lives.
   - These tools report severity, not reachability. The gate therefore blocks on severity, and a person decides that a finding is not reachable during triage. Cybersecurity records that assessment. A finding is never silently suppressed. See [vulnerability-management.md](./vulnerability-management.md#triage).
2. A finding below the blocking level, or a blocking finding that isn't exploitable, is recorded as a decision: a suppression with a reason next to the code, or an entry in the scanner's ignore file with a reason and an expiry date. See [Suppressions](./general.md#suppressions). A finding in a base image that has no fix yet is recorded the same way, or follows the exception route in [vulnerability-management.md](./vulnerability-management.md#exceptions). The gate doesn't wait for a fix to exist.
3. The image scan runs on the artifact that will be deployed, after it is built, not on the source.
4. Gate results from the release are linked from the change request as test evidence, and kept for every run. See [change-management.md](./change-management.md#release-package).
5. What happens to a finding after release, or below the blocking level, is in [vulnerability-management.md](./vulnerability-management.md).

### Test coverage

Coverage is reported on every pull request, but it isn't a gate. A percentage target rewards tests that touch lines without checking behavior. See [testing.md](./testing.md#what-to-test). A gate on the coverage of changed lines **MAY** be added later through a decision record **[target]**.

### Dynamic analysis

Dynamic analysis tests the running application from the outside, the way an attacker would. See [0002. Dynamic application security testing](../decisions/0002-dynamic-application-security-testing.md).

1. Every release **MUST** pass a ZAP baseline scan against UAT before it can be promoted to production **[target]**. The baseline scan only observes traffic and doesn't attack the application.
2. A full active scan **MUST** run against UAT at least monthly, and before a Significant Release. It is too slow, and too likely to change data, to run on every release.
3. Scans of pages behind sign-in use dedicated UAT test accounts, never real users' accounts.
4. Dynamic analysis **MUST NOT** run against production. An active scan submits forms and changes records.
5. The target of an active scan holds **synthetic data only**. See [test-data.md](./test-data.md#security-scan-targets).
6. The scan's rules file is kept in the repository, so changes to what fails the scan are reviewed in a pull request.
7. The DevSecOps lead owns the scan configuration and triages its findings, and keeps the results and the evidence that the cadence was met.

## Pre-commit hooks

A `.pre-commit-config.yaml` that runs the fast subset locally (formatter, linter, secret scan) saves review time. CI remains the source of truth, so a hook is never the only check **[target]**.

## Transitional arrangements

These requirements aren't fully operating yet. Each states what runs in the meantime, so the standard describes the real position and not an intended one.

| Requirement | Interim arrangement | Target |
| --- | --- | --- |
| Service identities and privileged access under the OLG privileged access procedure | There is no privileged access management (PAM) platform. Pipeline service identities are registered in the platform's own secret store, with named owners, scoped per environment, recorded on the Deployment Record, and recertified quarterly. Access is logged | A PAM platform is provided, by purchase or shared use, as the IT Director decides |
| Provenance attestation | Digest matching is enforced. Attestation is verified where the platform supports it | The next review cycle |
| A pipeline-enforced freeze | Enforced in the pipeline where it technically can be. Otherwise the Change Manager confirms the window at readiness | When the pipeline can do it |

## Measures

The control owner collects these, reports them to the monthly IT and service review, and trends them quarterly. IT Security (GRC) also samples production deployments each quarter against the Deployment Record and the pipeline logs, and tests whether anyone holds standing production deployment rights.

| Measure | Target | How often |
| --- | --- | --- |
| Production deployments with a complete Deployment Record | 100% | Monthly |
| Production deployments with an approved change request reference | 100% | Monthly |
| Deployments outside the promotion path | 0 | Monthly |
| Artifacts rebuilt between environments | 0 | Monthly |
| Digest mismatches rejected at the gate | Trend | Monthly |
| Gate bypasses, with the exception reference | None without an exception | Monthly |
| Repositories that meet the [Security](#security) hardening rules | 100% | Quarterly |
| Non-production environments able to reach a live gateway or provider | 0 | Quarterly |
| Developers holding standing production deployment rights | 0 | Quarterly |
| Deployments followed by a rollback within the bake period | Trend | Monthly |

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-09 | Benjie Velarde | Added a diagram of the path from pull request to production |
| 0.3 | 2026-12-09 | Benjie Velarde | Gathered the quality and security gates into one table, added dynamic analysis (DAST), and stated that coverage is reported, not gated |
| 0.4 | 2026-12-18 | Benjie Velarde | Proposed in decision 0004: a release candidate tag triggers UAT, the accepted commit is merged to `main` and tagged, and production deploys that digest. Added the production gate (change request, accepted digest, reviewer, branch), post-deployment checks and rollback, and gate integrity rules (code owners, no bypass, environment secrets, allowed actions). Required-check pitfalls for skipped jobs and path filters. Gates block on severity, with reachability decided in triage |
| 0.5 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-024 v1.2. The environment estate, with staging required for Significant Releases and for Balance-Affecting or irreversible database changes. Environment separation, including the outbound communication block. The independent approver and the freeze check in the production gate, the Deployment Record, bake time, and rollback on failed verification. Gate bypass is prohibited, and is a security exception where unavoidable. Licence scan, digest capture, and image scan on any high or critical finding. DAST: full scan monthly and before a Significant Release, on synthetic data only. Transitional arrangements and measures |
