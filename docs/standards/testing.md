# Testing Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/testing.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every repository and every package |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [version-control.md](./version-control.md#definition-of-done) |

## Purpose

Tests are how we change code safely. A feature isn't done until its acceptance criteria are covered by automated tests that run in CI.

## Test layers

Aim for many fast tests of rules, fewer of integration, and very few of the whole system. Put each test in the narrowest layer that can prove the behavior.

| Layer | Purpose | Typical tools |
| --- | --- | --- |
| Unit | Pure rules, utilities, schemas, parsers | Vitest or Jest (TypeScript), pytest (Python) |
| Integration | Endpoints and data access against a real database | The same runners, with the real database engine |
| Component | UI components by behavior | Testing Library with `user-event` |
| Database | Constraints, triggers, roles, migrations | SQL or integration tests against the production engine |
| Infrastructure | Module validation and plans | `terraform test`, policy scanners, `plan` in CI |
| End to end and browser | A few critical user paths, accessibility scans | Playwright or similar, run outside the pull request gate if slow |

## What to test

1. **Acceptance criteria and edge cases.** Every criterion has at least one test. Every edge case has a test or a note saying why it's deferred.
2. **Pure rules, exhaustively.** Decisions, schemas, parsers, and formatters get table-driven (parametrized) tests covering valid, invalid, boundary, and normalization cases.
3. **Every endpoint, through HTTP.** For each route: unauthenticated (`401`), authenticated but not permitted (`403`), validation failure (`400`), the success path, a conflict where applicable, and the audit event where one is required. A test that enumerates routes and asserts that each declares its authorization is a good safety net **[automated]**.
4. **Database rules against a real engine**, not mocks: constraints, triggers, uniqueness, migrations, and seeds run twice.
5. **Components by behavior.** What the user sees and does, including loading, empty, error, and permission-denied states.
6. **A bug fix starts with a failing test** that reproduces the bug, so it can't return.
7. **Security properties are features.** A user without a permission can't do the thing. Personal data is absent from logs and audit records. The last administrator can't be removed.

Don't test the framework, generated code, or trivial getters. Don't chase a coverage percentage. Cover behavior. Changed lines SHOULD be covered. A coverage gate on changed code MAY be added **[target]**.

## How to write a test

- **Name the behavior.** `it('rejects a duplicate email with 409')`, `test_dip_below_baseline_does_not_alert_until_window_elapses`. A failing test name should tell you what broke.
- **Arrange, act, assert**, separated by blank lines. One behavior per test. A test with many unrelated assertions is several tests.
- **Independent and repeatable.** No shared mutable state, no dependence on test order, no real network, and no dependence on today's date or the machine's time zone.
  - Inject or fake the clock.
  - Seed randomness or avoid it. Generate unique values with a counter or a UUID.
  - Each integration test creates the data it needs, through builders or factories, and cleans up or isolates it. Tests don't rely on rows left by another test.
- **No sleeping.** Wait for a condition (`findBy...`, `waitFor`, fake timers), never a guessed duration. A test that uses `sleep` is a defect.
- **Mock only at the boundary you don't own**: outbound HTTP, the identity provider, the clock, the queue. Don't mock the unit under test or your own modules, and don't mock the database for rules that depend on it. Prefer a fake with real behavior to a mock with canned answers.
- **Assert outcomes, not implementation.** Check responses, persisted state, rendered output, and emitted events. Don't assert private methods, internal call counts, or CSS class names.
- **Assert specifically.** Compare to an expected value, use an approximate comparison for floats, and match error messages when asserting a failure. Don't assert only that "no exception was raised".
- **Snapshots** only for small, stable, reviewed output, such as a generated API document. No large UI snapshots.
- **Test data is fake.** Never copy real personal data, tokens, or production records into tests or fixtures.
- Keep test code as clean as production code: helpers over copy-paste, the same naming and lint rules. Test functions MAY be longer than production functions when setup is unavoidable, but not more complex. Split a test file that passes about 800 lines.

## Component tests

- Render the component the way the application does, with its providers, through a small helper.
- **Query by what users perceive**, in this order: role (with name), label text, visible text, then a test id only when nothing accessible exists. If you need a test id, fix the markup.
- Drive the UI with `userEvent`, not `fireEvent`.
- Use `findBy...` for things that appear asynchronously and `queryBy...` to assert absence.
- Mock HTTP at the `fetch` boundary and assert what was sent.
- Cover: initial load, loading, empty, error, success, validation failure, permission-denied, and keyboard operation.
- Add an automated accessibility check (for example `jest-axe`) to page-level components **[target]**.

## Integration tests (APIs)

- Boot the application through the same setup function production uses, so global pipes, guards, and interceptors apply exactly as they do in production.
- Use one shared helper for environment, database, and signed-in sessions. Don't create another way to fake authentication.
- Assert the audit trail for every write and every audited read: action, entity, actor, outcome, and correlation id. Assert that personal data is minimized.
- Each file owns its data.

## Determinism and flaky tests

- A flaky test is a bug in the test or the code. Don't retry it away and don't skip it silently.
- A skipped test needs a reason and a tracking ID, for example `it.skip` or `pytest.mark.skip(reason=...)` with the ID and date. Review skipped tests regularly. A permanent skip isn't acceptable. A strict expected-failure marker is.
- Tests run in CI on a clean checkout with a frozen lockfile. Passing only on your machine doesn't count.
- Use strict marker or tag checking where the runner supports it, so a typo in a test category fails the run.

## Definition of "tested"

A pull request is ready for review when:

- every acceptance criterion and edge case maps to a test, or to a written deferral;
- format, lint, type-check, test, and build commands pass, plus any database or infrastructure job relevant to the change;
- new tests fail without the change and pass with it;
- no test depends on time, order, network, or another test's data.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
