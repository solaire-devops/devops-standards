# Data and API Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/data-and-api.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Relational database schemas, migrations, queries, HTTP APIs, and API contracts |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [security.md](./security.md), [nestjs.md](./nestjs.md), [python.md](./python.md) |

## Purpose

Consistent database design, safe schema change, and predictable HTTP APIs. The examples use PostgreSQL and REST. The rules apply to any relational database and ORM or migration tool.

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

- **Never edit a migration that has been applied or merged.** Add a new one.
- One concern per migration, with a descriptive name that includes the work item: `abc_123_add_audit_correlation_index`.
- **Read the generated SQL** before committing. Tools can propose a drop and re-create where you need a rename or a data move.
- Hand-written SQL (`CHECK`, trigger, extension, partial index) goes in the migration, is idempotent where possible, and is documented.
- **Backward compatible by default: expand, migrate, contract.** The old application version MUST keep working while the new schema is live. Add nullable columns or defaults first, backfill, switch the code, and only then drop or tighten in a later migration.
- Destructive changes (drop a table or column, narrow a type, add `NOT NULL` without a default) need a note in the pull request on data impact and how to roll back or restore.
- Run backfills over many rows in batches without long locks. Large data moves belong in a worker job, not a migration.
- Migrations MUST run on a database that already holds data, not only an empty one. CI applies them to a fresh database and checks for schema drift **[automated]**.
- A migration MUST NOT depend on application code that may change later. Describe tables inline instead of importing models.
- Seeds are **idempotent**: running twice changes nothing. Separate reference data (all environments) from development fixtures (never in production).
- Application database roles have least privilege. Migrations run under a separate migration role.
- Create indexes on large tables without blocking writes (for example `CREATE INDEX CONCURRENTLY` on PostgreSQL) where the dialect allows it.
- Write a working rollback where the tool supports it. If a change is irreversible, say so in the migration.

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
| Idempotency | `PUT`, `DELETE`, and state-setting commands are idempotent. A retried `POST` that creates records takes an idempotency key or a natural unique key |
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
