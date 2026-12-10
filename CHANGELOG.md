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
