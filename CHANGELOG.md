# Changelog

All notable changes to the OLG DevOps standards are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/) as described in the [README](README.md#versioning).

## [Unreleased]

### Added

- Initial repository structure: onboarding, standards, governance, decisions, and templates.
- README, contributing guide, and document templates.
- Draft engineering standards, generalised from two internal projects: general, version control, testing, security, data and API, TypeScript, React, NestJS, Python, web front end, infrastructure as code, CI/CD, containers, observability, and scripting.
- Developer workflow guide and an expanded onboarding reading order.
- Pull request template and project baseline templates.
- Document versions, `Source` rows, and revision history tables for standards and governance documents.
- Publishing to Confluence guidance in CONTRIBUTING.md.
- Draft change management standard: change types, change requests, approval, deployment, emergency changes, and access to production.
- Draft cloud access standard: AWS roles per user type in UAT and production, pipeline roles, on-request and break-glass access, and guardrails.
- Diagrams of the production change process and the routes into production, embedded in the change management and cloud access standards.
- Diagram of the path from pull request to production, embedded in the CI/CD standard.
- CI/CD standard: one table of quality and security gates by stage, dynamic analysis (DAST) against UAT, and test coverage reported rather than gated.
- Decision record 0002, dynamic application security testing (Proposed): OWASP ZAP baseline scan on every release and a scheduled full scan, against UAT only.
- Version control standard: application code repositories must keep protected `main` and `develop` branches. Documentation-only repositories may omit `develop`.
- Version control standard: when to rebase and when to merge to bring a branch up to date, with worked examples.
- Version control standard: merge methods by pull request type. Release pull requests and back-merges after a hotfix use a merge commit. Added a branching model diagram.
- Draft vulnerability management standard: finding sources, triage, severity, remediation deadlines, exceptions, tracking, reporting, and SBOM. Added a process diagram.
- Decision record 0001, change management tool (Proposed): Jira Service Management Standard with a pipeline gate now, and a quote for Premium.
- Decision record 0003, operating model for production control (Proposed): who controls and accesses what, with the vendor or an internal team as the Development team, and a phased transition from today. For discussion.
- Exception record template: what is excepted, why, risk, compensating controls, expiry, and the review at expiry. Statuses are `Proposed`, `Accepted`, `Rejected`, `Expired`, and `Superseded by NNNN`.
- Decision index: exception records are kept here, with an expiry date. `Expired` applies to exceptions only; a refused request is `Rejected`, as for any decision.
- Decision record 0004, release candidate flow and production gate integrity (Proposed): a release candidate tag triggers UAT, `main` only receives an accepted candidate, the production run checks the change request, and the people who build a change can't alter the gate alone.
- CI/CD standard: release candidates, the production gate, post-deployment checks and rollback, and gate integrity (code owners, no bypass, environment secrets, allowed actions).
- Change management standard: urgent business change type, and routine releases that pass every gate as a pre-approved standard change.
- Cloud access standard: how production reads the UAT artifact across accounts, and more service control policies.
- Governance: transition plans, for standards that can't be met because authority sits elsewhere.
- Standards index: a list of planned standards (incident response, backup and recovery, logging and audit retention, secrets rotation, repository settings, test and UAT data, rule identifiers).

### Changed

- Governance: named who grants an exception to a rule or a standard, what it records, and when it expires, so the exception route every standard points to now resolves.
- Governance: described how compliance is checked, in an automated, a quarterly sampling, and an annual review layer, with an owner and a record for each.
- Governance: listed the roles the standards name, so each document uses one name for each role. The IT Director, not "team lead", approves a new or retired standard.
- Governance: marked the three contact entries as the last gap before security reporting works, and added an interim route until the mailboxes are published.
- Governance: a finding exception is granted and expires under the vulnerability management standard, and its record stays in the work tracker.
- Vulnerability management: a renewal needs a fresh approval and evidence it is still needed. An exception is renewed once, and a second renewal needs the IT Director.
- Version control standard: releases go through a `release/` branch and release candidate tags, with the final tag on the accepted commit. Branch protection applies to administrators and requires code owners for pipeline files. Tags are never moved.
- CI/CD standard: the required check must fail on a skipped job, and gates block on severity, with reachability decided in triage.
- Cloud access standard: the production role is limited to the deployment workflow and the immutable repository ID. The Cyber Security Manager reviews the DevOps leads' access. Break-glass is tested yearly and rotated after use.
- Vulnerability management: remediation deadlines run from the day a finding is first raised, not from triage. Base images are rebuilt at least monthly.
- Security standard: high and critical advisories block regardless of reachability.
