# NestJS Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/nestjs.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | NestJS APIs and background workers |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [typescript.md](./typescript.md), [data-and-api.md](./data-and-api.md), [security.md](./security.md) |

## Purpose

Rules for building maintainable, secure NestJS services. The recommended architecture is a **modular monolith with workers**: one deployable API with clear module boundaries, and background jobs in a separate worker process.

## Module layout

One folder per feature, holding everything that feature owns:

```text
users/
  users.module.ts       # wiring only
  users.controller.ts   # HTTP surface
  users.service.ts      # use cases and orchestration
  users.rules.ts        # pure business rules, no I/O
  users.dto.ts          # DTO classes built from shared contract schemas
  users.rules.spec.ts   # unit tests next to the code
```

- A module declares its `controllers` and `providers` and **exports only what other modules need**. Don't import another module's service file directly. Import its module and inject the exported provider.
- **No circular module dependencies.** `forwardRef` is a smell. Extract the shared piece into its own module.
- Cross-cutting concerns (authentication, audit, database, correlation ids) are their own modules, applied globally (guards, interceptors) or by decorator.
- Don't create `shared/` or `utils/` dumping grounds. Put code in the feature that owns it, or in a small `common/` folder if it's truly framework-level.
- Pick one HTTP adapter (Express or Fastify) per application and use its request and reply types consistently. Don't mix adapter-specific middleware.

## Controllers

Controllers are **thin**. They do four things: validate input (DTOs), declare authorization (decorators), call one service method, and return the contract type. They contain no business rules and never touch the database layer.

- Route paths are plural `kebab-case` nouns (`@Controller('audit-events')`). Set any global prefix once, and don't repeat it.
- Use the right verb and status. `GET` reads, `POST` creates (`201`) or runs a command, `PATCH` partially updates, `PUT` replaces, `DELETE` removes. Set `@HttpCode` where the default is wrong.
- **Declare the response schema** so output is validated and documented, and annotate the return type with the contract type.
- **Every route declares its authorization**: a permission decorator, or an explicit `@Public()`. A route with neither is a bug, and the global guards default to deny. Keep permission names in exported constants.
- **Pin it with a test.** A test that lists the intended authorization of every route, and fails when a new route isn't in the list, catches omissions **[automated]**. Add your route to the list in the same pull request.
- Routes that read personal data or perform critical actions declare their audit behavior, with a decorator or audit calls in the service. A similar test pins audit declarations **[automated]**.
- Build the caller from the request through one helper that returns an explicit **actor** object. Pass the actor to the service. Services don't read the request.

## Services and rules

- Services hold use cases: load, apply rules, persist, audit. They are `@Injectable()` classes with constructor injection.
- **Extract decisions into pure functions** in `*.rules.ts`: "what changes", "is this transition allowed", "may the last administrator be removed". They take plain data and return plain data, so they can be tested exhaustively without a database.
- Multi-step writes run in **one transaction**. An audit event and the change it describes succeed or fail together where required.
- Editable records carry a `version`. An update with a stale version fails with `409 Conflict`.
- Methods take typed parameters or a typed options object, never `any` or raw request bodies. Return contract types, or domain types mapped to them in one place.
- Keep methods short. A service that passes about 300 lines is probably two services.

## Validation and DTOs

- **Schemas live in the shared contract package** and are shared with the web client. The API wraps them as DTOs. Don't write a second validation scheme for the same shape and don't duplicate a schema in the API. See [data-and-api.md](./data-and-api.md#api-contracts).
- Validate **everything that enters**: body, query, route params, and headers that matter. Validate what leaves too.
- Decide explicitly how unknown properties are handled. Never pass a request object straight into the database layer. Map the fields you accept.
- Constrain every string (trim, min, max), every number, and every array length. Lists have a maximum `limit`.
- Normalize at the schema (trim, lower-case emails), so services see clean data.

## Dependency injection and configuration

- Constructor injection with `private readonly`: `constructor(private readonly users: UsersService) {}`. No `new` for providers, no static singletons, and no service-locator calls such as `ModuleRef.get` in business code.
- Non-class providers use a named injection token constant, not a bare string.
- Read configuration through a typed, validated config provider. Don't read the environment in services. Invalid configuration stops the process at boot.
- Enable shutdown hooks. Providers that hold resources (connections, timers, batches) implement `OnModuleDestroy` and flush or close them.

## Authentication and authorization

- Authentication is a global guard. Authorization is a global permissions guard.
- Permissions are `domain.action` strings, defined as constants and stored in the database. Roles are data, editable by administrators. Code checks **permissions, never role names**.
- Check authorization for the **specific resource** as well as the route ("can this actor edit this user?"), in the service or rules.
- Never trust ids or flags from the client for who the actor is. The actor comes from the session.
- Administrative safeguards (the last administrator can't be removed, nobody edits their own permissions) are rules with tests, not UI hints.

## Errors

- Throw Nest HTTP exceptions (`NotFoundException`, `ConflictException`, `ForbiddenException`, `UnprocessableEntityException`). Domain errors may be used if one exception filter maps them to HTTP. Don't return `null` to the controller for "not found".
- Every non-2xx response matches the shared error schema. Don't invent another error shape. See [data-and-api.md](./data-and-api.md#rest-api-design). An error body never carries stack traces, SQL, internal ids, or personal data.
- `401` is not signed in. `403` is not allowed. `404` is not found, and is also used for resources the caller may not know exist. `409` is a state or version conflict. `422` is a business-rule failure. `400` is a malformed request.
- Log unexpected errors once, at the boundary, with the correlation id, and return a generic `500`.

## Logging and observability

- `private readonly logger = new Logger(UsersService.name)`. No `console.*` **[automated]**.
- Don't log request bodies, headers, tokens, session ids, or personal data. Log ids, outcomes, and durations.
- Every request carries a server-generated correlation id. Include it in logs and audit rows. Never accept it from the client.
- Metrics use bounded label values and no personal data. See [observability.md](./observability.md).
- The health route stays cheap, public, and free of detail.

## Persistence

- Access the database only through the shared data-access layer. No second client and no ad hoc connections.
- **Select what you need.** Use `select` and `include` deliberately. Never return a database model straight to the client, because it can carry fields the contract doesn't name.
- **Every list endpoint is paginated** with a bounded `limit`, a stable sort order, and an index that supports it.
- Avoid N+1 queries. Batch with `include`, an `in` query, or a join.
- Raw SQL goes only through parameterized, tagged-template APIs. Unsafe raw-query functions with any non-constant input are forbidden.
- Business rules that must always hold are also database constraints. See [data-and-api.md](./data-and-api.md#design-rules).

## Background jobs

- Anything slow, retryable, or scheduled (imports, exports, reconciliation, maintenance) runs in the worker on a job queue, not in the request.
- Job handlers are **idempotent**: running one twice produces the same result. Use idempotency keys or unique constraints.
- Payloads carry ids, never personal data or large blobs. Define the payload with a schema and validate it on receipt.
- Set retry limits, backoff, and a dead-letter path. Log failures with the job id. Surface repeated failure through metrics.
- Imports follow a staged flow: upload, validate, stage, dry run, approved commit, audit. See [security.md](./security.md#files-and-csv).

## OpenAPI

- Generate the OpenAPI document from the schemas and routes, and commit it. When a contract or route changes, regenerate it in the same pull request. A test fails when it's stale **[automated]**.
- Every route has a summary, and every response, including errors, is declared.

## Testing

- Unit-test rules and services next to the code (`*.spec.ts`).
- Integration-test every endpoint against a real database through the application bootstrap, covering authentication, authorization (allowed and denied), validation errors, the success path, and the audit trail.
- See [testing.md](./testing.md).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
