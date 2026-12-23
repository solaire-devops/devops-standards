# Onboarding

Welcome to the OLG DevOps team. This guide takes you from your first day to your first merged change.

> Status: Draft. Sections marked *TODO* are to be filled in by the team.

## Before you start

- [ ] Access to source control, with team membership confirmed
- [ ] Access to the CI/CD platform
- [ ] Access to cloud accounts and environments (non-production first)
- [ ] Access to team communication channels and the on-call schedule
- [ ] A working development machine (see [Tooling](#tooling))

*TODO: link to the access request process.*

## Reading order

Read these in order. The first three take about an hour. Skim the rest, then come back to the ones for your stack.

1. [Developer workflow](./developer-workflow.md): the path from work item to production.
2. [Engineering standards overview](../standards/README.md): what exists and how to read the rules.
3. [General standards](../standards/general.md): the rules every repository follows.
4. [Version control](../standards/version-control.md): branches, commits, pull requests, and review.
5. [Security and privacy](../standards/security.md): what you must never do.
6. [Testing](../standards/testing.md).
7. Your stack: [TypeScript](../standards/typescript.md), [React](../standards/react.md), [NestJS](../standards/nestjs.md), [Python](../standards/python.md), [web front end](../standards/web-frontend.md), [data and APIs](../standards/data-and-api.md).
8. Delivery: [requirements and design](../standards/requirements-and-design.md), [test data](../standards/test-data.md), [change management](../standards/change-management.md), [release management](../standards/release-management.md).
9. Operations: [infrastructure as code](../standards/infrastructure-as-code.md), [CI/CD](../standards/ci-cd.md), [containers](../standards/containers.md), [observability](../standards/observability.md), [scripting](../standards/scripting.md).
10. [Governance](../governance/README.md): how decisions get made and how exceptions work, and how the standards relate to the OLG procedures.

## First week

1. Work through the reading order above.
2. Set up your tools and clone this repository and your team's main repositories.
3. Meet your onboarding buddy and walk through a recent change from branch to production.
4. Make a small improvement to a document in this repository and open a pull request. This is the quickest way to learn the workflow.
5. Review someone else's pull request, with your buddy alongside, using the [review checklist](../standards/version-control.md#review-checklist).

## Tooling

Confirm the exact versions with your buddy. Typical tooling for the team's stacks:

| Area | Tools |
| --- | --- |
| Source control | Git, GitHub CLI |
| Editor | An editor that supports `.editorconfig`, with ESLint, Prettier, and Ruff extensions |
| JavaScript and TypeScript | A current Node LTS release and the repository's package manager |
| Python | A supported Python 3 release, `ruff`, `pytest` |
| Containers | A container runtime and Compose |
| Infrastructure | Terraform, the cloud CLI, `tflint` |
| Quality | `pre-commit`, `shellcheck`, `hadolint` |

*TODO: list required versions and link to setup scripts.*

On Windows, read the [Windows pitfalls](../standards/general.md#windows-pitfalls) first. They explain line endings, byte order marks, and case-insensitive file names.

## How we work

- Branch from `develop`, keep changes small, and open a pull request. See [Developer workflow](./developer-workflow.md).
- Commit messages follow Conventional Commits. See [Commits](../standards/version-control.md#commits).
- Standards are checked by tools where possible and by reviewers otherwise. See [How to read the rules](../standards/README.md#how-to-read-the-rules).
- *TODO: summarise the deployment process and the incident and on-call process.*

## Where to get help

*TODO: team channel, mailbox, and escalation contacts.*

## Checklist: you are onboarded when

- [ ] You have merged a pull request
- [ ] You have reviewed someone else's pull request
- [ ] You have read the standards for your stack
- [ ] You know how to report a security problem
- [ ] You know who to ask when you're stuck
