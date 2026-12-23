# Requirements and Design Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/requirements-and-design.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | New applications and services, new integrations, material features, and enhancements to existing systems, by internal teams and vendors |
| **Last reviewed** | 2026-12-23 |
| **Related** | [testing.md](./testing.md), [data-and-api.md](./data-and-api.md), [security.md](./security.md), [release-management.md](./release-management.md), [decision record template](../templates/decision-record-template.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

This standard says what must be written down and agreed before development starts. Acceptance testing needs acceptance criteria, and a threat model can't usefully be added after the design is built. The rules are proportionate: a defect fix needs none of it, and a minor enhancement needs a paragraph. For changes that touch player funds, personal data, or game outcomes, someone has considered the design before it is built, and recorded what they concluded.

It implements OLG-IT-PRC-026. Where the two differ, the procedure wins.

## Scope

Covered: the Business Requirements Document (BRD), the Technical Design Document (TDD), Architecture Review, threat models, and Architecture Decision Records (ADRs).

Not covered: how a change is tested ([testing.md](./testing.md)) or released ([release-management.md](./release-management.md)).

## Standard

Keywords and tags follow [how to read the rules](./README.md#how-to-read-the-rules).

### What a change needs

| Change | BRD | TDD | Architecture Review | Threat model |
| --- | --- | --- | --- | --- |
| New application or service | Required | Required | Required | Required |
| New integration (payment, game provider, identity) | Required | Required | Required | Required |
| Material feature on a Critical system | Required | Required | Required | Required |
| Major enhancement to an existing feature | Required | Required | If the architecture changes | If material |
| Minor enhancement, no architecture or security change | Lightweight | Lightweight | No | No |
| Defect fix | No | No | No | No |
| Technical change with no business-visible effect | No | If the architecture changes | If the architecture changes | If material |

1. **Lightweight** means the same fields, completed in proportion: a paragraph recorded on the change request. It doesn't mean omitted.
2. **The threat-model trigger is one rule, whatever the table says.** A threat model **MUST** exist wherever the change touches player funds, personal data, or game-outcome logic, of any size or type. A defect fix that alters wallet arithmetic needs one. No exception waives it.
3. Acceptance criteria **MUST** exist for every business-impacting change, whatever the row.

### Business requirements

1. An approved BRD **MUST** exist before development begins. The approval date precedes the first commit, and GRC samples this from the document's own metadata and the repository history.
2. A BRD states:
   - the business problem, as a need and not as a solution;
   - who is affected, players or business functions or both;
   - functional and non-functional requirements (performance, availability, capacity, retention);
   - **acceptance criteria**;
   - regulatory considerations: a licensed gaming function, personal data, or records the anti-money-laundering rules cover;
   - the security, operational, regulatory, and business risk, with mitigations;
   - what is out of scope;
   - the named approver and date.
3. Acceptance criteria **MUST** be agreed by the Product Owner before development begins, and recorded on the requirement, not in a chat thread. A criterion is:
   - specific enough that two people checking independently reach the same verdict;
   - written in business terms (what the user can do);
   - an observable condition that is either met or not.

   "The report should be fast" fails this test. "The monthly report returns within five seconds for a full month of data" passes.
4. Every acceptance criterion is covered by an automated test. See [testing.md](./testing.md#acceptance-criteria-and-automated-coverage).

### Technical design

A TDD **MUST** exist for every in-scope change. It records:

| Section | Content |
| --- | --- |
| Architecture | Components, their responsibilities, how they interact |
| Integrations | Systems touched, protocols, failure modes, timeout and retry behavior |
| Data | What is held, its classification, where it is stored, and its retention |
| Security design | Authentication, authorization, encryption in transit and at rest, and the threat model where required |
| Resilience | Failure modes, recovery behavior, and the recovery time and recovery point tier of the service |
| Scalability | Expected load, peak behavior, and the limits of the design |
| Observability | What is logged and alerted on, and how the change will be verified in production. See [observability.md](./observability.md) |
| Dependencies | Libraries, services, and third parties, with the vendor assessment where a new vendor is involved |
| Rollback | Whether the change can be reverted, and what makes it one-way |
| Decisions | ADRs for each material decision |

#### Duplicate processing

Any design that handles wallet operations, payment callbacks, gaming credit transfers, or loyalty accrual **MUST** state how duplicate processing is prevented. The causes are ordinary: a provider replays a callback, a player taps twice, a retry follows a timeout, a queue redelivers a message. Each can credit or debit a wallet twice, and functional testing, which runs the happy path once, won't find it.

The design statement is what the tester writes the replay test against. Without it the tester is guessing at the intended protection. See [testing.md](./testing.md#olg-specific-coverage) and the idempotency row in [data-and-api.md](./data-and-api.md#rest-api-design).

### Architecture decision records

1. A material architectural decision **MUST** be recorded as an ADR and referenced from the TDD, so the reason survives the people who made it.
2. Material means a datastore or messaging pattern, a trust boundary, an authentication model, synchronous or asynchronous integration, and anything expensive to reverse.
3. An ADR is about a page: context, options considered, the decision, and the consequences accepted. It **MAY** use the [decision record template](../templates/decision-record-template.md). It is kept with the TDD and lives as long as the system.

### Architecture Review

1. A change that meets the threshold in the table **MUST** pass Architecture Review before implementation begins.
2. The Board has these standing members: an engineering lead or architect (chair), Cybersecurity, DevOps or IT Operations, and the Data Protection Officer where personal data is in scope. The Product Owner, Platform Engineering (for a database element), and the supplier (for a third-party design) are invited. Quorum is the chair, Cybersecurity, and one member outside the change's delivery chain.
3. The submission, the TDD and the approved BRD, goes in before a published deadline, so members can read it first.
4. The Board approves, approves with conditions, or declines, and records the rationale. Conditions are tracked to closure and confirmed before release readiness. See [release-management.md](./release-management.md#release-readiness).
5. A disagreement between the Board and the team is decided by the IT Director. The team doesn't proceed anyway.
6. Risk that wasn't designed out is registered under the OLG technology risk framework, not left as a review comment.
7. A delivered design that departs materially from the reviewed one **MUST** return to the Board. A material departure changes integrations, data flows, trust boundaries, or the security footprint.

### Privacy by design

Where a design introduces processing of personal data, privacy by design is assessed, and a Privacy Impact Assessment is done where the OLG privacy policy requires one. The Data Protection Officer decides whether one is needed. Store the minimum, and say in the BRD what personal data the change needs and why. See [security.md](./security.md#personal-data).

## Rationale

A BRD written after the code describes what was built, quirks included. It gives no control, because the point of the document is to shape what gets built. Retrospective documents can be detected: approval dates after the first commit, acceptance criteria that describe the implementation, and threat models that find no threat the implementation doesn't already handle. A team that can't produce these in advance has a resourcing or process problem to raise, not to paper over.

## Compliance

| Check | How |
| --- | --- |
| BRD approved before development | GRC compares the approval date with the first commit, quarterly sample |
| Acceptance criteria testable and recorded | Reviewed with the BRD **[review]** |
| Threat model for funds, personal data, and game outcomes | The BRD carries a yes/no field, and Cybersecurity confirms the trigger was applied correctly **[review]** |
| ADRs for material decisions | Checked at Architecture Review and in the quarterly sample |
| Material departures re-reviewed | Reviewer compares the delivered design with the reviewed TDD **[review]** |

Exceptions follow the process in [Governance](../governance/README.md#exceptions).

## References

- OLG-IT-PRC-026 Requirements, Design & Architecture Review Procedure

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-23 | Benjie Velarde | Initial draft, from OLG-IT-PRC-026 v1.2: what each change type needs, BRD and acceptance criteria, TDD, duplicate-processing design statement, ADRs, Architecture Review terms of reference, and the single threat-model trigger |
