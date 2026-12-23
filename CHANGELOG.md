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

- Release management standard (from OLG-IT-PRC-025): the change chain, the release readiness checklist, known issues, the freeze calendar, release notes, and the Post-Implementation Review.
- Requirements and design standard (from OLG-IT-PRC-026): what each change type needs, acceptance criteria, the technical design, duplicate-processing design statements, decision records for material decisions, and Architecture Review.
- Test data standard (from OLG-IT-PRC-020): synthetic data by default, the sourcing order, masking by data type, in-flight masking, 90-day retention including snapshots, refresh authorization, and the outbound communication block.
- CI/CD standard: the environment estate with staging, environment separation, the Deployment Record, bake time, gate bypass as a security exception, transitional arrangements, and measures (from OLG-IT-PRC-024 v1.2).
- Version control standard: the repository register and classes, a branch protection baseline, two administrators, repository access limits, and the reviewer's checklist (from OLG-IT-PRC-023 v1.2).
- Data and API standard: production database changes, with the Database Change Record, risk classes, script review, execution, reconciliation, and emergency changes (from OLG-IT-PRC-021 v1.2).
- Testing standard: automated coverage of every acceptance criterion, test types by change, OLG-specific coverage, business acceptance, defects and known issues, and deployment verification (from OLG-IT-PRC-022 v1.2).
- Governance: an alignment map from each OLG procedure to the standards that implement it, with the open items, the OLG role names, and the exception route for a procedure's controls.

### Changed

- Standards precedence: the OLG IT policies and procedures rank above everything else in the repository.
- Change management: the CAB authorizes a normal change, a Significant Release is never a routine release, and the urgent business type and routine releases wait until the OLG change management policy provides for them. Emergency changes are documented within 24 hours.
- CI/CD: the container image scan blocks on any high or critical finding. The full DAST scan is monthly and before a Significant Release, and runs only on synthetic data.
- Cloud access: access is removed within 24 hours, vendor access lasts at most 90 days, and staging is handled like UAT.
- Vulnerability management: a security finding is never a known issue, and an SBOM is required for every release.
- Planned standards: test and UAT data is no longer planned, because it is written.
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
