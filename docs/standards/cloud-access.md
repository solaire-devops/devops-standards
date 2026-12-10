# Cloud Access Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/cloud-access.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | AWS accounts that host UAT and production environments, and everyone who signs in to them: internal teams, vendors, contractors, and pipelines |
| **Last reviewed** | 2026-12-09 |
| **Related** | [change-management.md](./change-management.md), [security.md](./security.md), [ci-cd.md](./ci-cd.md#security), [infrastructure-as-code.md](./infrastructure-as-code.md), [observability.md](./observability.md) |

## Purpose

Defines which roles each type of user holds in UAT and production AWS accounts. The roles make the [change management standard](./change-management.md) enforceable: whoever builds a change can test it freely in UAT, but only an approved pipeline run or an approved, time-limited elevation can change production.

## Scope

Covered: UAT and production AWS accounts, the people who sign in to them, and the machine identities that deploy to them.

Not covered: development and sandbox accounts, which are set per team or engagement, and application-level user roles, which are covered in [security.md](./security.md#authorization).

## Principles

1. **Least privilege.** Each role grants what its holder needs for their job in that environment, and nothing else.
2. **View, don't read data.** Standing access shows resources, configuration, metrics, and logs, not secrets or the personal data stored in databases and buckets.
3. **Production changes go through the pipeline.** Standing human access to production is read-only or limited to routine operations. Broader access is temporary and approved.
4. **Guardrails apply to everyone.** Service control policies limit every role, so a wrongly widened permission set can't switch off logging or bypass the pipeline.

## Routes into production

![Five routes into the production account: read-only roles, the production pipeline, standard changes, on-request elevation, and the break-glass identity](./diagrams/production-access-routes.png)

The diagram summarizes the rules below. Where they differ, the text wins. Source: [production-access-routes.svg](./diagrams/production-access-routes.svg).

## Standard

Keywords and tags follow [how to read the rules](./README.md#how-to-read-the-rules).

### Prerequisites

1. UAT and production accounts **MUST** be members of the organization's AWS Organization, with the root user, billing, and contacts controlled by the organization.
2. People **MUST** sign in through AWS IAM Identity Center, as named individuals, with MFA. IAM users and long-lived access keys for people **MUST NOT** be created. The only exception is the [break-glass identity](#on-request-and-emergency-access).
3. Pipeline roles **MUST** trust only repositories in the organization's source control, through OIDC. See [ci-cd.md](./ci-cd.md#security).

### Responsibilities

| Area | Point person | Backup |
| --- | --- | --- |
| Production deployments, pipelines, and technical approval of changes | DevOps lead | DevSecOps lead |
| Access requests, permission sets, and on-request approvals | DevOps lead | DevSecOps lead |
| Guardrails, security findings, access reviews, and reviews of break-glass use | DevSecOps lead | DevOps lead |
| Fallback approver when neither the DevOps lead nor the DevSecOps lead is available | IT Director | |

The DevOps lead and the DevSecOps lead hold the same AWS roles, so either can act when the other is away. The junior DevOps engineer supports both leads. They **MUST NOT** approve their own requests: each approves the other's, and the IT Director approves when the other is unavailable.

### Roles by user type and environment

**Standing** roles are assigned permanently while the person is in the team. **On request** roles are granted for a single change or incident, expire automatically, and are logged.

| User type | Who | UAT | Production |
| --- | --- | --- | --- |
| **Vendor developers** | The vendor's engineers who work on the system: developers, technical lead, DevOps engineers, and QA engineers who need logs. Named individuals, approved by the engagement owner | `VendorDeveloper` (standing). Deploy through the UAT pipeline | `VendorReadOnly` (standing). `VendorIncidentSupport` (on request, incidents only) |
| **DevOps** | DevOps lead, DevSecOps lead | `DevOpsReadOnly` and `DevOpsAdmin` (standing) | `DevOpsReadOnly` and `DevOpsOperator` (standing). `DevOpsAdmin` (on request). Approve production pipeline runs |
| **Junior DevOps** | Junior DevOps, supporting the DevOps lead and the DevSecOps lead | `DevOpsReadOnly` (standing). `DevOpsAdmin` (on request) | `DevOpsReadOnly` (standing). `DevOpsOperator` (on request). May start production pipeline runs, but not approve them |
| **Security audit** | DevSecOps lead, junior DevOps, Cyber Security Manager | `SecurityAudit` (standing) | `SecurityAudit` (standing) |
| **Pipelines** | No person. Deployment runs in the organization's CI/CD, with roles owned by the DevOps lead | UAT deployment role | Production deployment role |
| **Emergency** | Used by the DevOps lead or the DevSecOps lead. Credentials held by the IT Director and the Cyber Security Manager | Break-glass identity | Break-glass identity |

The Policy Admin and the IT Director hold no role in UAT or production accounts. They work through the change management tool, access requests, and reports, not the AWS console. Vendor project and account managers get no AWS access. A job title not listed here gets no access until this table is changed.

A junior DevOps engineer moves to the DevOps user type when the DevOps lead and the DevSecOps lead agree, after at least three production deployments made under supervision and one successful rollback. Record the decision with the access request.

Vendor developers **MUST NOT** hold, in production:

- Administrator, power-user, or any other standing write access.
- Any permission to change IAM.
- The right to approve or start a production deployment.
- IAM users, access keys, or roles that trust the vendor's own AWS accounts, identity providers, or CI systems.

### Role definitions

| Role | Environment | Based on | Adds | Explicitly denies |
| --- | --- | --- | --- | --- |
| `VendorReadOnly` | Production | `ViewOnlyAccess` | Read the application's CloudWatch logs, metrics, and alarms. Read deployment and stack events | Reading secrets and SecureString parameters (`secretsmanager:GetSecretValue`, `ssm:GetParameter*`), `kms:Decrypt`, reading data (`s3:GetObject`, DynamoDB reads, `rds-data:*`), shell access (`ssm:StartSession`, `ecs:ExecuteCommand`) |
| `VendorIncidentSupport` | Production | Custom | The operational actions in `DevOpsOperator` | Everything `VendorReadOnly` denies, and IAM changes |
| `VendorDeveloper` | UAT | `PowerUserAccess` | `iam:PassRole` to named application roles. Reading UAT secrets | IAM changes, VPC structure (VPCs, subnets, routes, gateways, peering), CloudTrail, Config, GuardDuty, Security Hub, Organizations, billing and account settings |
| `DevOpsReadOnly` | UAT, production | `ReadOnlyAccess` | | Reading secret values. Reading buckets and tables that hold personal data |
| `DevOpsOperator` | Production | Custom | Actions on the list of standard changes, for example scaling and restarting services, rebooting a database instance, running approved SSM Automation documents | IAM changes, deleting resources |
| `DevOpsAdmin` | UAT, production | `AdministratorAccess` | | Limited only by the guardrails |
| `SecurityAudit` | UAT, production | `SecurityAudit` | Read access to security findings | |

Notes:

- `ViewOnlyAccess` lists resources and their configuration without reading their contents. `ReadOnlyAccess` can read data, for example S3 objects, so it isn't used for vendors in production, and `DevOpsReadOnly` denies the data that matters.
- `VendorIncidentSupport` is not the break-glass identity. It is an on-request role for a vendor engineer helping with an incident while IAM Identity Center works normally.
- The explicit denies stay even where the base policy doesn't grant the action, so they still hold if the permission set is later widened.
- Log access assumes logs contain no secrets or personal data, as [observability.md](./observability.md) requires. If an application's logs don't meet that yet, scope vendor log access to the log groups that do.

### Pipeline roles

| Role | Trusted by | Permissions |
| --- | --- | --- |
| UAT deployment role | OIDC tokens from the organization's repository, for the `uat` environment only | What the UAT deployment needs, and no more |
| Production deployment role | OIDC tokens from the organization's repository, for the `production` environment only | What the production deployment needs, and no more |

1. The production environment in the pipeline **MUST** require approval from a member of the DevOps user type, other than the person who started the run, before the run can assume the production deployment role. See [change-management.md](./change-management.md#implementation).
2. The trust policy **MUST** check the token's audience (`sts.amazonaws.com`) and name the repository and the environment in its subject claim, for example `repo:<organization>/<repository>:environment:production`. A trust policy that accepts any branch or any repository isn't allowed **[review]**.

### On-request and emergency access

1. On-request roles **MUST** be granted through a temporary elevated access tool, for example the AWS TEAM solution for IAM Identity Center, or through an assignment with a recorded expiry.
2. Each request names the approved change request or incident it is for. It **MUST** be approved as described in [Responsibilities](#responsibilities), never by the requester, and expire after at most four hours.
3. The break-glass identity **MUST** be used only when IAM Identity Center is unavailable. It is an IAM user in each account, and its credentials are protected with a hardware MFA device and split between two holders, the IT Director and the Cyber Security Manager, so no one person can use it alone. Every sign-in raises an alarm. Each use is reviewed afterwards.

### Guardrails

Service control policies on the UAT and production accounts **MUST**:

- Deny stopping, deleting, or changing CloudTrail, AWS Config, and GuardDuty.
- Deny leaving the AWS Organization.
- Deny actions by the root user.
- Deny the use of regions the organization doesn't use, except for global services such as IAM, CloudFront, and Route 53.

On production accounts they **SHOULD** also deny write actions to every principal except the production deployment role, `DevOpsOperator`, `DevOpsAdmin`, `VendorIncidentSupport`, and the break-glass identity **[target]**.

### Granting, reviewing, and removing access

1. Access is requested through the work tracker, for a named person, and approved by the DevOps lead. The DevOps lead's own access is approved by the DevSecOps lead or the IT Director. Vendor access also needs approval from the engagement owner.
2. The DevSecOps lead reviews access at least quarterly, and records the review.
3. Access is removed within one business day when a person leaves the team or the engagement, and the secrets they could read are rotated where the role allowed it.

## Rationale

Approval rules hold only if production can't be changed around them. Giving vendor developers broad rights in UAT keeps them productive, while view-only access in production lets them support the system without being able to change it or read its data. Making production write access temporary and tied to a change request keeps every change traceable, including changes made by the internal team.

## Compliance

| Check | How |
| --- | --- |
| Role assignments match this standard | Quarterly access review of IAM Identity Center assignments |
| No IAM users or access keys for people | IAM credential report, checked monthly **[target]** |
| No roles trusting outside accounts | IAM Access Analyzer external access findings **[automated]** |
| Use of on-request and break-glass access | Alerts on each sign-in, reviewed afterwards |
| Guardrails in place | Service control policies defined in infrastructure as code and reviewed in pull requests **[review]** |

Exceptions follow the process in [Governance](../governance/README.md#exceptions).

## References

- [AWS managed policies for job functions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)
- [AWS IAM Identity Center permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
- [Temporary elevated access management (TEAM) for IAM Identity Center](https://aws-samples.github.io/iam-identity-center-team/)
- [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-09 | Benjie Velarde | Initial draft |
