# Governance

How the OLG DevOps standards are owned, changed, and enforced.

> Status: Draft, version 0.4. Source: `docs/governance/README.md`. The team should confirm the roles, thresholds, and cadences below, which are proposed defaults.

## Roles

| Role | Responsibility |
| --- | --- |
| **Maintainers** | Review and merge changes, cut releases, keep this repository healthy |
| **Standard owner** | Named in each document's header. Accountable for its accuracy and review cadence |
| **Contributors** | Any team member. Anyone can propose a change |

Those roles own this repository and its documents. Decisions about production, access, and security belong to the roles named in the standards, so every document uses one name for each of them:

| Role | Named in | Accountable for |
| --- | --- | --- |
| DevOps lead | [cloud-access.md](../standards/cloud-access.md#responsibilities), [change-management.md](../standards/change-management.md#approval) | Production deployments and pipelines, technical approval of changes, access requests |
| DevSecOps lead | [vulnerability-management.md](../standards/vulnerability-management.md#roles), [cloud-access.md](../standards/cloud-access.md#responsibilities) | Security findings, scanner configuration, and how the security rules are met |
| Cyber Security Manager | [security.md](../standards/security.md#reporting-a-problem), [vulnerability-management.md](../standards/vulnerability-management.md#roles) | Organization security policy, escalations, and the risk in high and critical findings |
| IT Director | [cloud-access.md](../standards/cloud-access.md#responsibilities), [change-management.md](../standards/change-management.md#emergency-changes) | Fallback approver when a lead is unavailable, and the escalation point in this document |

One person may hold more than one role. Nobody approves their own request in any of them. A document that needs a role missing from this table adds it here first.

## OLG procedures

The OLG IT policies and procedures rank above these standards. A standard never loosens one. Where a standard and a procedure disagree, the procedure wins, and the standard is corrected in the next pull request. [OLG procedure alignment](./olg-procedure-alignment.md) shows which procedure each standard implements, and what is still open.

### Role names

The procedures use some role names that differ from the ones above. The standards use one name for each role.

| In the OLG procedures | In these standards |
| --- | --- |
| Director, OLG IT & Security | IT Director |
| DevOps Lead | DevOps lead |
| Security Engineering Lead, and Cybersecurity or Dev Sec Ops | DevSecOps lead |
| IT Security (GRC) | The GRC function: sampling, the registers, and the metrics |
| DevOps / IT Operations | The DevOps team |
| Change Manager, Release Manager, Change Tester, Technical Lead, Product Owner, Tech Support | The same names. They are delivery roles defined in [release-management.md](../standards/release-management.md#roles) and [testing.md](../standards/testing.md) |

### Exceptions to a control in a procedure

A rule in a standard that implements a control in an OLG procedure can't be excepted under the table in [Granting one](#granting-one). The exception follows the OLG exception route instead.

1. The IT Director approves it. Internal Compliance co-approves where there is a compliance, fraud, or regulatory dimension, and the Data Protection Officer where personal data is involved.
2. It is recorded in the OLG IT Exception Register with its compensating controls and an expiry date: **three months** for a security, access, or integrity control, **six months** otherwise.
3. One renewal is allowed on the same approval. A second renewal needs a remediation plan.
4. A lapsed exception is a control failure, and is reported in the monthly metrics.
5. A **gate bypass** is always a security-control exception, and is also recorded on the Deployment Record. See [ci-cd.md](../standards/ci-cd.md#pipeline-principles).

Keep the record here too, from the [exception record template](../templates/exception-record-template.md), so code and record can be found from each other.

## Contacts

| Role | Contact | Responsible for |
| --- | --- | --- |
| DevSecOps team | *TODO: shared DevSecOps mailbox* | First contact for security reports. Triage, containment, and secret rotation |
| Cyber Security Manager | *TODO: shared mailbox or channel* | Escalation for confirmed incidents and personal-data exposure. Owns security policy |
| DevOps team | *TODO: shared DevOps mailbox or channel* | Maintains these standards and this repository |

Report security problems to the shared DevSecOps mailbox, never to an individual. Individual email addresses aren't recorded here, so reports don't depend on one person's availability and the table doesn't go stale when people change roles.

**These three entries are the last gap before [security.md](../standards/security.md#reporting-a-problem) is actionable, so they come first.** The DevOps lead supplies the mailboxes or channel names and records them here before the next release. Until they are published, report a suspected vulnerability, leaked secret, or personal-data exposure directly to the DevSecOps lead or the DevOps lead, in person or in the team's chat channel; either escalates as described above. Delete the interim route when the entries are filled in.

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
| New or retired standard | IT Director and all maintainers |
| Exception to a rule or a standard | See [Exceptions](#exceptions) |

## Exceptions

A team that can't comply with a standard may request an exception. An exception is a recorded risk decision with an end date, so it never becomes the way the team works by accident.

### What can be excepted

An exception covers one rule in one document, or a whole standard for one team or system. It applies to one repository, system, or environment, never to the organization. A change to a production role or a network path is not an exception: it needs the approval set out in [cloud-access.md](../standards/cloud-access.md#roles-by-user-type-and-environment) and [change-management.md](../standards/change-management.md#approval).

### Recording one

1. Break the rule in the smallest scope possible. See [Exceptions](../standards/README.md#exceptions) in the standards index.
2. Create a record in [decisions](../decisions/) from the [exception record template](../templates/exception-record-template.md), and add it to the [decision index](../decisions/README.md). A request that lives only in a chat thread or an email isn't an exception.
3. Name the record's id in the pull request, and next to any [suppression](../standards/general.md#suppressions) the exception relies on, so code and record can be found from each other.

### Granting one

| Exception to | Granted by | Expires within |
| --- | --- | --- |
| One rule in one document | The standard owner and one maintainer | 6 months |
| A whole standard, for one team or system | The standard owner, two maintainers, and the IT Director | 6 months |
| A rule that protects security, privacy, or production access | The grantors in the row above that applies, and the Cyber Security Manager | 3 months |

The grantor MUST NOT be the requester. The record states what is excepted, why, the risk, the compensating controls, an owner, and an expiry date.

### Renewing and expiring

- An exception is renewed once, by a new record that supersedes the old one and cites the evidence that it is still needed. A second renewal also needs the IT Director and a remediation plan.
- At expiry the rule applies again. An exception that lapses without renewal is a rule being broken, and is raised like any other gap in [Compliance](#compliance).
- When an exception ends, set its status to `Expired` if it lapsed, or `Superseded by NNNN` if a new record replaced it.
- If three teams need the same exception, change the standard instead. See [Changing a standard](../standards/README.md#changing-a-standard).

### Exceptions for a finding

An exception for a vulnerability finding is granted and expires under the rules in vulnerability-management.md, not the table above: the DevSecOps lead or the Cyber Security Manager approves it by severity, and it expires in 90 or 30 days. The renewal limit in [Renewing and expiring](#renewing-and-expiring) applies too, with the renewal recorded in the tracker instead of as a new decision record. Its record lives in the work tracker with the other findings, because it is triaged, closed, and reported there. See [vulnerability-management.md](../standards/vulnerability-management.md#exceptions).

### Transition plans

An exception is the wrong tool for a standard that can't be met because the authority to meet it sits somewhere else, for example an AWS account or a pipeline that a vendor controls. The limits above (3 or 6 months, renewed once) are shorter than a change of ownership that needs procurement and legal work, so a chain of exceptions would lapse before the work finishes, or be renewed without end.

A **transition plan** covers that case. It is a decision record that names the standards affected, the system, and an end date, with dated milestones and an owner for each. [0003. Operating model for production control](../decisions/0003-operating-model-for-production-control.md) is where the first one will be drawn.

1. The IT Director approves it, and the Cyber Security Manager approves the parts that affect security, privacy, or production access. The requester and the owners don't approve it.
2. Each gap that the plan covers still gets an exception record with compensating controls, so the risk is visible. The exception's expiry follows the plan's next milestone, and a renewal is allowed while the plan is on track, without counting against the limit above.
3. A plan is reviewed every quarter against its milestones. A missed milestone is reported to the IT Director, and the plan is either re-approved with a new date and a reason, or the exceptions it covers lapse under the normal rules.
4. A plan has one end date, at most 12 months away. A plan that needs a second year is a finding for the IT Director, not a renewal.
5. When the last milestone is met, the plan and the exceptions it covered are set to `Expired` or `Superseded`, and the standards apply in full.

## Compliance

A standard is real only if something checks it. Each standard's **Compliance** table says how its own rules are held; this section sets the cadence, the owner, and the record for all of them.

| Layer | What is checked | When | Owner | Record |
| --- | --- | --- | --- | --- |
| Automated | Every rule tagged **[automated]**, in each repository's pipeline | Every pull request | The repository's maintainers | The checks on the pull request |
| Sampling | Rules tagged **[review]**, and each standard's Compliance table | Quarterly | Maintainers, with the standard owner | A short note in the work tracker |
| Full review | The whole document, its `Last reviewed` date, and its live exceptions | Annually | Standard owner | The document header and revision history |

Some checks already run on their own cadence and aren't repeated here: the monthly vulnerability report and weekly rescan in [vulnerability-management.md](../standards/vulnerability-management.md#reporting), the quarterly access review and monthly credential report in [cloud-access.md](../standards/cloud-access.md#granting-reviewing-and-removing-access), and the monthly match of deployments to approved change requests in [change-management.md](../standards/change-management.md#compliance).

1. A check that finds a gap raises a work item with an owner and a date.
2. The standard owner decides whether the fix is a change to the code, an exception, or a change to the standard.
3. Non-compliance that is neither fixed nor excepted is escalated to the IT Director.
4. A rule that no tool checks, no reviewer blocks, and nobody follows is deleted rather than left in the document. See [Changing a standard](../standards/README.md#changing-a-standard).

The sampling and full-review cadence are proposed defaults for the team to confirm.

## Review cadence

Each standard is reviewed at least once a year, as the third layer in [Compliance](#compliance) requires. The `Last reviewed` date in the document header and the [standards index](../standards/README.md) are updated at each review, even when nothing changes.

## Versioning

Releases follow Semantic Versioning, described in the [README](../../README.md#versioning).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-10 | Benjie Velarde | Defined who grants an exception, what it records, and when it expires. Described how compliance is checked, with a cadence and an owner for each layer. Listed the roles the standards name, and made the IT Director the approver for a new or retired standard. Marked the contact entries as the gap that blocks security reporting, with an interim route until they are filled in |
| 0.3 | 2026-12-18 | Benjie Velarde | Added transition plans: when a standard can't be met because authority sits elsewhere, the IT Director approves a plan with dated milestones and one end date, instead of a chain of exceptions that would lapse first |
| 0.4 | 2026-12-23 | Benjie Velarde | Added how the OLG procedures rank above the standards, the role names they use, and the exception route for a control that a procedure sets: IT Director approval, the OLG IT Exception Register, three or six months, and a remediation plan for a second renewal |
