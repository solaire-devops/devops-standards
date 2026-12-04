# Governance

How the OLG DevOps standards are owned, changed, and enforced.

> Status: Draft, version 0.1. Source: `docs/governance/README.md`. The team should confirm the roles and thresholds below, which are proposed defaults.

## Roles

| Role | Responsibility |
| --- | --- |
| **Maintainers** | Review and merge changes, cut releases, keep this repository healthy |
| **Standard owner** | Named in each document's header. Accountable for its accuracy and review cadence |
| **Contributors** | Any team member. Anyone can propose a change |

## Contacts

| Role | Contact | Responsible for |
| --- | --- | --- |
| DevSecOps team | *TODO: shared DevSecOps mailbox* | First contact for security reports. Triage, containment, and secret rotation |
| Cyber Security Manager | *TODO: shared mailbox or channel* | Escalation for confirmed incidents and personal-data exposure. Owns security policy |
| DevOps team | *TODO: shared DevOps mailbox or channel* | Maintains these standards and this repository |

Report security problems to the shared DevSecOps mailbox, never to an individual. Individual email addresses aren't recorded here, so reports don't depend on one person's availability and the table doesn't go stale when people change roles.

Keep this table current. Other documents link here instead of naming contacts.

## Proposing a change

1. Discuss in an issue or draft pull request.
2. For new rules or rule changes, add a decision record from the [template](../templates/decision-record-template.md).
3. Open a pull request. See [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Approval

Proposed defaults:

| Change | Approval required |
| --- | --- |
| Typo, formatting, or link fix | One maintainer |
| Clarification | One maintainer and the standard owner |
| New or changed rule | Standard owner and at least two maintainers, after a review period of at least five business days |
| New or retired standard | Team lead and all maintainers |

## Exceptions

A team that can't comply with a standard may request an exception. The request records what is being excepted, why, the risk, the compensating controls, and an expiry date. Exceptions are recorded in [decisions](../decisions/) and reviewed at expiry.

*TODO: define who grants exceptions.*

## Compliance

*TODO: describe how compliance is checked, for example linters, pipeline checks, and periodic reviews.*

## Review cadence

Each standard is reviewed at least once a year. The `Last reviewed` date in the document header and the [standards index](../standards/README.md) are updated at each review, even when nothing changes.

## Versioning

Releases follow Semantic Versioning, described in the [README](../../README.md#versioning).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
