# OLG Procedure Alignment

How the standards in this repository relate to the OLG IT procedures, and what is still open.

> Status: Draft, version 0.1. Source: `docs/governance/olg-procedure-alignment.md`. Owner: OLG DevOps team. Last reviewed: 2026-12-23.

## Purpose

The OLG IT procedures are the authority. These standards say how the DevOps team meets them in practice. This page is the map between the two, so a reviewer or auditor can go from a procedure to the rule that implements it, and so a change to a procedure shows which standards to revisit. See [OLG procedures](./README.md#olg-procedures) for how the two rank.

## Procedures covered

All seven are at version 1.2, and were read in December 2026.

| Procedure | Subject | Implemented by |
| --- | --- | --- |
| OLG-IT-PRC-020 | Test Data Management & Data Masking | [test-data.md](../standards/test-data.md), with [security.md](../standards/security.md#personal-data) |
| OLG-IT-PRC-021 | Database Change & Schema Migration | [data-and-api.md](../standards/data-and-api.md#production-database-changes) |
| OLG-IT-PRC-022 | Application Testing, UAT & Business Acceptance | [testing.md](../standards/testing.md) |
| OLG-IT-PRC-023 | Source Code & Repository Management | [version-control.md](../standards/version-control.md), with [cloud-access.md](../standards/cloud-access.md#granting-reviewing-and-removing-access) |
| OLG-IT-PRC-024 | Environment Management & CI/CD Pipeline | [ci-cd.md](../standards/ci-cd.md), with [cloud-access.md](../standards/cloud-access.md) |
| OLG-IT-PRC-025 | Release Management & Post-Implementation Review | [release-management.md](../standards/release-management.md), with [change-management.md](../standards/change-management.md) |
| OLG-IT-PRC-026 | Requirements, Design & Architecture Review | [requirements-and-design.md](../standards/requirements-and-design.md) |

Policies that these procedures hang from (OLG-IT-POL-001, 002, 003, 006, 007, 008, 011, 013, 015, 021, and 022) were not available when this was written. Where a standard needs one of them, it names it and defers to it.

## Statement by statement

### PRC-024 Environments and CI/CD

| Requirement | Where |
| --- | --- |
| PS-01 separation by network, identity, and credential | [ci-cd.md Environment separation](../standards/ci-cd.md#environment-separation) |
| PS-02 promotion through the defined path only | [ci-cd.md Environments and promotion](../standards/ci-cd.md#environments-and-promotion) |
| PS-03 one artifact, never rebuilt | [ci-cd.md Pipeline principles](../standards/ci-cd.md#pipeline-principles), [Release candidates](../standards/ci-cd.md#release-candidates) |
| PS-04 no standing deployment rights for developers | [ci-cd.md](../standards/ci-cd.md#environments-and-promotion), [cloud-access.md](../standards/cloud-access.md#roles-by-user-type-and-environment) |
| PS-05 service identities, secrets in the vault | [ci-cd.md](../standards/ci-cd.md#pipeline-principles) |
| PS-06 a Deployment Record for every production deployment | [ci-cd.md Deployment record](../standards/ci-cd.md#deployment-record) |
| PS-07 pipeline definitions reviewed like code | [ci-cd.md Gate integrity](../standards/ci-cd.md#gate-integrity) |
| PS-08 environment access by role, recertified | [cloud-access.md](../standards/cloud-access.md#granting-reviewing-and-removing-access) |
| PS-09 no outbound messages or live endpoints from non-production | [ci-cd.md](../standards/ci-cd.md#environment-separation), [test-data.md](../standards/test-data.md#outbound-communication) |
| PS-10 the production gate fails closed | [ci-cd.md Production gate](../standards/ci-cd.md#production-gate) |
| The hardening baseline | [ci-cd.md GitHub Actions](../standards/ci-cd.md#security) and [Gate integrity](../standards/ci-cd.md#gate-integrity) |
| The named gate table, DAST cadence, and the ban on DAST in production | [ci-cd.md Quality and security gates](../standards/ci-cd.md#quality-and-security-gates), [Dynamic analysis](../standards/ci-cd.md#dynamic-analysis) |
| Health, bake time, and rollback | [ci-cd.md After the deployment](../standards/ci-cd.md#after-the-deployment) |

### PRC-023 Repositories

| Requirement | Where |
| --- | --- |
| PS-01 register, owner, classification | [version-control.md Repositories](../standards/version-control.md#repositories) |
| PS-02 to PS-06 protected branches, independent approval, stale approvals, checks, no bypass | [version-control.md Branch protection baseline](../standards/version-control.md#branch-protection-baseline) |
| PS-07 no secrets, scanning on every push | [ci-cd.md gates](../standards/ci-cd.md#quality-and-security-gates), [security.md](../standards/security.md#secrets) |
| PS-08 named accounts, least privilege, recertified, revoked in 24 hours | [version-control.md Repository access](../standards/version-control.md#repository-access), [cloud-access.md](../standards/cloud-access.md#granting-reviewing-and-removing-access) |
| Code review conduct and the reviewer's checklist | [version-control.md Code review](../standards/version-control.md#code-review), [pull request template](../templates/pull-request-template.md) |

### PRC-020, 021, 022, 025, and 026

| Procedure | Where |
| --- | --- |
| PRC-020 PS-01 to PS-09 | [test-data.md](../standards/test-data.md) |
| PRC-021 PS-01 to PS-08, the classes, the review checklist, emergency changes | [data-and-api.md Production database changes](../standards/data-and-api.md#production-database-changes) |
| PRC-022 PS-01 to PS-09, OLG-specific coverage, UAT, defects, deployment verification | [testing.md](../standards/testing.md#test-types-by-change) |
| PRC-025 PS-01 to PS-08, the change chain, readiness, freezes, release notes, PIR | [release-management.md](../standards/release-management.md) |
| PRC-026 PS-01 to PS-09, the threshold table, ADRs, Architecture Review | [requirements-and-design.md](../standards/requirements-and-design.md) |

## Where a standard goes further than a procedure

These are deliberate. The standard is stricter, so it can't conflict.

| Topic | Procedure | Standard |
| --- | --- | --- |
| Dependency findings | PRC-024 gates on a high or critical finding in a *reachable* dependency | [ci-cd.md](../standards/ci-cd.md#quality-and-security-gates) blocks on severity, and a person records unreachability in triage |
| Production run | PS-10 names four checks | The standard adds a fifth, that the run starts from `main` or the final tag |
| Access recertification | Six months standard, three months administrator | One quarterly review for all |
| Required status checks | One aggregating check | The aggregator also fails on a skipped job |

## Open items

These need a decision from the people who own the OLG policies. Until then, the standards take the cautious reading, which is noted next to each.

| # | Item | What the standards do now |
| --- | --- | --- |
| 1 | **Urgent business changes.** [Decision 0003](../decisions/0003-operating-model-for-production-control.md) proposes a one-approver route. PRC-025 knows only CAB authorization and the emergency route | The route is marked **[target]** in [change-management.md](../standards/change-management.md#change-types), and isn't available until OLG-IT-POL-011 provides for it |
| 2 | **Routine releases as standard changes.** The same question for a release that passes every gate | Marked **[target]**, and a Significant Release is never routine |
| 3 | **Remediation deadlines.** OLG-IT-POL-008 sets them. The 48-hour, 7, 30, 90, and 180-day values here are the team's proposal | [vulnerability-management.md](../standards/vulnerability-management.md#scope) says POL-008 wins. Compare the two |
| 4 | **Role mapping.** The Security Engineering Lead in PRC-023 is treated as the DevSecOps lead | [Role names](./README.md#role-names). Confirm against the role designation memorandum |
| 5 | **Staging accounts.** PRC-024 defines a staging environment. The cloud access standard covered only UAT and production | Staging is handled like UAT in [cloud-access.md](../standards/cloud-access.md#scope). Confirm the account structure |
| 6 | **Container image scan.** PRC-024 fails on any high or critical finding. The earlier standard excluded those without a fix | The standard now follows PRC-024. A finding with no fix yet is recorded as a decision or an exception, so the gate isn't permanently red |
| 7 | **Approval matrix.** The matrix is in POL-011 Section 11, which wasn't available | [change-management.md](../standards/change-management.md#approval) keeps the three sign-offs, and names the CAB as the authorizer. Check against POL-011 |
| 8 | **Provenance attestation and a pipeline-enforced freeze** aren't supported by the platform yet | Both are transitional in [ci-cd.md](../standards/ci-cd.md#transitional-arrangements) |
| 9 | **Diagrams.** The pipeline and branching diagrams still show the order before the release candidate flow | The text wins. Redraw them, and add staging |

## Keeping this current

1. When a procedure is revised, read its change history first, and update the standards in the same release.
2. Add a row to the table above for each new procedure, and set the version it was last read at.
3. Close an open item here when the owner decides it, and record the outcome in the standard it affects.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-23 | Benjie Velarde | Initial draft, from the review of OLG-IT-PRC-020 to PRC-026 at version 1.2 |
