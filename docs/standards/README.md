# Engineering Standards

Generic coding, delivery, and operations standards for the OLG DevOps team. They apply to any repository the team owns, whatever its tech stack, and to code written by people or by AI assistants.

They exist so that code written by different people looks the same, is easy to review, and is safe to operate. They don't replace judgment. When a rule makes the code worse, follow the [exception process](#exceptions).

| | |
| --- | --- |
| **Status** | Draft, for team review |
| **Version** | 0.3 |
| **Source** | `docs/standards/README.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every repository the team owns |
| **Last reviewed** | 2026-12-23 |

> These standards were generalised from the engineering standards of two internal projects. Where those projects disagreed, this repository proposes a default and lists it under [Open decisions](#open-decisions) for the team to confirm.

## The documents

Read [general.md](./general.md) first. Every other document adds to it and never loosens it.

| Document | Covers |
| --- | --- |
| [general.md](./general.md) | Principles, formatting, naming, complexity limits, structure, comments, errors, logging, dates, dependencies, configuration, suppressions |
| [version-control.md](./version-control.md) | The repository register, branch protection, repository access, branching, commits, pull requests, code review, definition of done, releases |
| [testing.md](./testing.md) | What to test, where, and how, for every layer, and the evidence and acceptance a change needs before production |
| [security.md](./security.md) | Secrets, authentication, authorization, input handling, personal data, files, hardening, supply chain |
| [data-and-api.md](./data-and-api.md) | Database design, migrations, changes to production databases, queries, REST API design, API contracts |
| [typescript.md](./typescript.md) | Compiler settings, types, null handling, async, modules, ESLint |
| [react.md](./react.md) | Components, hooks, state, effects, data fetching, forms, performance |
| [nestjs.md](./nestjs.md) | Module layout, controllers, services, validation, authorization, errors, jobs |
| [python.md](./python.md) | Style, typing, structure, errors, FastAPI, SQLAlchemy, Alembic, pytest, scripts |
| [web-frontend.md](./web-frontend.md) | Plain JavaScript, CSS, HTML, accessibility, performance |
| [infrastructure-as-code.md](./infrastructure-as-code.md) | Terraform layout, naming, variables, security, delivery |
| [ci-cd.md](./ci-cd.md) | Environments, promotion, the production gate and Deployment Record, pipeline structure, and GitHub Actions security |
| [change-management.md](./change-management.md) | Production changes: change types, the change chain, change requests, approval, deployment, emergency changes, access to production |
| [release-management.md](./release-management.md) | Releases: the readiness checklist, known issues, the freeze calendar, release notes, Post-Implementation Review |
| [requirements-and-design.md](./requirements-and-design.md) | What is agreed before development: requirements, acceptance criteria, design, threat models, decision records, Architecture Review |
| [test-data.md](./test-data.md) | Synthetic and masked data in non-production, refreshes, retention, and the outbound communication block |
| [cloud-access.md](./cloud-access.md) | AWS roles per user type in UAT and production, pipeline roles, on-request and break-glass access, guardrails |
| [vulnerability-management.md](./vulnerability-management.md) | Finding sources, triage, severity, remediation deadlines, exceptions, tracking, reporting, SBOM |
| [containers.md](./containers.md) | Dockerfiles and Compose |
| [observability.md](./observability.md) | Logs, metrics, alerts, dashboards, health checks |
| [scripting.md](./scripting.md) | Shell, PowerShell, YAML, and JSON |

## How to read the rules

Keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119):

| Word | Meaning |
| --- | --- |
| **MUST** / **MUST NOT** | Blocks merge. A tool enforces it, or a reviewer rejects the change. |
| **SHOULD** / **SHOULD NOT** | The default. Deviate only with a reason in the pull request description. |
| **MAY** | Optional. Use judgment. |

Some rules also carry a tag that says how they are held:

| Tag | Meaning |
| --- | --- |
| **[automated]** | A tool in CI should fail the build when it's broken. If your repository doesn't have the tool yet, treat the rule as `[review]` and add the tool. |
| **[review]** | No tool checks it. Reviewers block a pull request that breaks it. This is the default for untagged rules. |
| **[target]** | The agreed direction. Tooling or existing code may not meet it yet. New code should, and it becomes `[automated]` when the tooling lands. |

## Precedence

When two documents disagree, the more specific one wins:

1. The OLG IT policies and procedures. A standard never loosens one. See [OLG procedures](../governance/README.md#olg-procedures) and the [alignment map](../governance/olg-procedure-alignment.md).
2. An accepted [decision record](../decisions/README.md). A standard never overrides a decision.
3. The stack or topic document (`react.md`, `python.md`, and so on).
4. `general.md`.
5. Personal or team preference.

A rule that needs an architectural decision (a new library, a new layer, a different pattern) goes through a decision record first.

## Adopting the standards in a repository

- **New and changed code follows the standards.** Untouched code isn't rewritten to match.
- **Touch it, leave it no worse.** When you edit a function that is already over a limit, don't make it longer or more nested. Put the new logic in a new function.
- **Don't fold a style cleanup into a feature.** Mass reformatting or renaming goes in its own pull request so the review is mechanical.
- **Baseline legacy findings.** When you switch on a new lint rule, fix or baseline the existing hits, so new code is held to the rule immediately.
- **Roll tooling out in order of benefit over churn.** A sensible order is:
  1. Editor and line-ending baseline (see [project baseline](../templates/project-baseline.md)).
  2. Formatter and linter, widening rule families one at a time.
  3. Static type checking, non-blocking first, then blocking module by module.
  4. Security scanning: dependency audit, secret scanning, static analysis.
  5. Infrastructure, container, workflow, and shell linting.
  6. Pre-commit hooks for the fast subset. CI stays the source of truth.

## Exceptions

A rule can be broken when following it is clearly worse. To do so:

1. Break it in the smallest scope possible: one line or one file.
2. Say why in a comment next to the code. See [Suppressions](./general.md#suppressions). A bare disable isn't allowed.
3. Mention it in the pull request description so the reviewer can agree or push back.
4. If the same exception is needed three times, change the standard instead.

Exceptions to a whole standard follow the process in [Governance](../governance/README.md#exceptions).

## Changing a standard

Open a pull request that edits the document. State the problem, the new rule, its level, how it will be checked, and what existing code it affects. Rules with architectural impact need a decision record. A rule that can't be checked, by a tool or by a reviewer with a clear yes or no, is a preference and belongs in a comment, not in the standard. Delete a rule nobody follows rather than leave it as decoration.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the workflow.

## Open decisions

These values came from two source projects that differed, or from choices the sources left open. The documents propose a default so they are usable now. The team should confirm or change each one and record the outcome in a decision record.

| Topic | Proposed default | What the sources did |
| --- | --- | --- |
| Squash merge | Squash on merge | One source required it, the other didn't say |
| Data fetching and global state in React | No library by default. Adopt through a decision record | One project had deliberately deferred these libraries |
| Styling approach for web apps | Design tokens with plain CSS | One project deferred a utility CSS framework |
| Python version floor | Set per repository and recorded in tool config | One source pinned 3.10 |
| Change management tool and change approver | Jira Service Management, proposed in [decision 0001](../decisions/0001-change-management-tool.md). Change approver to be named. See [change-management.md](./change-management.md#approval) | Neither source covered change management |
| Release candidate flow | A release candidate tag triggers UAT, and `main` only receives an accepted candidate, proposed in [decision 0004](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md) and now also the promotion path in OLG-IT-PRC-024. See [ci-cd.md](./ci-cd.md#release-candidates) and [version-control.md](./version-control.md#releases) | The sources merged to `main` before UAT |
| Routine releases as standard changes | Proposed in [decision 0004](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md). Criteria in [change-management.md](./change-management.md#routine-releases) | Neither source covered change management |

## Planned standards

The review that led to decision 0004 found subjects the standards don't cover yet. Each needs its own document, an owner, and a decision record where it changes how teams work. They are listed so the gap is visible, not because the content is agreed.

| Subject | Why it is needed |
| --- | --- |
| Incident response | [security.md](./security.md#reporting-a-problem) says where to report a problem, but not how an incident is run, who leads it, or how it is reviewed afterwards |
| Backup and recovery | [ci-cd.md](./ci-cd.md#after-the-deployment) asks for a snapshot before a migration. Recovery point and recovery time objectives, restore tests, and retention aren't defined |
| Logging and audit retention | Audit and deployment logs should be kept in an account the Development team can't alter ([0003](../decisions/0003-operating-model-for-production-control.md)). Retention periods, tamper evidence, and who reads them aren't defined |
| Secrets rotation | [security.md](./security.md#secrets) rotates a leaked secret, but sets no schedule for the others, and doesn't cover key management |
| Organization-wide source control settings | [version-control.md](./version-control.md#branch-protection-baseline) sets the branch protection baseline for a repository. Settings at the organization level (default token permissions, allowed actions, outside collaborators) are only partly covered by [ci-cd.md](./ci-cd.md#gate-integrity) |
| Rule identifiers and framework mapping | Rules have no stable IDs, so an exception or a suppression can only cite a heading. The rules aren't mapped to the frameworks the organization is audited against |

## Sources

The rules follow widely used references: [PEP 8](https://peps.python.org/pep-0008/), [PEP 257](https://peps.python.org/pep-0257/), the [Ruff rules](https://docs.astral.sh/ruff/rules/), [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), [Semantic Versioning](https://semver.org/), the [Terraform style conventions](https://developer.hashicorp.com/terraform/language/style), [GitHub's guidance on securing workflows](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions), the [Prometheus naming practices](https://prometheus.io/docs/practices/naming/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), the [OWASP Top 10](https://owasp.org/www-project-top-ten/), and the [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-18 | Benjie Velarde | Added the release candidate flow and routine releases to the open decisions, and listed the standards still to be written |
| 0.3 | 2026-12-23 | Benjie Velarde | Added release management, requirements and design, and test data. Ranked the OLG procedures above the standards. Removed test and UAT data from the planned standards |
