# Infrastructure as Code Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/infrastructure-as-code.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Terraform and HCL, and the principles for any infrastructure-as-code tool (for example AWS CDK) |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [ci-cd.md](./ci-cd.md), [security.md](./security.md#infrastructure), [observability.md](./observability.md) |

## Purpose

Rules for infrastructure that is reviewable, repeatable, and safe to change. The Terraform rules add to what `fmt`, `validate`, `tflint`, and a policy scanner such as Checkov already check.

## Principles for any tool

- **Everything is code.** Infrastructure changes go through code and review, never by hand in the console.
- **The pipeline applies changes**, from the branch that owns the environment, never from a workstation. Review the plan, not only the diff.
- **Environments differ in values, not in structure.** Compose the same modules in each environment and change only inputs.
- **No hard-coded account IDs, ARNs, regions, CIDR blocks, or environment names inside modules.** They are inputs.
- **Pin versions** of the tool, providers, and modules. Commit the lock file.
- **State is never committed.** Use remote state with locking and encryption.
- **Least privilege, private by default, encrypted at rest and in transit.**

## Terraform

### Layout

- **Modules** live in `modules/<name>/` and hold one concern (`network`, `database`, `security`, `service`, `monitoring`). **Environments** live in `envs/<env>/` and only compose modules and set values.
- Every module has `main.tf`, `variables.tf`, `outputs.tf`, and `versions.tf`. When `main.tf` grows past about 300 lines, split by topic into named files (`ecs.tf`, `iam.tf`, `edge.tf`). Never split by resource type alone (`all_roles.tf`).
- Every module has tests (`tests/*.tftest.hcl`) that cover its validation rules and its plan. A new variable validation or a new resource needs a matching test.
- A module MUST NOT configure a provider. Providers are configured once, in the environment's `providers.tf`.
- `backend.tf` holds the remote state configuration and nothing else.

### Style and naming

- 2 spaces, `terraform fmt` output, no manual alignment fights. Run `terraform fmt -recursive` before committing **[automated]**.
- `snake_case` for resource labels, variables, outputs, and locals. Name the only instance of a resource type in a module `this` (`aws_db_subnet_group.this`). Use a descriptive label when there is more than one.
- **Don't repeat the resource type in the label**: `aws_s3_bucket.logs`, not `aws_s3_bucket.logs_bucket`.
- Real resource names follow `<service>-<env>-<role>`, built from a name variable, never typed in full.
- Order inside a resource block: `count` or `for_each` first, then arguments, then nested blocks, then `lifecycle`, then `depends_on`. Separate groups with a blank line.
- Use `for_each` over `count` for anything that isn't a simple on or off switch, so an item's address doesn't change when the list is reordered.
- Keep expressions readable. Move a non-trivial expression into a `locals` block with a name, and comment *why* a condition exists.

### Variables, outputs, and values

- Every variable has a `description` and a `type`. Add `validation` with a clear `error_message` for any value that has a format or range, such as an environment name pattern.
- Provide a `default` only when it's safe in production. Required choices have no default.
- Mark anything secret with `sensitive = true` on the variable and the output. **Secrets never appear in `.tfvars`, in code, or in plan output.** Use the secrets manager.
- Every output has a `description`. Output what other modules or workflows need, not everything.
- Pin the account in the provider (`allowed_account_ids`), so a mix-up fails closed.
- Pin versions: `required_version` as a range (`>= 1.11, < 2.0`), providers with `~>` (`~> 6.0`), and module sources by version or path. Commit `.terraform.lock.hcl`.

### Security and cost

- **Least privilege.** Roles carry the permissions boundary and the IAM path passed to the module. No `*` actions or resources unless a comment explains the unavoidable reason.
- Encrypt at rest with the module's KMS key, require TLS, keep data stores in private subnets, and keep public access blocked by default.
- Tags come from the provider's `default_tags` and satisfy the organization's tag policy. Add resource tags only for what is specific to that resource.
- Set a log retention period and a budget alert on anything that bills by use.
- **Policy-scanner skips need a reason.** `# checkov:skip=CKV_AWS_338:<reason>`. See [general.md](./general.md#suppressions).
- Don't use `-target`, `terraform import` in a pull request without a note, or `prevent_destroy = false` on a data store without a recorded decision.

### Pipeline checks

Run these in CI and block merge **[automated]**:

- `terraform fmt -check -recursive`
- `terraform validate`
- `terraform test`
- `tflint` with the recommended preset and the provider plugin
- A policy scanner such as Checkov
- A plan, posted for review, before any apply

## AWS CDK and other code-based tools

- The same principles apply: review, pipeline apply, no console changes, least privilege, and private by default.
- Run the synthesis step (`cdk synth`) in CI and test constructs with assertions.
- Keep stacks small and named for one concern. Pass environment values in as configuration, not as literals.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
