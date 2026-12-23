# 0003. Operating model for production control

| | |
| --- | --- |
| **Status** | Proposed. For discussion: nothing here is agreed |
| **Date** | 2026-12-10 |
| **Deciders** | IT Director, Product Director, and an executive sponsor to be named |
| **Consulted** | DevOps lead, DevSecOps lead, Cyber Security Manager |

## Context

The [change management](../standards/change-management.md) and [cloud access](../standards/cloud-access.md) standards describe how production is controlled: every change is approved before it is made, the internal DevOps team holds production deployment rights, and developers, whether internal or from a vendor, build and deliver but do not deploy to production. Those standards are drafts, and they describe a target state.

This record asks a separate question: **who should control and access what, and how do we get there from today?** It is for the people who can make that decision, because the standards can't enforce themselves where authority sits elsewhere.

### Where we are today

These points are the working picture. Each needs confirming before a decision is made.

1. The existing systems were built and are run by a third-party development vendor. The vendor holds control of the AWS accounts that host them. Who owns each account, its root credentials, and its billing is **not yet confirmed**.
2. The internal DevOps lead, DevSecOps lead, junior DevOps engineer, and Cyber Security Manager have read-only access to those accounts. Most joined recently, and the systems' history sits with the vendor and one longer-serving engineer.
3. Changes are sometimes made on a direct request from the business, without a recorded change request or approval.
4. External auditors speak to the Cyber Security and DevOps functions about these controls. Those functions are accountable for the evidence, but today do not control the systems it describes.
5. A 24x7 operations team exists, but none of the DevOps, DevSecOps, or Cyber Security roles is on call.

### Why it matters

- **Audit.** A control is tested for design and for operation. A standard that is written but not followed is a finding, and it falls on the people the auditors speak to.
- **Security.** The remediation deadlines in the [vulnerability management standard](../standards/vulnerability-management.md) assume the team can ship a fix. Today the organization can see a finding but cannot act on it itself.
- **Continuity.** If the vendor is replaced, or its staff leave, the organization needs to be able to run its own systems. It cannot do so without owning the accounts, the pipeline, and the logs.
- **The business needs speed.** A model that is slower than the status quo will be bypassed. The compliant route has to be fast enough to use.

## Options considered

### 1. Formalize the status quo

The vendor keeps control of the accounts and operates production. The organization oversees through contract terms, reports, and audit rights.

Pros: no disruption, and no new cost or staffing.

Cons: the organization stays accountable for risk it can't act on. The standards could not be met for these systems. An exception would have to renew indefinitely, which the [governance](../governance/README.md) rules are designed to prevent. Exit from the vendor stays hard.

### 2. Separate building from running (proposed)

The vendor, or any development team, keeps building, testing, and fixing. The organization owns the accounts and runs production. Production changes pass through an organization-owned pipeline with an approval recorded in the change management tool.

Pros: meets the standards. Gives the organization the control and the evidence the auditors ask about. Works the same whether the Development team is a vendor or internal, so a later change of vendor, or bringing the team in-house, changes a row in the access table and nothing else. Keeps the business's route to the developers.

Cons: the internal team has to grow into the role, and needs time, training, and staged access. The vendor loses standing production access, which needs a contract change and a clear incentive. Needs an on-call arrangement.

### 3. Bring development in-house

Hire an internal development team and end the vendor engagement.

Pros: the simplest ownership model.

Cons: the slowest and costliest route. It does not remove the need to separate building from running, which still applies to an internal team. Knowledge of the existing systems would be lost unless transferred first. It is a possible later step, not a way to solve today's gap.

### 4. Vendor operates under audit

The vendor operates production as a managed service, with the organization holding audit rights, log access, and break-glass credentials.

Pros: uses the vendor's knowledge. Less internal build-up.

Cons: the organization's evidence is only as good as the vendor's records, and the auditors still speak to people who do not run the systems. It needs a mature service contract that does not exist today. It leaves the dependency in place.

## Decision

Proposed: **option 2 as the target**, reached in phases, with the gaps recorded openly along the way. Options 3 and 4 stay open as later choices. Option 1 is rejected as a destination, because it can't meet the standards, but it is where the transition starts.

### Who controls and accesses what, in the target

| Function | Decides | Does | Sees | Does not |
| --- | --- | --- | --- | --- |
| **Product owner** | Priorities, UAT acceptance, and the business risk of any change they direct | Raises every request as a ticket | Status and reports | Direct work outside a ticket |
| **Development team** (vendor or internal) | How to build and fix | Builds, tests, delivers the release package, remediates findings, and supports incidents | UAT and production logs | Deploy to production, change IAM, hold standing production write access |
| **DevOps** | Technical approval of changes, pipelines | Deploys through the pipeline and operates production | All accounts | Approve their own change |
| **DevSecOps and Cyber Security** | Security rules and exceptions by severity | Scan, review, and audit | All accounts, read-only | Deploy |
| **IT Director and executive sponsor** | Risk acceptance and escalations | Resolve disputes and approve exceptions | Reports | Hold console access |
| **24x7 operations desk** | Nothing | Detects, contains from a runbook, and pages | Alerts | Deploy or approve |

The organization holds three things the vendor does not, whoever the vendor is:

1. **The AWS accounts**: ownership, root credentials, and billing.
2. **The pipeline and the approval record**: production deploys only from an organization-owned pipeline, and an approved change request is the gate.
3. **The logs**: audit and deployment logs kept in an organization-owned account that the Development team cannot alter.

### A fast route for urgent business changes

The business can only be asked to follow a process that doesn't cost it time. The target includes an **urgent business change** route: one approver, a short request raised before the work starts, and the full record completed within one business day. It follows the pattern of the emergency change, and it produces the evidence the auditors need. It needs adding to the change management standard.

### Moving from today to the target

The detail belongs in a transition plan. In outline:

| Phase | Aim | Evidence that it is done |
| --- | --- | --- |
| **1. Baseline** | Confirm who owns each account, inventory the systems and contacts, name an executive sponsor, and start a register of gaps | Ownership confirmed in writing. An inventory and a register exist |
| **2. Control the front door** | Move account ownership and root credentials to the organization. Centralize logs. Add security response terms to the vendor contract. Add the urgent change route. Report deployments that match no approved change | Credentials held by the organization. A monthly count of unmatched deployments |
| **3. Gate production** | Deploy only through the organization's pipeline. Remove standing vendor write access, leaving incident support on request. Stand up an on-call arrangement. Grow internal access in stages | No production change without a record. The on-call rota tested in a drill |
| **4. Steady state** | Quarterly access reviews, and no transitional exceptions left | Audit evidence produced by normal work |

Until a phase completes, the standards that cannot yet be met are covered by a time-limited exception with compensating controls, as set out in [governance](../governance/README.md). Each renewal reports progress, so an exception shows movement and does not become permanent.

## Consequences

- The organization becomes the owner of the accounts and the production pipeline, and carries the operating load that comes with that. Staffing and on-call arrangements are a decision for the IT Director.
- The vendor contract needs changes: named lead developers and deputies, out-of-hours response, security response times by severity, evidence for closing findings, and an exit clause. This needs procurement and legal, and it sets the pace of the transition.
- The standards gain a **Development team** role in place of a vendor-specific one, and the **engagement owner** and **product owner** accountabilities are written down. Vendor names are kept in the inventory and the contract, not in the standards.
- Reducing the vendor's standing access removes a convenience for them and for the business. The urgent route and defined incident support exist to offset it.
- Every phase needs sponsor support from outside the IT function, because the model constrains how changes are requested as well as how they are made.

## Open questions

1. Who owns each AWS account, its root credentials, and its billing today?
2. What do the existing vendor contracts say about security response, access, and exit?
3. Who is the executive sponsor, and who accepts business risk when a change is made without approval?
4. What on-call arrangement can the organization support, and who carries it?
5. Which systems are the most exposed, and so go first?
6. Should the long-term plan include option 3, in-house development?

## References

- [Change management standard](../standards/change-management.md)
- [Cloud access standard](../standards/cloud-access.md)
- [Vulnerability management standard](../standards/vulnerability-management.md)
- [Governance](../governance/README.md)
- [0001. Change management tool](./0001-change-management-tool.md)

## Update, 2026-12-23

The **urgent business change** route in this record isn't in OLG-IT-PRC-025 v1.2, which knows only CAB authorization and the emergency route, with a logged exception for a freeze. The [change management standard](../standards/change-management.md#change-types) therefore marks the route **[target]**, and it isn't available until the OLG change management policy (OLG-IT-POL-011) provides for it. Raising that with the policy owner is a follow-up to this decision. See the [alignment map](../governance/olg-procedure-alignment.md#open-items).
