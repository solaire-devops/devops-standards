# Test Data Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/test-data.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every non-production environment (development, test, UAT, staging, sandbox, training, analytics) and everyone who requests, prepares, uses, or destroys data in them |
| **Last reviewed** | 2026-12-23 |
| **Related** | [security.md](./security.md#personal-data), [testing.md](./testing.md), [ci-cd.md](./ci-cd.md#environment-separation), [cloud-access.md](./cloud-access.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

Lower environments carry broader access, weaker monitoring, and fewer controls than production. Identifiable player or employee data held there is exposed to far more people than ever needed it, and the Data Privacy Act (RA 10173) applies to it on the same terms as production. These rules keep lower environments useful for testing without making them the softest route to sensitive data.

This standard implements OLG-IT-PRC-020. Where the two differ, the procedure wins.

## Scope

Covered: all data categories OLG handles (player personal and financial data, KYC documents, gaming transactions, employee data, operational data), in every non-production environment.

Not covered: production data handling, which follows the OLG data classification and privacy policies, and decommissioning an environment, which follows the OLG decommissioning procedure.

## Standard

Keywords and tags follow [how to read the rules](./README.md#how-to-read-the-rules).

### Defaults

1. Synthetic data **MUST** be the default in every non-production environment. A refresh of production-derived data is an exception that needs authorization, never a routine operation.
2. Player personal data, player financial data, KYC documents, and employee personal data **MUST NOT** exist in identifiable form in any non-production environment, even briefly.
3. Masking **MUST** be irreversible and applied before or during the load, never after. The destination never holds the unmasked value. This is *in-flight masking*.
4. Pseudonymization, display truncation, and "test mode" flags **MUST NOT** be used in place of masking.
5. Testing against unmasked production data is prohibited. See [testing.md](./testing.md#test-data).

### Where data comes from

Work down this list. A request that skips a higher option is declined unless the reason is recorded.

| Order | Source | Where | Authorization |
| --- | --- | --- | --- |
| 1 | Synthetic data from the OLG generators | Every non-production environment. The only permitted source in development, sandbox, training, and analytics | None. Standing approval |
| 2 | An existing masked dataset that is inside its retention window | Test, UAT, staging | None. Standing approval |
| 3 | A new masked refresh from production | Test, UAT, staging | Data Owner, and the Data Protection Officer where the source holds personal data |
| 4 | Unmasked production data | Nowhere | Not available. See [Exceptions](#exceptions) |

Convenience and habit are not reasons for a refresh. A request states what specifically about real data is needed (volume, distribution, referential integrity, or the shape of one defect's data) and why synthetic data can't provide it.

### Masking

The treatment follows the field's classification under the OLG data classification policy. The masking profile and its version are recorded for every refresh.

| Data | Treatment | Technique |
| --- | --- | --- |
| Player name, address, contact details | Replace | Substitute from a synthetic pool, consistently, so links between records survive |
| Government identifiers in KYC records | Remove or replace | Null, or a format-valid value that was never issued |
| KYC document images and scans | Remove | Exclude. Use placeholder images where the application needs a file |
| Date of birth | Generalize | Shift within a bounded range, or keep the year only where the application allows |
| Wallet balances and transaction amounts | Perturb | Bounded variance that keeps the distribution and reconciliation totals where tests need them |
| Payment instrument references and tokens | Remove or replace | Null, or non-routable test values |
| Email addresses and mobile numbers | Replace | A non-deliverable domain or a reserved number range |
| Player account identifiers | Replace consistently | Deterministic substitution, so joins across tables stay valid |
| Employee personal and payroll data | Remove | Exclude from the refresh |
| Free text, notes, support tickets | Remove | Null. Free text can't be reliably masked, because people type names and account references into it |

### Outbound communication

A non-production environment **MUST NOT** be able to send email, SMS, or push notifications to a real player contact, or reach a live payment or game-provider endpoint. Substituting addresses is not enough on its own. The environment itself blocks outbound delivery, so a real address that arrives by any other route still can't receive a message. Both are required, because each covers the other's failure. See [ci-cd.md](./ci-cd.md#environment-separation) **[review]**.

Non-production integrations use the provider's sandbox endpoints. A real message from a non-production environment is a security incident, assessed for notification to the regulator.

### Refreshing production-derived data

1. The requester files a **Data Refresh Request** with the purpose, source, destination, scope, why synthetic data is insufficient, and the date the data is no longer needed.
2. The Data Owner confirms the scope is the minimum needed, or narrows or declines it.
3. The Data Protection Officer co-authorizes where the source holds personal data, and approves the masking profile.
4. Software Engineering applies the profile in-flight and loads the destination, as a named individual and never a shared account.
5. The requester **MUST** sample the destination and confirm no identifiable data is present before the environment is released for use. This catches a profile that silently failed on a column added since it was last updated.
6. IT Security (GRC) records the refresh in the **Refresh Register**: requester, approvers, source, destination, profile and version, date, and the scheduled destruction date.

The standard service level is five business days. A production defect that needs urgent reproduction gets one business day. The stages are compressed, never skipped.

### Retention and destruction

1. A production-derived dataset **MUST** be destroyed or re-masked under a fresh authorization within **90 days** of the refresh. An extension without re-authorization is not allowed.
2. Destruction includes the environment's own backups and any snapshots taken during the retention window. A dataset that is deleted while automated snapshots keep capturing it has not been destroyed.
3. Destruction is recorded on the Refresh Register entry. An entry with no recorded destruction after its date is an exception, reported monthly.

### Security scan targets

A dynamic scan (DAST) submits forms and changes records. The target of an active scan **MUST** hold synthetic data only. Masked production-derived data is allowed in UAT and staging for read-only acceptance testing, but not on an environment that an active scan will run against. See [ci-cd.md](./ci-cd.md#dynamic-analysis).

### Prohibited

These are policy violations, handled through the OLG enforcement process:

- Restoring a production backup into a non-production environment without an authorized refresh.
- Connecting a non-production application directly to a production database, even read-only.
- Copying production data to a personal device, personal cloud storage, personal email, or an unencrypted removable drive.
- Taking screenshots or recordings of production data for fixtures, defect attachments, or documents.
- Pasting production data into a ticket, chat message, support thread, or vendor message.
- Disabling, bypassing, or partly applying a masking profile to make a test pass.
- Sharing a masked dataset with a vendor without the Data Owner's authorization.
- Sending real email, SMS, or push from a non-production environment, or pointing an integration at a live provider.

**Reporting is not a violation.** Anyone who finds identifiable data in a non-production environment reports it to IT Security at once. The report is handled as an incident, and the person who reported it is not its subject. See [security.md](./security.md#reporting-a-problem).

### Exceptions

When a production defect can't be reproduced against masked data:

1. The requester documents what was tried and why masked and synthetic data are insufficient.
2. The Data Owner and the Data Protection Officer consider a narrower masking profile: fewer fields masked, but every directly identifying field still masked.
3. If that isn't enough, the investigation is done **in production** under privileged access that is checked out, time-boxed, and session-recorded. Data is read and never copied out.
4. The exception is approved under the OLG exception ladder (see [Governance](../governance/README.md#olg-procedures)), recorded in the OLG IT Exception Register with its compensating controls, and expires within three months.

No exception allows unmasked production data in a lower environment. A developer never resolves this by taking a copy.

## Rationale

An authorization record proves what was intended. A sample taken from the environment proves what is there. The rules therefore pair a paper trail (authorization, register, destruction) with an outcome check (the sample after a refresh and the quarterly sample by IT Security). The outbound block exists because the most common failure isn't a leaked dataset, it's a test environment that emails a real player.

## Compliance

| Check | How |
| --- | --- |
| Refreshes authorized and registered | IT Security (GRC) reviews the Refresh Register against the datasets in place, monthly |
| No identifiable data in lower environments | IT Security (GRC) samples at least one table from each environment that holds production-derived data, each quarter |
| Destruction on time | Register entries past their date with no destruction recorded are reported monthly. The target is none |
| Outbound block | Environment register evidence, sampled quarterly. No non-production environment can reach a live gateway or provider **[review]** |
| Masking profiles | The Data Protection Officer reviews the profiles in use, quarterly |

Exceptions follow the process in [Governance](../governance/README.md#exceptions).

## References

- OLG-IT-PRC-020 Test Data Management & Data Masking Procedure
- OLG-IT-PRC-024 Environment Management & CI/CD Pipeline Procedure, Section 8

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-23 | Benjie Velarde | Initial draft, from OLG-IT-PRC-020 v1.2: synthetic by default, the data sourcing order, masking by data type, the outbound communication block, the refresh workflow, 90-day retention including snapshots, the scan-target rule, and the exception route |
