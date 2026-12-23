# Data and API Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.2 |
| **Source** | `docs/standards/data-and-api.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Relational database schemas, migrations, changes to production databases, queries, HTTP APIs, and API contracts |
| **Last reviewed** | 2026-12-23 |
| **Related** | [general.md](./general.md), [security.md](./security.md), [nestjs.md](./nestjs.md), [python.md](./python.md), [change-management.md](./change-management.md), [requirements-and-design.md](./requirements-and-design.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

Consistent database design, safe schema change, and predictable HTTP APIs. The examples use PostgreSQL and REST. The rules apply to any relational database and ORM or migration tool.

[Production database changes](#production-database-changes) implement OLG-IT-PRC-021. Where this standard and the procedure differ, the procedure wins.

## Database naming

| Thing | Convention | Example |
| --- | --- | --- |
| Table | `snake_case`, plural | `user_roles` |
| Column | `snake_case` | `display_name` |
| Primary key | `<entity>_id` | `user_id` |
| Foreign key column | `<referenced entity>_id`, with a role prefix when ambiguous | `supervisor_user_id` |
| Boolean | `is_` or `has_` prefix | `is_active` |
| Timestamp | `<event>_at`, with time zone | `created_at`, `deactivated_at` |
| Business date | `date`, in a documented time zone | `contact_date` |
| Actor columns | `created_by_user_id`, `updated_by_user_id` | |
| Optimistic concurrency | integer `version`, default 1 | |
| Index and constraint | The tool's default name (`<table>_<columns>_key`, `_idx`). Name hand-written ones the same way | `users_email_key` |
| ORM model | `PascalCase`, singular | `UserRole` |
| ORM field | The language convention | `displayName` or `display_name` |
| Enum | `PascalCase` in code, `snake_case` in the database | `AuditOutcome` and `audit_outcome` |

Where the ORM uses different names from the database, map them explicitly. Don't let the two drift.

## Design rules

- **UUID keys** (or another opaque, stable key) for entities. Legacy or business identifiers are attributes, not keys.
- **Deactivate, don't delete** lookup and reference rows, so history still resolves. A hard delete of business data needs a retention decision.
- **Constraints belong in the database**, not only in code: `NOT NULL`, `UNIQUE`, foreign keys, and `CHECK` (lower-case email, non-negative counts, date ordering). Code validation gives friendly errors. The constraint is the guarantee. Document hand-written constraints.
- **Nullable means "unknown or not applicable"**, with a documented meaning. Don't use empty strings or sentinel values instead of `NULL`.
- **Index for the access path.** Index every foreign key and every column used to filter or sort in a list endpoint, and use a trigram or full-text index for text search. Check new heavy queries with `EXPLAIN`. Don't index speculatively.
- **Append-only tables** (audit, status events) are protected by trigger and database role, not by convention.
- **Classify personal data.** Store the minimum, never in free-text columns that are hard to purge, and record retention. See [security.md](./security.md#personal-data).
- Keep point-in-time copies such as `*_display_name` snapshots only where history needs them, and say so in the schema documentation.
- Store money-like or measured values with explicit units and precision (`numeric`, not floating point).
- Keep a schema document that records the constraints and roles that sit outside the ORM.

## Migrations

The schema definition or the migration history is the source of truth. The database changes only through migrations.

- **Never edit a migration that has been applied or merged.** Add a new one. The script that runs in production is byte for byte the script that was approved. See [Script immutability](#production-database-changes).
- One concern per migration, with a descriptive name that includes the work item: `abc_123_add_audit_correlation_index`.
- **Read the generated SQL** before committing. Tools can propose a drop and re-create where you need a rename or a data move.
- Hand-written SQL (`CHECK`, trigger, extension, partial index) goes in the migration, is idempotent where possible, and is documented.
- **Backward compatible by default: expand, migrate, contract.** The old application version MUST keep working while the new schema is live. Add nullable columns or defaults first, backfill, switch the code, and only then drop or tighten in a later migration.
- Destructive changes (drop a table or column, narrow a type, add `NOT NULL` without a default) need a note in the pull request on data impact and how to roll back or restore. For production, see the [review checklist](#script-review).
- Run backfills over many rows in batches without long locks. Large data moves belong in a worker job, not a migration.
- Migrations MUST run on a database that already holds data, not only an empty one. CI applies them to a fresh database and checks for schema drift **[automated]**.
- A migration MUST NOT depend on application code that may change later. Describe tables inline instead of importing models.
- Seeds are **idempotent**: running twice changes nothing. Separate reference data (all environments) from development fixtures (never in production).
- Application database roles have least privilege. Migrations run under a separate migration role.
- Create indexes on large tables without blocking writes (for example `CREATE INDEX CONCURRENTLY` on PostgreSQL) where the dialect allows it.
- Write a working rollback where the tool supports it. If a change is irreversible, say so in the migration.

## Production database changes

A change to the structure, content, or behavior of a production database follows these rules as well as [Migrations](#migrations). That covers schema changes, data corrections, migrations, backfills, stored procedure and view changes, index and partitioning changes, and permission changes. It is also a change request, and follows [change-management.md](./change-management.md). These rules add the database-specific controls on top.

A database change fails differently from an application change. An application can usually be reversed by redeploying the previous version. A script that has changed or deleted rows has changed state, and recovery needs a restore, a rollback script, or a documented forward fix. Where the data is a wallet balance, a gaming credit, or a transaction record, a wrong change creates or destroys value, and becomes a regulatory matter and not an availability one.

1. Every production database change **MUST** have a **Database Change Record** linked to an approved change request.
2. A person other than the author **MUST** review every script. The author is never the only reviewer or approver.
3. The script **MUST** run successfully against a representative non-production environment holding masked or synthetic data before production approval is sought. See [test-data.md](./test-data.md).
4. A recovery arrangement fit for the risk (backup, snapshot, rollback script, or documented forward fix) **MUST** be confirmed in place, and complete, before execution starts. A backup still running when the script starts isn't one.
5. Control totals **MUST** be defined before execution and reconciled after it. A change whose outcome can't be reconciled isn't approved.
6. Execution logs, script versions, and reconciliation evidence are retained.

### Classification

Record the class on the Database Change Record. It sets the review depth, the approval path, and the reconciliation.

| Class | Examples | Approval | Reconciliation |
| --- | --- | --- | --- |
| Low Risk | An index; a non-blocking column with a default; a view change with no change in meaning | Peer review and the Change Manager. A standard change where a pre-approved pattern exists | Row counts before and after |
| Medium Risk | A change to existing columns; a constraint; a stored procedure; a data correction that doesn't touch balances; any irreversible change not classed higher | Peer review and the CAB | Row counts and a sample of affected records |
| High Risk | A data migration; a bulk backfill; a partitioning change; any change to a table of transactional records | Peer review, the CAB, and the IT Director | Full control totals, before and after |
| Balance-Affecting | Wallet balances, gaming credits, transaction records, bonus or loyalty values, reconciliation data | Peer review, the CAB, the business owner, and Finance | Full control totals, with business owner and Finance sign-off before and after |

1. Where the class is uncertain, treat it as the higher one. The author doesn't optimize this decision.
2. A change that touches a system supporting licensed gaming operations or player funds is High Risk or Balance-Affecting, however small the script. A one-line `UPDATE` on the wallet table is Balance-Affecting.
3. An **irreversible change** (one that a redeploy or a rollback script can't undo, such as a column drop, a destructive migration, or a transformation that discards the old value) is **Medium Risk or above, always**.

### Script review

The reviewer confirms each item and records the result. A review that can't confirm an item returns the script. Approval with a caveat isn't approval.

| Check | What the reviewer confirms |
| --- | --- |
| Bounded scope | The `WHERE` clause or predicate limits the change to the intended rows. An unbounded `UPDATE` or `DELETE` is rejected |
| Destructive statements | Every `DELETE`, `TRUNCATE`, `DROP`, and unbounded `UPDATE` is identified, justified, and covered by the recovery arrangement |
| Re-run safety | The script can't run twice, or gives the same result if it does. Interrupted scripts get re-run |
| Transactions | Partial application leaves the data valid |
| Referential integrity | Foreign keys, constraints, and dependent records are accounted for |
| Backward compatibility | While the application and database are deployed separately, the schema works with both the current and the incoming application version. The usual answer is expand and contract |
| Locks | The expected lock time is understood and acceptable for the window |
| Performance | Validated against representative production volume, not a small dataset |
| Control totals | They are meaningful, and would detect a wrong outcome |
| Recovery | It would genuinely restore the prior state within an acceptable time |
| No secrets or personal data | No credentials, keys, or identifiable data in the script |
| Non-production run | Evidence that it ran against masked data, with the result |
| **Script immutability** | A hash of the approved script is recorded on the Database Change Record and checked at execution |

Backward compatibility is the check most often missed when the application and database are deployed separately. For the minutes or hours between the migration and the application release, both versions must work against the changed schema.

### Execution

| Stage | Owner | Action |
| --- | --- | --- |
| Author, classify, validate | Script author | Writes the script, commits it, classifies it, defines the control totals and recovery, and runs it against masked non-production data |
| Review | Script reviewer | Completes the checklist and records the script hash |
| Raise | Script author | Raises the change request with the Database Change Record attached |
| Authorize | CAB and approvers | Approve per the class. The business owner and Finance validate a Balance-Affecting change |
| Prepare | Executor | Confirms the recovery arrangement is in place and complete |
| Capture before | Executor | Captures the before control totals **immediately** before execution |
| Execute | Executor | Runs the script as a named privileged account or the deployment identity, after confirming the hash matches the approved script. The executor is not the author |
| Capture after, reconcile | Executor | Captures the after totals and reconciles them against the expected effect |
| Verify | Change Tester | Confirms the application behaves as expected |
| Close | Change Manager | Closes the request with the logs, reconciliation evidence, and sign-offs |

1. The script author **MUST NOT** run their own script against production by default. Where a pipeline runs migrations, the deployment identity executes, started by someone other than the author, and the pipeline checks the script hash.
2. Capture the before totals just before execution, not the afternoon before. Anything that changed in between makes the comparison meaningless.
3. For a Balance-Affecting change, the business owner and Finance sign off the reconciliation after execution.

### When reconciliation doesn't match

1. **Stop.** The change isn't declared successful.
2. The executor tells the Change Manager and the business owner at once, and invokes the recovery arrangement on the record.
3. Where player balances, wallet transactions, or gaming credits are affected, raise a security incident, and assess it for regulatory notification.
4. The failed change is reviewed at the next CAB, even if recovery worked. The root cause records why review and validation missed it. The script is revised and re-reviewed before a second attempt, and isn't re-attempted until the cause is understood.

Late in an execution window there is a strong pull to treat a small variance as explainable. That instinct turns a contained problem into a reconciliation investigation weeks later. If the numbers don't match, the change stops.

### Emergency database changes

1. Peer review is compressed, not skipped. A second person reviews the script before it runs, even if the review is verbal and recorded afterwards.
2. A backup or snapshot is taken before execution. This isn't compressible: a script run with no recovery arrangement isn't an emergency change, it's an unrecoverable one.
3. Control totals are captured before and after, even under time pressure.
4. The Database Change Record is completed within 24 hours. A Balance-Affecting emergency change needs Finance told at execution, and the reconciliation signed off within 24 hours.
5. Retrospective CAB review is mandatory. Direct, unrecorded production database changes are prohibited, including during an incident.

### The Database Change Record

| Field | Completed by |
| --- | --- |
| Change request reference, database and environment, description | Script author |
| Class, irreversible (yes or no), destructive statements present | Script author |
| Script location and version, non-production run date and result | Script author |
| Control totals defined, recovery arrangement | Script author |
| Approved script hash, review checklist completed by and date | Script reviewer |
| Business owner and Finance validation (Balance-Affecting only) | Business owner, Finance |
| Recovery confirmed in place, before totals, executed by and date and time, after totals, reconciliation result | Executor |
| Business owner and Finance sign-off (Balance-Affecting only) | Business owner, Finance |
| Application verification result | Change Tester |

IT Security (GRC) samples executed changes each quarter for a linked change request, a recorded review, a non-production run, and reconciliation. The sample also tests the separation of author, reviewer, and executor, which an auditor is most likely to test directly.

## Queries and transactions

- Access the database through one data-access layer or package. Only that layer imports the ORM.
- Always bound result sets (`take` or `limit`, with a maximum) and give them a stable `ORDER BY` that ends in a unique column.
- Select only the columns you need. Don't return database rows to clients without mapping them to a contract type.
- Avoid N+1 queries. Load related rows with a join or a batched query.
- Wrap multi-statement changes in a transaction. Keep transactions short and free of network calls or sleeps.
- **Optimistic concurrency.** Update with `WHERE id = ? AND version = ?` and treat zero rows updated as a conflict.
- Parameterize all raw SQL. Never concatenate.
- Test against the database engine you run in production. If development uses a different engine, gate dialect-specific code explicitly and cover it with a test on the production engine.

## REST API design

All routes live under one common prefix, such as `/api`.

| Topic | Rule |
| --- | --- |
| Paths | Plural `kebab-case` nouns. Nest only for true ownership: `/api/users/{userId}/roles`. A non-CRUD action is a sub-resource verb: `POST /api/users/{userId}/deactivate` |
| Methods | `GET` is safe and cacheable. `POST` creates or runs a command. `PATCH` partially updates. `PUT` replaces. `DELETE` removes. `GET` never changes state |
| Identifiers | UUID strings in the path, validated by a schema |
| JSON | `camelCase` properties. ISO 8601 UTC strings for instants. `YYYY-MM-DD` for business dates. `null` for known-empty. No `undefined` |
| Lists | `?limit=&offset=` (or a cursor), with a default and a maximum. The response is an object with the plural resource name and a `total`, for example `{ "users": [...], "total": 42 }`, never a bare array. Filters are named query parameters |
| Status codes | `200` read or update, `201` created, `204` no body, `400` malformed or failed validation, `401` not signed in, `403` not allowed, `404` not found, `409` conflict (stale `version`, duplicate), `422` business rule failed, `429` rate limited, `5xx` server fault |
| Errors | One error body shape for every non-2xx response, with a status code, an error name, a message, per-field errors on validation failures, and optionally a stable machine-readable `code`. Never stack traces, SQL, internal ids, or personal data. The correlation id travels in a response header |
| Idempotency | `PUT`, `DELETE`, and state-setting commands are idempotent. A retried `POST` that creates records takes an idempotency key or a natural unique key. A wallet, payment callback, credit transfer, or loyalty accrual **MUST** state how a replay is prevented, and have a test that replays it. See [requirements-and-design.md](./requirements-and-design.md#duplicate-processing) |
| Concurrency | Editable resources return `version`. Updates send it back and get `409` when it's stale |
| Authorization | Declared on every route. The permission names the capability, not the screen |
| Personal data | Return only what the screen needs. No personal data in query strings, because they are logged, except where a search requires it, and then it isn't recorded in audit metadata |
| Compatibility | Additive changes (a new optional field, a new endpoint) are compatible. Renaming, removing, or tightening a field is breaking and needs a new path or version, a deprecation window, and a decision record if clients outside the repository exist |

## API contracts

Define every request and response shape **once**, in a machine-readable schema (for example Zod or OpenAPI). The API validates with it and the clients derive their types from it.

- One folder or module per feature.
- Naming: `<thing>Schema` for the schema and `<Thing>` for the inferred type. Requests end in `Request`, responses in `Response`, query strings in `Query`, and path parameters in `Param`.
- Reusable primitives (email, identifier, reason) live next to their feature or in a common module. Reuse them. Don't redefine them.
- **Constrain every field**: trim, minimum and maximum length, a pattern for formats, integer ranges, and bounded arrays. An unbounded string in a contract is a bug.
- Document fields with doc comments. They flow into the generated API document.
- A generated API document (OpenAPI) is committed. After any contract or route change, regenerate it. A test fails when the committed file is stale **[automated]**.
- Cover schemas with tests: valid, invalid, boundary values, and normalization.

## Imports and files from the outside

Rules for CSV and file ingestion are in [security.md](./security.md#files-and-csv). The data rules above apply as well: staged tables, row-level rejection reasons, a dry run before commit, and an audit record of who imported what.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-021 v1.2. Production database changes: the Database Change Record, risk classes with irreversible changes at Medium or above, the script review checklist with backward compatibility, destructive statements and script hash, execution by someone other than the author, control totals and reconciliation, failure handling, emergency changes. Replay protection for wallet and payment APIs |
