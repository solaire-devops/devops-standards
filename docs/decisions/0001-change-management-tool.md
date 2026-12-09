# 0001. Change management tool

| | |
| --- | --- |
| **Status** | Proposed |
| **Date** | 2026-12-09 |
| **Deciders** | IT Director, DevOps lead, DevSecOps lead |

## Context

The [change management standard](../standards/change-management.md) requires that every production change has an approved change request before it is made, that approvals are recorded in a change management tool, and that production deployments can't go ahead without approval. The standard leaves the tool open.

What we have today:

- **Jira Service Management (JSM) Cloud, Standard plan.** Request types, forms, approval steps in workflows, and automation are available.
- **GitHub Enterprise.** Production environments can require reviewers and use custom deployment protection rules on private repositories, which other GitHub plans can't.

Since October 2024, Atlassian has made JSM's change management features available only on the Premium and Enterprise plans: the change work category, change queues, the change calendar, automated risk assessment, and CI/CD integrations, including deployment gating. Standard keeps the core service desk features.

Deployment gating is the feature that matters most here. With it, a GitHub deployment to a gated environment pauses, JSM raises a change request, and the deployment continues only once the change approver approves it.

## Options considered

### 1. Keep JSM Standard and build the missing pieces

- **Change requests:** a "Production change" request type with a form holding every field the standard requires, on a "Service request with approval" work type. The workflow has approval steps for the product owner, the technical approver, and the change approver.
- **Emergency and standard changes:** an emergency request type with one approval and a retrospective review status. A standard change request type that automation approves automatically.
- **Deployment gate:** a job at the start of the production deployment workflow reads the change request key, calls the Jira REST API, and fails unless the request is approved and names the version being deployed. The Jira API token is a secret of the production environment, so only approved runs can read it.
- **Protecting the gate:** the workflow files are owned by the DevOps team in `CODEOWNERS`, so a pull request can't remove the gate without their review. The environment's required reviewers still apply.
- **Freeze periods:** a shared calendar, checked by the change approver.

Pros: no extra licence cost, and the team can start immediately. Everything the standard requires is covered.

Cons: the team maintains the gate script and the JSM configuration. The gate lives in the workflow, so it's weaker than a protection rule on the environment, and it relies on code review to stay in place. There's no change calendar and no risk scoring. Standard has lower automation limits.

Rough effort: three to five days to configure JSM, and one to two days to build and test the gate.

### 2. Upgrade JSM to Premium

- Native change requests with standard, normal, and emergency types, and change queues.
- Deployment gating as a custom deployment protection rule on the GitHub `production` environment, set up through the GitHub for Atlassian app and a `.jira/config.yml` file. Because it's attached to the environment, editing the workflow can't remove it.
- A change calendar for freeze periods, and automated risk assessment.
- A 99.9% uptime SLA, which Standard doesn't offer.

Pros: a supported, built-in feature in place of custom code. The strongest enforcement of the standard.

Cons: cost. The plan applies to **every agent on the JSM site**, not only the DevOps team. At Atlassian's list prices in December 2026, monthly billing, Standard is about USD 17.65 and Premium about USD 44.27 per agent per month. The difference is about USD 26.60 per agent per month, or about USD 320 per agent per year: roughly USD 3,200 a year for 10 agents and USD 16,000 a year for 50. Prices vary with the number of agents and the billing term, and Atlassian introduces usage-based billing from 3 December 2026, so a quote is needed. Community reports mention some setup problems with gating, so pilot it first.

### 3. A different tool, such as ServiceNow ITSM or Freshservice

Pros: mature change management modules.

Cons: a second service management tool alongside JSM, or a migration of the existing service desk. Higher cost and a longer implementation than either option above. Neither offers anything the standard needs that JSM Premium lacks.

### 4. GitHub only

Change requests as GitHub issues with forms, and approval through environment reviewers.

Pros: no new tool.

Cons: every approver, including the product owner, the change approver, and the IT Director, would need a GitHub Enterprise seat. No proper approval workflow, change types, or calendar. The records are weak for audit, and vendors would need GitHub access to raise requests.

## Decision

Proposed, in two steps:

1. **Now: option 1.** Build change management on JSM Standard, with the deployment gate in the pipeline. It costs nothing, it can start this month, and it meets the standard.
2. **In parallel: get a quote for option 2.** Upgrade to JSM Premium if the cost is acceptable to the IT Director. If we do, replace the custom gate with JSM deployment gating and retire the script.

Options 3 and 4 are rejected.

Once production deployment is held by the internal team, as the [cloud access standard](../standards/cloud-access.md) requires, the main risk is a change deployed without a recorded approval, not a change deployed by someone outside the team. The pipeline gate in option 1 covers that risk. Premium makes the control stronger and removes the maintenance work, so it's worth buying if the price is proportionate. But the standard shouldn't wait for it.

## Consequences

- The [change management standard](../standards/change-management.md#approval) names JSM as the change management tool.
- The DevOps lead owns the JSM change configuration and the deployment gate. The DevSecOps lead reviews the gate's design.
- A Jira service account and API token are needed for the gate. The token is stored only as a secret of the production environment, and rotated at least yearly.
- Vendors raise change requests through the JSM customer portal.
- Follow-up: request a JSM Premium quote, including the current number of agents on the site, and record the outcome by updating this record.
- Follow-up: the change approver role is still to be decided. See the [standard](../standards/change-management.md#approval).

## References

Checked on 2026-12-09:

- [Updating your incident, problem, and change management capabilities (Atlassian)](https://support.atlassian.com/jira-service-management-cloud/docs/updating-your-incident-problem-and-change-management-capabilities/)
- [Use deployment gating with GitHub (Atlassian)](https://support.atlassian.com/jira-service-management-cloud/docs/use-deployment-gating-with-github/)
- [Jira Service Management pricing (Atlassian)](https://www.atlassian.com/software/jira/service-management/pricing)
- [Add an approval step to a workflow (Atlassian)](https://support.atlassian.com/jira-service-management-cloud/docs/add-an-approval-to-a-workflow/)
- [Configuring custom deployment protection rules (GitHub)](https://docs.github.com/actions/deployment/protecting-deployments/configuring-custom-deployment-protection-rules)
- [Deployments and environments (GitHub)](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
