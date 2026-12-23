# Release Management Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/release-management.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every release to production, whether it carries one change or many, and the freeze calendar that governs when releases may proceed |
| **Last reviewed** | 2026-12-23 |
| **Related** | [change-management.md](./change-management.md), [ci-cd.md](./ci-cd.md), [testing.md](./testing.md), [data-and-api.md](./data-and-api.md#production-database-changes), [vulnerability-management.md](./vulnerability-management.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

Change management governs one change. Release management governs the bundle of changes that go out together, and the window they go out in. It also defines the Post-Implementation Review (PIR), which is how the team learns whether its release gates catch things.

It implements OLG-IT-PRC-025. Where the two differ, the procedure wins.

## Scope

Every release to production, and the freeze calendar. Deployment itself is in [ci-cd.md](./ci-cd.md#production-gate).

A **Significant Release** carries a High Risk or Balance-Affecting change, a material feature, or a change to a Critical system. Balance-Affecting and High Risk are the database classes in [data-and-api.md](./data-and-api.md#production-database-changes). A Critical system is one classified Critical under the OLG asset criticality model.

## Standard

Keywords and tags follow [how to read the rules](./README.md#how-to-read-the-rules).

### Roles

| Role | Responsibility |
| --- | --- |
| Release Manager | Named for every release. Owns scope, window, readiness checklist, release notes, and the PIR |
| Technical Lead | Approves that the work is technically ready before it is raised as a change |
| Product Team | Raises the change request once the technical lead has approved |
| Tech Support | Logs the ticket, collects the risk assessment, test validation, and code security assessment, notifies the business, and confirms the documentation is complete before closure |
| Change Manager | Maintains the freeze calendar, confirms the approval path, and chairs the Change Advisory Board (CAB) |
| Product Owner | Gives business acceptance, and the communication plan for player-visible change |
| DevOps | Confirms the artifact digest, gate results, rollback, and operational readiness |
| Cybersecurity | Confirms the security gates are met and that no security finding is carried as a known issue |
| IT Security (GRC) | Samples releases quarterly and reports the measures |

### The change chain

A change reaches a release through these steps. Each is a separate gate, and none replaces another.

| Step | Owner | What it establishes |
| --- | --- | --- |
| Technical lead approval | Technical Lead | The work is technically complete. This gate is upstream of change control and doesn't authorize anything |
| Change request raised | Product Team | The business needs the change deployed |
| Ticket logged | Tech Support | The controlled record: activity plan, rollback plan, and risk assessment, plus test or UAT evidence and the code security assessment |
| Change authorization | CAB, or the approvers named for an emergency change | The change is approved to deploy |
| Release readiness | Release Manager | The release is ready. See [Release readiness](#release-readiness) |
| Deployment | DevOps | See [ci-cd.md](./ci-cd.md#production-gate) |
| Closure | Tech Support and Change Manager | Deployment result, post-validation result, and complete documentation |

A change that is technically approved but not authorized has not been approved for deployment. The CAB meets weekly on Friday at 15:30, and requests close on Thursday.

### Planning the release

1. The Release Manager sets out which approved change requests the release carries, the window, and the systems affected.
2. A release that carries a Balance-Affecting database change, or more than one High Risk change, **MUST** be reviewed for whether splitting it reduces risk. Bundling unrelated high-risk changes makes a failure harder to diagnose and to roll back.
3. The window **MUST** be checked against the freeze calendar before it is communicated to stakeholders, not after a date is promised.
4. Dependencies on payment providers, game providers, and identity services are confirmed, including whether the provider is itself in a freeze.

### Release readiness

Each line is confirmed by its named owner, not assumed by the Release Manager. The checklist is the OLG Release Readiness Checklist (F08). A line that can't be confirmed blocks the release, or is carried under a logged exception that the form references.

| Gate | Owner | Evidence |
| --- | --- | --- |
| Every change has an approved change request | Change Manager | Request references and CAB decisions |
| Test evidence complete | QA, Change Tester | Test plan and results |
| Business acceptance obtained where required | Product Owner | The UAT sign-off |
| Security gates satisfied | Cybersecurity | SAST, SCA, and DAST results for this artifact |
| No security finding carried as a known issue | Cybersecurity | Confirmation against the vulnerability register |
| Artifact digest matches the accepted candidate | DevOps | The digest recorded at UAT acceptance |
| Provenance attestation verified | DevOps | Where the platform supports it. See [ci-cd.md](./ci-cd.md#transitional-arrangements) |
| SBOM produced and kept for the artifact | DevOps | The component inventory of the built artifact |
| Database changes reviewed and validated | Platform Engineering, DBA | The Database Change Records |
| Rollback plan documented and executable | DevOps | The plan, and the rehearsal result for a Significant Release |
| Validated in staging where required | DevOps | Version and date, or the recorded skip |
| Freeze calendar checked | Change Manager | Confirmation, or the logged freeze exception |
| Operational readiness confirmed | IT Operations | Monitoring, alerting, and support readiness |
| Known issues recorded with owners and dates | Release Manager | The known issues list |
| Release notes prepared | Release Manager | The release notes |
| Communication plan for player-visible change | Product Owner | Who is told, and when |

1. No release proceeds without a completed checklist. The form also records the release reference, the change requests carried, whether it is a Significant Release, the systems affected, the window, the artifact version and digest, and the Release Manager's sign-off.
2. Every release **MUST** have a documented, executable rollback plan. For a Significant Release the rollback **MUST** be rehearsed. See [testing.md](./testing.md#test-types-by-change).
3. The Architecture Review conditions for the change are closed before this checklist is completed. See [requirements-and-design.md](./requirements-and-design.md#architecture-review).

### Known issues

1. A known issue is a non-blocking defect accepted at release, recorded with an **owner** and a **target date**, and tracked to closure through the PIR.
2. **A security finding is never carried as a known issue.** It follows the remediation deadlines in [vulnerability-management.md](./vulnerability-management.md#remediation-deadlines) and, where those can't be met, the exception route there.
3. A release carrying a known issue that isn't closed by its target date is escalated at the monthly IT and service review.

### Freeze calendar

1. The Change Manager keeps the calendar and publishes it at least one quarter ahead.
2. Standing freezes cover public holidays, the year-end and New Year period, major sporting or tournament events, and peak promotional periods.
3. A Service Owner may declare a freeze on their service after a major incident, during a regulatory audit, or where risk otherwise warrants. It is recorded with its reason and end date.
4. During a freeze, only emergency changes proceed without an exception.
5. A Normal Change during a freeze needs a logged sign-off from **both** the Change Manager and the Service Owner. The request says what the change is, why it can't wait, and the rollback. Exceptions are reviewed at the next CAB.
6. The pipeline enforces freezes where it technically can **[target]**. A freeze that relies on people remembering will be breached. See [ci-cd.md](./ci-cd.md#production-gate).
7. A pattern of exceptions against one freeze means the freeze is set wrongly. Adjust the calendar rather than normalizing the exceptions.

### Release notes

1. Every release produces notes: the release reference and date, the changes carried by change request number, player-visible changes in plain language, the known issues with their owners, and the rollback position.
2. Notes are written for three readers: the support teams who will field questions, the business owners whose process may change, and the auditor who will read them a year later. A list of commit messages serves none of them.
3. Player-visible changes are told to Player Support **before** release. The avoidable failure is a player noticing a change and calling an agent who wasn't told.
4. The notes are kept with the release record, and name the artifact by its digest.

### Post-Implementation Review

A PIR is required for:

| Trigger | When |
| --- | --- |
| Every Significant Release | Within 10 business days |
| Every release that was rolled back | Within 10 business days |
| Every release followed by a P1 or P2 incident attributable to it | Alongside the incident review |
| Every emergency change | The retrospective CAB review serves as the PIR |
| Any release where a gate was bypassed under an exception | Within 10 business days |
| Any release where deployment verification first failed | Within 10 business days |
| Any release with a known issue not closed by its target date | At the monthly IT and service review |

A PIR asks:

1. Did it do what it was for? The Product Owner confirms the business outcome.
2. Did anything break?
3. **Did the gates work?** Did anything reach production that testing or review should have caught?
4. Were the known issues right? Did they prove acceptable?
5. Was the rollback real? Would it have worked, and did anyone check?
6. What slowed it down?
7. What do we change? Actions have named owners and dates.

Actions are tracked to closure. A control weakness is raised as a finding with IT Security (GRC). A recurring defect pattern is raised as a problem under the OLG incident and problem policy.

**A PIR isn't a search for fault.** When a review becomes about who caused something, the next release's problems go unreported. People decide how candid to be from what happened in the last one.

## Rationale

Most release failures come from a gate that was assumed, not confirmed. The checklist names an owner for each gate so none is assumed. The PIR exists to test the gates themselves, which is why "did the gates work?" is its own question.

## Compliance

| Check | How |
| --- | --- |
| Completed checklist for every release | Change Manager and GRC, monthly |
| Each line confirmed by its named owner | GRC quarterly sample |
| PIR within 10 business days for Significant Releases | Monthly count |
| Security findings carried as known issues | None. Checked against the vulnerability register, monthly |
| Releases during a freeze without an exception | None. Monthly |
| Rehearsed rollback where required | Monthly count |

Exceptions to this standard are approved as described in [Governance](../governance/README.md#olg-procedures). Freeze exceptions follow [Freeze calendar](#freeze-calendar).

## References

- OLG-IT-PRC-025 Release Management & Post-Implementation Review Procedure
- OLG-IT-PRC-024 Environment Management & CI/CD Pipeline Procedure, Sections 7 and 10

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-23 | Benjie Velarde | Initial draft, from OLG-IT-PRC-025 v1.2: the change chain, release planning, the readiness checklist, known issues, the freeze calendar, release notes, and the Post-Implementation Review |
