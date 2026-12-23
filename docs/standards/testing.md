# Testing Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.2 |
| **Source** | `docs/standards/testing.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every repository and every package, and every change that reaches production |
| **Last reviewed** | 2026-12-23 |
| **Related** | [general.md](./general.md), [version-control.md](./version-control.md#definition-of-done), [requirements-and-design.md](./requirements-and-design.md), [release-management.md](./release-management.md), [test-data.md](./test-data.md), [ci-cd.md](./ci-cd.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

Tests are how we change code safely. A feature isn't done until its acceptance criteria are covered by automated tests that run in CI.

The first half of this document is about writing good tests. The second half, from [Test types by change](#test-types-by-change), is about the evidence a change needs before production, and who accepts it. It implements OLG-IT-PRC-022. Where this standard and the procedure differ, the procedure wins.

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

1. **Acceptance criteria and edge cases.** Every criterion has at least one automated test, as set out in [Acceptance criteria and automated coverage](#acceptance-criteria-and-automated-coverage). Every edge case has a test or a note saying why it's deferred.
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

## Acceptance criteria and automated coverage

1. Every acceptance criterion agreed under [requirements-and-design.md](./requirements-and-design.md#business-requirements) **MUST** be covered by an automated test that **fails without the change and passes with it**, unless a written deferral is recorded. A failing pipeline gate blocks the change.
2. A deferral says which criterion, why it can't be automated yet, and who owns closing it. It is recorded on the change request, and the number of deferrals is reported.
3. A test that passes whether or not the change is present isn't coverage. Review the test, not just the checkmark **[review]**.

## Test types by change

This table is a floor. The Change Tester can require more where the change warrants it.

| Test type | Purpose | Required before production |
| --- | --- | --- |
| Functional | The change does what the requirement says | Every change |
| Regression | Existing behavior still works | Every change, scoped to the components it touches |
| Automated coverage of acceptance criteria | Each criterion is met, repeatably | Unless a written deferral is recorded |
| Integration | Interactions with other applications, APIs, and third parties | Where the change touches an integration |
| Security gates (SAST, SCA) | Weaknesses the change introduces | Every change. Results are recorded. See [ci-cd.md](./ci-cd.md#quality-and-security-gates) |
| Dynamic analysis (DAST) | Runtime weaknesses in a running candidate | As [ci-cd.md](./ci-cd.md#dynamic-analysis) sets it. Never against production |
| Performance | Capacity and response under expected load | Material changes and high-volume paths |
| UAT and business acceptance | The business confirms the requirement is met | Every business-impacting change |
| Deployment verification | The change is deployed and behaving in production | Every change, with no exception |
| Rollback validation | Recovery readiness | High Risk and Balance-Affecting changes |

1. Rollback validation means the rollback is **executed**, not just written. A rollback plan that has never run is a hypothesis.
2. The person who implemented a change **MUST NOT** be the only person who tests or accepts it.
3. Testing uses masked or synthetic data. Testing against unmasked production data is prohibited. See [test-data.md](./test-data.md).

## OLG-specific coverage

Where a release touches one of these areas, the matching coverage is mandatory.

| Area | What must be covered |
| --- | --- |
| Player registration and login | Account creation, authentication, MFA enrolment, session handling, lockout |
| Account verification (KYC) | Document submission, verification state changes, rejection handling, re-verification |
| Wallet operations | Deposits, withdrawals, balance updates, concurrent transactions, failed-transaction states |
| Gaming credit transfers | Transfers between wallet and game, and reconciliation of credits issued against credits used |
| Transaction integrity | Duplicate processing, idempotent payment callbacks, recovery from partial failure |
| Sportsbook | Bet placement, settlement, void and cancellation, odds updates |
| Loyalty and tier points | Accrual calculations, tier changes, expiry |
| Payment gateway integrations | Success, decline, timeout, and callback replay, for each provider |
| Game provider integrations | Session launch, result return, and reconciliation of game outcomes |
| Logging and alerting | Security-relevant events are logged and reach the SIEM |

**Transaction integrity is the coverage most often missed.** A provider replaying a callback, a player tapping twice, a retry after a timeout, and a queue redelivering a message are all ordinary, and each can credit or debit a wallet twice. A happy-path test, run once, won't find it. Build the replay on purpose, against the protection the design states. See [requirements-and-design.md](./requirements-and-design.md#duplicate-processing).

## Business acceptance (UAT)

UAT is the business confirming that the change meets its requirement. It isn't a second round of functional testing, and it isn't a place to agree acceptance criteria for the first time.

| Stage | Owner | Action |
| --- | --- | --- |
| 1. Criteria agreed | Product Owner | Defines "done" in business terms before development starts |
| 2. Readiness | QA | Confirms functional and regression tests passed, the security gates are green, and the UAT environment holds suitable data |
| 3. Execution | Product Owner or a delegate | Runs the acceptance criteria against the change |
| 4. Defects | Product Owner and QA | Logged with a severity. A blocking defect returns the change to development |
| 5. Decision | Product Owner | Accept, accept with known issues, or reject. Recorded on the UAT sign-off and attached to the change request |

1. **The business performs UAT.** If the delivery team runs it and sends a sheet to be signed, the control is gone and the paperwork remains. That is worse than no control, because it creates assurance that isn't real.
2. A UAT sign-off is a real decision with three outcomes. It isn't a formality signed after release.

## Defects and known issues

| Severity | Meaning | Effect on release |
| --- | --- | --- |
| Critical | A core function is broken, or financial or player data is wrong | Blocks the release |
| High | A significant function is impaired, with no acceptable workaround | Blocks, unless the Product Owner and the Change Manager accept it |
| Medium | A function is impaired, with an acceptable workaround | May be accepted as a known issue |
| Low | Cosmetic or minor | May be accepted as a known issue |

1. Wrong financial or player data is Critical, however few records are affected.
2. Every defect is recorded with its severity, component, and owner. A resolved defect is retested, and the result recorded.
3. A known issue has an owner and a target date, and is carried into the Post-Implementation Review. Releasing with an unrecorded known defect isn't allowed.
4. **A security finding is never a known issue.** It follows [vulnerability-management.md](./vulnerability-management.md#remediation-deadlines), and the exception route there if the deadline can't be met.

## Deployment verification

1. Verification is defined **before** release. The Change Tester records on the change request what will be checked, by whom, and what result counts as failure.
2. Immediately after release, the Change Tester or DevOps confirms the change is present in production and behaving as expected.
3. It covers the change itself, the critical paths from [OLG-specific coverage](#olg-specific-coverage) that the change touches, and the **absence of new errors** in logs and alerts. Deployed without error and working correctly are different claims, and the third check catches a change that works for the tested scenario and fails on a path nobody thought of.
4. The result is recorded on the change request before it closes. If verification fails, the documented rollback runs and the request returns to Work in Progress. No exception allows a release without deployment verification.

## Test data

Use synthetic data, or masked data obtained under [test-data.md](./test-data.md). Record the environment and data source on the test plan.

## Test evidence

Test evidence is retained and **linked to the change request**. Testing that happened and can't be shown is, for audit purposes, testing that didn't happen. The records are:

- the test plan and results, with the change classification, the OLG-specific areas touched, the test types run, the environment and data source, the automated coverage and any deferrals, the security gate results, the defects, the deployment verification plan, and who tested and when (who isn't the implementer);
- the UAT sign-off, with the criteria and the result for each, the known issues accepted, and the decision;
- the automated test results and coverage report;
- the security gate results, and the defect and retest records.

IT Security (GRC) samples closed changes each quarter to confirm the evidence exists, is linked to the change request, and was produced by someone other than the implementer.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-022 v1.2. Every acceptance criterion needs an automated test, or a written deferral. Test types required by change, with executed rollback validation for High Risk and Balance-Affecting changes. The implementer is never the only tester. OLG-specific coverage, with duplicate-processing replay tests. Business acceptance performed by the business. Defect severity, and known issues that are never security findings. Deployment verification defined before release. Evidence linked to the change request |
