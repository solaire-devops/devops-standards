# OLG DevOps Standards

The single source of truth for the coding standards, development practices, and governance of the OLG DevOps team. It is also the first place a new developer should look when joining the team.

Every document lives in Git, so changes are proposed through pull requests, reviewed, versioned, and traceable. Each document's history shows when a rule changed and why.

## Purpose

- **Document** the standards the team agrees to follow: coding conventions, CI/CD, infrastructure as code, security, and more.
- **Govern** how those standards are proposed, reviewed, approved, changed, and retired.
- **Version** every change, so teams can tell which version of a standard applied at a given point in time.
- **Onboard** new developers with a clear path from first day to first merged change.

## Audience

| Reader | Start here |
| --- | --- |
| New team member | [Onboarding](docs/onboarding/README.md) |
| Developer looking up a rule | [Standards](docs/standards/README.md) |
| Anyone proposing or changing a standard | [Governance](docs/governance/README.md) and [CONTRIBUTING.md](CONTRIBUTING.md) |
| Reviewer or approver | [Governance](docs/governance/README.md) |

## Repository layout

```
.
├── README.md                  This file
├── CONTRIBUTING.md            How to propose changes to a document
├── CHANGELOG.md               Release history of the standards as a whole
├── docs/
│   ├── onboarding/            Getting-started guides and the developer workflow
│   ├── standards/             Coding and engineering standards
│   ├── governance/            How standards are owned, changed, and enforced
│   ├── decisions/             Decision records explaining why we chose what we chose
│   └── templates/             Templates for standards, decisions, exceptions, pull requests, new repositories
└── .gitignore
```

### Standards (`docs/standards/`)

Normative documents describing what the team does. Start with the [index](docs/standards/README.md).

| Area | Documents |
| --- | --- |
| Every repository | [General](docs/standards/general.md), [Version control and review](docs/standards/version-control.md), [Testing](docs/standards/testing.md), [Security and privacy](docs/standards/security.md) |
| Languages and frameworks | [TypeScript](docs/standards/typescript.md), [React](docs/standards/react.md), [NestJS](docs/standards/nestjs.md), [Python](docs/standards/python.md), [Web front end](docs/standards/web-frontend.md) |
| Data and APIs | [Data and API design](docs/standards/data-and-api.md), [Test data](docs/standards/test-data.md) |
| Requirements and design | [Requirements and design](docs/standards/requirements-and-design.md) |
| Operations | [Infrastructure as code](docs/standards/infrastructure-as-code.md), [CI/CD](docs/standards/ci-cd.md), [Change management](docs/standards/change-management.md), [Release management](docs/standards/release-management.md), [Cloud access](docs/standards/cloud-access.md), [Containers](docs/standards/containers.md), [Observability](docs/standards/observability.md), [Scripting](docs/standards/scripting.md) |

The standards are generic. They name no internal project, folder layout, or product, so they can be adopted by any repository the team owns. Proposed defaults that need a team decision are listed under [Open decisions](docs/standards/README.md#open-decisions).

### Governance (`docs/governance/`)

Describes who owns the standards, how exceptions are granted, how compliance is checked, and the review cadence. The [OLG procedure alignment](docs/governance/olg-procedure-alignment.md) maps each OLG IT procedure to the standards that implement it.

### Decisions (`docs/decisions/`)

Short decision records that capture the context and reasoning behind a standard, so future readers understand why it exists before they propose changing it.

## Versioning

The repository is versioned with [Semantic Versioning](https://semver.org/). Releases are Git tags (for example `v1.2.0`) and are summarised in [CHANGELOG.md](CHANGELOG.md).

| Change | Version bump | Example |
| --- | --- | --- |
| Rule added, removed, or changed in a way that requires teams to act | **Major** | New mandatory branching model |
| New standard or guidance added, or an existing rule clarified without changing its meaning | **Minor** | New logging standard |
| Typo, formatting, or link fixes | **Patch** | Fixed broken link |

Each document also carries a small metadata header (status, owner, last reviewed). See the [standard template](docs/templates/standard-template.md).

Document status values:

- `Draft`: under discussion, not yet in force.
- `Active`: approved and in force.
- `Deprecated`: being phased out. The document names its replacement.

## Working with this repository

1. Clone the repository and create a branch from `main`:
   ```
   git switch -c docs/<short-description>
   ```
2. Edit or add Markdown files. Use the templates in [docs/templates/](docs/templates/).
3. Open a pull request. Reviewers and approvers are described in [Governance](docs/governance/README.md).
4. Once merged, the change is recorded in [CHANGELOG.md](CHANGELOG.md) and included in the next tagged release.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Status

The first set of standards is written and is in `Draft` for team review. Documents marked `Draft` are not yet in force. Onboarding and governance have TODOs the team still needs to fill in.

## Ownership

Maintained by the OLG DevOps team. Questions and proposals should go through a pull request or an issue in this repository.
