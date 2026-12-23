# Change Management Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.3 |
| **Source** | `docs/standards/change-management.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every change to a production environment, by anyone: internal teams, vendors, and contractors |
| **Last reviewed** | 2026-12-23 |
| **Related** | [cloud-access.md](./cloud-access.md), [version-control.md](./version-control.md), [ci-cd.md](./ci-cd.md), [release-management.md](./release-management.md), [testing.md](./testing.md), [data-and-api.md](./data-and-api.md#production-database-changes), [infrastructure-as-code.md](./infrastructure-as-code.md), [security.md](./security.md), [observability.md](./observability.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

Many production incidents start with a change. These rules make every production change planned, approved, traceable, and reversible, whoever builds it.

This standard works beneath the OLG change management policy (OLG-IT-POL-011), which sets the approval matrix, the Change Advisory Board (CAB), and the emergency route. Where this standard and that policy differ, the policy wins.

## Scope

A **production change** is anything that changes how a production system behaves or what it holds:

- Application releases.
- Infrastructure changes, including through infrastructure as code.
- Configuration, feature flag, and secret changes.
- Database migrations and data fixes.
- Access changes that grant write access to production.
- Any change made in a cloud console or from a workstation.

Not covered: changes to development, test, and UAT environments. These follow the team's normal pull request and review process, but UAT must use the same artifact and procedure as production. See [Release package](#release-package).

## Principles

1. **No change without a record.** Every production change is traceable to an approved change request, a version, and the person who deployed it.
2. **Separation of duties.** The people who build a change don't approve it alone, and don't release it to production on their own authority.
3. **Through the pipeline.** Production is changed by automation from version control, not by hand.
4. **Always reversible, or knowingly not.** Every change has a tested way back, or says clearly that it has none and why that's acceptable.
5. **The same rules for everyone.** Internal teams and third parties follow this standard in the same way.

## Process at a glance

![Production change process: emergency, normal, and standard changes, from request to a closed change request](./diagrams/change-management-process.png)

The diagram summarizes the rules below. Where they differ, the text wins. Source: [change-management-process.svg](./diagrams/change-management-process.svg).

## Standard

Keywords and tags follow [how to read the rules](./README.md#how-to-read-the-rules).

### Change types

| Type | When | Approval |
| --- | --- | --- |
| **Standard** | A low-risk, repeatable change on the approved list of standard changes, for example scaling a service within its approved limits, or a [routine release](#routine-releases) | Pre-approved. Still recorded in the change management tool |
| **Normal** | Every change that isn't standard, urgent business, or emergency, including a release that doesn't meet the [routine release](#routine-releases) criteria | A change request, approved before the change |
| **Urgent business** **[target]** | A change the business needs sooner than the notice period for a normal change allows, that isn't restoring service or closing an exploited vulnerability | One approver, the DevOps lead or the DevSecOps lead (whichever isn't making the change), before the change. A short request raised before the work starts, and the full record completed within one business day. **Not available until the OLG change management policy provides for it.** Until then, such a change goes to the next CAB, or is an emergency change if it meets that test |
| **Emergency** | A change needed to restore service or close an actively exploited vulnerability, that can't wait for normal approval | Approved before the change by the emergency approver. A change request raised afterwards |

1. The list of standard changes **MUST** be kept in the change management tool, and each entry approved once by the change approver. A change type is added to the list only after it has gone through as a normal change several times without problems.
2. A change that doesn't clearly fit a type is a normal change.
3. An urgent business change **MUST** be raised by the product owner as a ticket, not by a message to the developers. The short request states what changes, why it can't wait, and the rollback. It still goes through the pipeline, with the same gates. It is reported monthly with the unmatched deployments, so a team that raises most of its changes as urgent is visible **[target]**.
4. The business can only be asked to follow a process that doesn't cost it time. These two routes exist so that the compliant way is also the fast way. See [0003. Operating model for production control](../decisions/0003-operating-model-for-production-control.md#a-fast-route-for-urgent-business-changes).

#### Routine releases

Most releases are small and have passed every gate. Approving each one by three people, two days ahead, slows the team and invites bypass. A release **MAY** be recorded as a standard change **[target]** when the OLG change management policy provides a pre-approved pattern for it, and all of these hold:

1. The artifact is the release candidate that UAT accepted, deployed by digest. See [ci-cd.md](./ci-cd.md#release-candidates).
2. It is not a Significant Release. It carries no High Risk or Balance-Affecting change, no change to a Critical system, and no database change classified above Low Risk. See [release-management.md](./release-management.md#scope).
3. Every pipeline gate passed, and the pipeline attaches the results to the change record, so the evidence doesn't depend on someone copying it.
4. The release has no database migration that can't be rolled back by redeploying the previous version.
5. The release adds no new external surface, no new identity or authorization flow, no new place where personal data is stored, no new infrastructure permission, and no change to a [guardrail](./cloud-access.md#guardrails).
6. The product owner's UAT acceptance is recorded. This approval is not waived.
7. The deployment is inside a window the change approver has approved in advance for routine releases, and outside a freeze.

A release that fails any item is a normal change. The change approver approves the criteria once, and the DevOps lead reviews the list of routine releases each quarter **[target]**.

### The change chain

A change reaches production through these steps. Each is a separate gate, and none replaces another. The full table is in [release-management.md](./release-management.md#the-change-chain).

1. **Technical lead approval.** The technical lead confirms the work is technically complete. This isn't a change authorization.
2. **Change request.** The product team raises it, to IT and GRC.
3. **Ticket.** Tech Support logs the controlled record, with the risk assessment (activity plan, rollback plan, and risk), test or UAT evidence, and the code security assessment.
4. **Authorization.** The CAB approves, per the approval matrix in the OLG change management policy. A technically approved change that isn't authorized hasn't been approved for deployment.
5. **Release readiness, deployment, and closure.** See [release-management.md](./release-management.md) and [ci-cd.md](./ci-cd.md#production-gate).

### Change request

1. Every normal change **MUST** have an approved change request before work on production starts.
2. A change request **MUST** contain:
   - What changes and why, with links to the work items.
   - The version or tag being deployed, the artifact digest, and the release notes.
   - Evidence from UAT and the UAT sign-off.
   - Risk and impact: affected systems and users, expected downtime, dependencies.
   - The deployment steps, or a link to the pipeline that performs them.
   - The rollback plan, and any step that can't be undone.
   - The deployment window and the person who will deploy.
   - The **Change Tester**, and what deployment verification will check, by whom, and what result counts as failure. See [testing.md](./testing.md#deployment-verification).
   - Whether staging was skipped, and why. See [ci-cd.md](./ci-cd.md#the-environments).
3. A change request **MUST** reach the CAB before its submission deadline. The CAB meets weekly on Friday at 15:30, and submissions close on Thursday.

### Approval

1. A normal change is authorized by the **CAB**, per the approval matrix in the OLG change management policy. The matrix needs these sign-offs on the request:

   | Approver | Confirms |
   | --- | --- |
   | Business or product owner | UAT is accepted and the timing suits the business |
   | DevOps lead, or the DevSecOps lead when the DevOps lead wrote the change | The technical plan, the rollback plan, and operational readiness |
   | CAB | The change fits the organization's change schedule and risk appetite |

   A High Risk change also needs the IT Director. A Balance-Affecting database change also needs the business owner and Finance. See [data-and-api.md](./data-and-api.md#production-database-changes). The change management tool is proposed in [0001. Change management tool](../decisions/0001-change-management-tool.md): Jira Service Management.
2. The author of a change **MUST NOT** be its only technical approver.
3. Approval is recorded in the change management tool. A message in chat or email isn't a record. Copy it into the change request.
4. **Freeze periods** are kept on a calendar by the Change Manager. During a freeze, only emergency changes go ahead without an exception. A normal change needs a logged sign-off from both the Change Manager and the Service Owner. See [release-management.md](./release-management.md#freeze-calendar).

### Implementation

1. Production deployments **MUST** go through the pipeline, using a protected environment with required reviewers, self-review prevented, and a deployment branch rule. See [ci-cd.md](./ci-cd.md#environments-and-promotion).
   - The pipeline **MUST** take the change request ID and refuse to deploy unless the change management tool shows the request approved, the run inside its window, and the version and digest matching the request. See [ci-cd.md](./ci-cd.md#production-gate) **[target]**. Until the tool can be called by the pipeline, a DevOps reviewer checks the request by hand when approving the environment.
   - The people who build a change **MUST NOT** be able to alter the gate alone. See [ci-cd.md](./ci-cd.md#gate-integrity).
2. Production deployment rights belong to the team accountable for operating production: the internal DevOps team, as defined in [cloud-access.md](./cloud-access.md#roles-by-user-type-and-environment). Development teams and third parties deliver a release package, and support the deployment.
3. The change is made within the approved window, as described in the change request. A change that needs to differ from what was approved goes back for approval.
4. After deployment, the deployer **MUST** check that the system is healthy for the bake period, using the health checks and dashboards described in [observability.md](./observability.md). The Change Tester then verifies the change. See [testing.md](./testing.md#deployment-verification).
5. If the checks fail, the deployer rolls back as planned, without waiting for further approval. The change request returns to Work in Progress and doesn't close.
6. Every production deployment produces a Deployment Record. See [ci-cd.md](./ci-cd.md#deployment-record).

### Release package

Each release handed over for production **MUST** include:

| Item | Content |
| --- | --- |
| Version | A tag in the organization's repository. The artifact is built once and promoted. See [ci-cd.md](./ci-cd.md#pipeline-principles) |
| Digest | The digest UAT accepted, which the production gate checks |
| Release notes | What changed, linked to work items. See [release-management.md](./release-management.md#release-notes) |
| Migrations | Database or data migrations, whether they can be rolled back, how long they take, and the Database Change Record |
| Configuration | New or changed configuration and secret names. Never secret values |
| Deployment steps | Any step the pipeline doesn't perform, which should be none |
| Rollback | How to return to the previous version, and the rehearsal result for a Significant Release |
| Test evidence | Test results and the UAT sign-off |
| Gate results | The results of every pipeline gate for this artifact, and its SBOM |
| Known issues | Open defects and workarounds, each with an owner and a target date. Never a security finding |

UAT **MUST** be deployed with the same artifact and the same procedure as production.

### Emergency changes

1. An emergency change **MUST** be approved before it is made by the emergency approver: the DevOps lead or the DevSecOps lead, whichever isn't making the change, or the IT Director when neither is available. Approval in writing in an agreed channel is enough.
2. The DevSecOps lead is told about every emergency change made to close a vulnerability.
3. A retrospective change request **MUST** be raised, and the Emergency Change Form completed, within 24 hours. The retrospective CAB review serves as the Post-Implementation Review.
4. An emergency change that gets past the pipeline, for example a console fix, **MUST** be brought back into code before the next normal change to the same system.
5. An emergency change compresses approval, never validation. The rollback plan can't be compressed. For a database element: a second person reviews the script before it runs, a backup or snapshot is taken first, and control totals are captured before and after. See [data-and-api.md](./data-and-api.md#emergency-database-changes).
6. Direct, unrecorded production changes are prohibited, including during an incident.

### Access to production

Change control only works if production can't be changed around it. The roles each user type holds in UAT and production are defined in [cloud-access.md](./cloud-access.md).

1. No person **SHOULD** hold standing administrator access to production. People have read-only access by default, and the DevOps lead and the DevSecOps lead also hold an operator role limited to standard changes. Other changes are made by the pipeline's deployment role.
2. Third parties **MUST NOT** hold standing write or administrator access to production.
3. Administrator and emergency access to production **MUST** be requested for a named change request or incident, approved by someone other than the requester, limited in time, logged, and reviewed afterwards. Granting it under that change request or incident doesn't need a change request of its own.
4. Access to production is reviewed at least quarterly.

### Closing and reviewing changes

1. Each change request is closed with its outcome: successful, rolled back, or failed.
2. A change that was rolled back, failed, or caused an incident **MUST** have a short review recording what happened and what will change.
3. A production change made without approval is an **unauthorized change**. It is handled as an incident: reported to the DevOps team, reviewed, and then either reverted or approved retrospectively. Repeated unauthorized changes are escalated to the team's manager, or to the engagement owner for a third party.

## Rationale

Approval rules that can be bypassed are advice, not control. This standard pairs the approval process with the controls that enforce it: deployments only through a gated pipeline, no standing write access to production, and detection of anything that slips through. Separating who builds a change from who releases it also means at least two people understand every production change.

## Compliance

| Check | How |
| --- | --- |
| Changes outside the pipeline | CloudTrail events from human sessions that change production resources raise an alert to the DevOps team **[target]** |
| Deployments match approved changes | The pipeline refuses a run without an approved change request **[target]**. Each month, the DevOps team also checks every production deployment against an approved change request, and counts the deployments that match none |
| Routine releases | The DevOps lead reviews each quarter that the releases recorded as standard changes met the criteria **[target]** |
| Sampling | IT Security (GRC) samples production deployments each quarter against the Deployment Record and the pipeline logs, and tests whether anyone holds standing production deployment rights |
| Pipeline gates | Production environments require reviewers and restrict deployment branches **[automated]** |
| Access | Quarterly review of production access, recorded in the work tracker |
| Release packages | Checked by the DevOps team before approving the change request **[review]** |

Exceptions follow the process in [Governance](../governance/README.md#exceptions).

## References

- [GitHub: deployment environments and required reviewers](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-09 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-18 | Benjie Velarde | Proposed in decision 0004: a routine release that passes every gate can be recorded as a standard change. Added the urgent business change type from decision 0003. The pipeline checks the change request before deploying, and builders can't alter the gate alone |
| 0.3 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-024 and PRC-025 v1.2. The standard works beneath the OLG change management policy. The change chain, CAB authorization with its weekly cycle, and the Change Tester named on the request. The urgent business type and routine releases are targets until the policy provides for them, and a Significant Release is never routine. Freezes have a logged exception. Release package gains the digest, gate results, and known-issue rules. Emergency changes: 24-hour documentation, rollback can't be compressed, and no unrecorded changes. A failed verification returns the request to Work in Progress |
