# Python Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/python.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | All Python: applications, scripts, migrations, and tests |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [testing.md](./testing.md), [data-and-api.md](./data-and-api.md), [scripting.md](./scripting.md) |

## Purpose

Rules for readable, typed, testable Python. They cover general style and structure, plus FastAPI, Pydantic, SQLAlchemy, Alembic, and pytest.

## Runtime floor

Each repository sets and records its minimum Python version in one place (the tool configuration), and CI tests every version it supports. Code MUST run on the lowest version supported. Don't use features added after the floor.

Examples of features that need a newer floor than 3.10:

| Newer feature | Use instead on an older floor |
| --- | --- |
| `datetime.UTC` (3.11) | `datetime.timezone.utc` |
| `typing.Self`, `typing.Required` (3.11) | A string annotation of the class name, or `typing_extensions` |
| `enum.StrEnum` (3.11) | `class Tier(str, Enum)` |
| `tomllib`, `ExceptionGroup`, `except*` (3.11) | A third-party package, or separate handlers |

For local development, use a Python version that your pinned dependencies publish wheels for.

## Style

Follow [PEP 8](https://peps.python.org/pep-0008/) as `ruff format` applies it. Don't argue with the formatter.

- 4 spaces, double quotes, LF, and trailing commas in multi-line literals and calls. The line width is set once in the Ruff configuration (see [general.md](./general.md#formatting)).
- **Imports** at the top of the module in three groups separated by a blank line: standard library, third party, first party. Sort within each group. Within an application package, import siblings with a relative import, as the package already does.
- **MUST NOT** use wildcard imports.
- **MUST NOT** run work at import time (network, file, database). A module-level object is allowed only when construction has no side effects.
- Use `if TYPE_CHECKING:` imports to break cycles that exist only for annotations.
- Prefer f-strings for building text and `pathlib.Path` over string paths.
- Prefer comprehensions for simple transforms. Use a loop once the comprehension needs a second `for` or a nested condition, or doesn't fit on two lines.
- Compare to `None` with `is`. Test emptiness with truthiness (`if not items`). Never use a mutable default argument.
- Use `with` for every resource that has a lifecycle: files, sessions, locks, connections.

## Naming

Python-specific additions to the [general naming rules](./general.md#naming):

| Kind | Rule |
| --- | --- |
| Module, package | Short `snake_case`, no hyphens. Named for what it holds, not `utils.py` or `helpers.py` |
| Function, method, variable | `snake_case`. Verb first for functions |
| Class, exception, `Protocol`, `TypeVar` | `PascalCase`. Exceptions end in `Error` |
| Constant | `UPPER_SNAKE_CASE` at module level. Use `Final` for a constant that must not change |
| Non-public | A leading underscore. Don't use double underscores to hide names |
| Router module | `<area>_router.py` |
| Pydantic models | `<Thing>Create`, `<Thing>Out`, `<Action>Request` |
| SQLAlchemy model | Singular noun. `Record` or `Item` for stored facts |
| Test file and function | `test_<behavior or module>.py`, `test_<behavior>`. Helpers start with an underscore |

Don't shadow built-ins (`id`, `type`, `input`, `list`, `hash`). Use `event_id`, `kind`, `raw_input`.

## Typing

- Every function signature MUST annotate its parameters and return type. Tests may omit annotations.
- In new code, use built-in generics and union syntax: `list[str]`, `dict[str, int]`, `str | None`. Don't convert existing `typing.List`, `Dict`, or `Optional` by hand inside a feature change. Ruff's `UP` rules do it mechanically, in a pull request of their own.
- Prefer precise types: `Sequence` or `Iterable` for read-only parameters, `Mapping` for read-only dicts, `Literal` or an `Enum` for closed sets of strings, and `TypedDict` or a dataclass for dict-shaped records.
- Use `Protocol` for an interface that has more than one implementation. Don't build abstract base classes for a single implementation.
- Avoid `Any`. When unavoidable, confine it to one function and say why.
- Use `@dataclass(frozen=True)` for immutable value objects, and `slots=True` for hot paths.
- Run a static type checker (mypy or pyright). Start non-blocking, then make it blocking module by module **[target]**. Write new modules so they would pass in strict mode.

## Structure and design

- **Layers.** Routers are thin: parse and authorize the request, call a function, shape the response. Business logic lives in domain modules. Persistence lives in model, store, and queue modules. A domain module MUST NOT import from routers.
- **Pure core, impure shell.** Keep decision logic free of I/O and global state so it tests without a database. Pass the data in. Return the decision.
- **Dependency injection.** Pass collaborators (session, clock, queue) as parameters or FastAPI `Depends`. Don't reach for a global inside a function you want to test. Don't add new module-level singletons without a reason.
- **Functions** do one thing at one level of abstraction, within the [complexity limits](./general.md#complexity-and-size).
- **Classes** only when state and behavior belong together. A module of functions is fine. Prefer composition over inheritance and keep inheritance to one level.
- **Don't repeat yourself, but don't abstract early.** Wait for the third copy, and extract only what is truly the same rule, not code that merely looks alike.
- **Return values.** Return one type. Don't return `False` or a tuple on failure in one branch and a dict in another. Raise, or use `None` consistently.
- **Mutable state.** Prefer immutable inputs and returning new values. Guard shared mutable state with a lock and keep the locked section short.
- **Magic numbers** become named constants or configuration, with the unit in the name.

## Errors and exceptions

- **MUST NOT** use a bare `except:`. Catch the narrowest exception you can handle.
- `except Exception` is allowed only at a boundary that must keep running: a worker loop, an isolated check, a connector poll. It MUST log with `logger.exception` (or `exc_info=True`) and increment a metric. A reviewer checks each new one **[automated]** with `BLE001`.
- **Define a small exception hierarchy per domain**: a base error and specific subclasses. Callers catch the base, or the subclass they can act on.
- **Chain causes**: `raise DomainError("...") from exc`. Use `from None` only to hide an irrelevant internal cause.
- **Raise `HTTPException` only in routers.** Domain code raises domain errors. The router maps them to status codes.
- Use exceptions for exceptional paths. For an expected "not found", return `None` or a result type.
- **Don't use `assert` for validation.** It's removed under `python -O`. Use it only in tests and for internal invariants.
- Clean up with `try/finally` or a context manager.
- Write exception messages for the operator: name the failing identifier and the rule that was violated.

## Logging

- Create one logger per module under a stable namespace: `logger = logging.getLogger("<service>.<area>")`. Never configure handlers in library code.
- **MUST NOT** use `print` in application code. Command-line scripts may print their user-facing output.
- Use lazy formatting: `logger.warning("poll failed for %s", source)`. Don't build the message with an f-string in the call (Ruff `G004`).
- Use the right level. See [general.md](./general.md#logging). Log once at the place the error is handled, not at every layer it passes through.
- Never log secrets, tokens, connection strings, or personal data. Pass values through a shared redaction helper.

## Dates and times

- **Store and compute in UTC.** Convert to a local zone only at the display edge.
- **Use timezone-aware datetimes** in new code: `datetime.now(timezone.utc)`. `datetime.utcnow()` is deprecated since Python 3.12 and returns a naive value. Ruff `DTZ003` finds it. Comparing naive and aware values raises `TypeError`, so follow the convention of the module you're in and don't mix the two. Move a code base to aware datetimes as planned work.
- **Inject the clock.** Accept a `now` parameter, or call one small `_utcnow()` wrapper, so tests control time without sleeping.
- Use `time.monotonic()` for measuring durations and timeouts, never the wall clock.
- Serialize timestamps as ISO 8601 with an explicit offset or `Z`.

## Configuration

- Configuration comes from environment variables, documented in `.env.example`. Never from hard-coded values.
- **Read the environment in one place per area.** Parse it into typed values, apply defaults, and fail at startup on an invalid value. Don't call `os.environ` from business logic. A single typed settings module (for example Pydantic Settings) is the recommended approach.
- For safety-relevant settings, fail on a bad value instead of silently falling back to the default.
- Document every new variable with its default and unit.

## FastAPI and Pydantic

- **Pydantic v2 API only**: `model_validate`, `model_dump`, `ConfigDict`, `field_validator`, `model_validator`. Don't use v1 names (`.dict()`, `.parse_obj()`, `@validator`).
- Declare request and response shapes as models. Set `response_model` on every route so internal fields can't leak. Never return an ORM object directly.
- Validate at the boundary with types and constraints (`Field(min_length=..., max_length=..., ge=...)`, `Literal`, enums) rather than `if` checks in the handler.
- **Don't break response contracts.** Add fields. Don't rename or remove them without a planned change. See [data-and-api.md](./data-and-api.md#rest-api-design).
- Use `Depends` for authentication, authorization, database sessions, and shared parameters.
- **Blocking work and `async`.** If the database layer is synchronous, declare the route `def`, not `async def`, so FastAPI runs it in the thread pool. A blocking call inside `async def` stalls every request.
- Use `status.HTTP_*` constants, correct codes, and one error shape.
- Version or extend an API additively. Every route has a docstring or `summary` that appears in the OpenAPI page.
- Every route that changes state writes an audit record, and a test fails when a new one doesn't.

## SQLAlchemy and the database

- **New code uses SQLAlchemy 2.0 style**: `select(...)` with `session.execute()` or `session.scalars()`, and `session.get()`. Don't add new uses of legacy `session.query()`. Convert existing ones only as part of a change to that code.
- **Parameterize every query.** Never build SQL with f-strings or `%` formatting. When raw SQL is unavoidable, use `text()` with bound parameters. Bandit `B608` findings need a reviewed suppression.
- One session per request or unit of work, obtained through a single `get_session` provider. Close it deterministically and commit once at the end of the unit. Don't share a session across threads.
- **Keep transactions short.** No network calls or sleeps while a transaction is open.
- Avoid N+1 queries. Load related rows with `selectinload` or a join, and select only the columns you need for large reads. Add an index in the migration for any new column used in a filter or an order.
- **Test on the production database engine.** If development or most tests use a lighter engine such as SQLite, use portable constructs or gate dialect-specific code explicitly. Anything dialect-specific needs a test on the production engine.
- Name constraints and indexes explicitly so migrations are reproducible.
- Never store a secret or a raw credential in a column. Hash passwords through a single, vetted `CryptContext`. Don't write another.

## Alembic migrations

If the container runs `alembic upgrade head` on start and CI runs `alembic check`, these rules apply with extra force. See also [data-and-api.md](./data-and-api.md#migrations).

- **One logical change per revision**, with a descriptive slug. The message and docstring say what changes and why.
- **Never edit a revision that has been merged.** Add a new one.
- **Be safe to run on a live deployment.** Use expand and contract. Add nullable columns or new tables first, deploy code that handles both, and remove the old shape in a later release. Don't take long locks. Add indexes on large tables concurrently on PostgreSQL where the dialect allows it.
- **Write a working `downgrade()`** unless the change is genuinely irreversible. If so, say so in the docstring and raise a clear error.
- Migrations MUST be deterministic. Don't import models from the application. Describe tables inline.
- The migrations folder is usually excluded from the linter. Keep its code simple and in the generated shape.
- Model changes MUST include the matching migration, or `alembic check` fails **[automated]**.

## Testing

Framework: pytest, configured in `pyproject.toml`, with `--strict-markers` and a per-test timeout. See also [testing.md](./testing.md).

- **Placement.** `tests/unit` is fast and has no I/O. `tests/integration` touches the database or services. End-to-end and browser tests are slow and run outside the pull request gate. Put each test at the lowest layer that proves the behavior.
- **Markers.** Mark every module with `pytestmark = pytest.mark.unit` (or `integration`, and so on). Declare markers in `pyproject.toml`. `--strict-markers` rejects unknown ones, so add a marker there before using it.
- **Module docstring** states the work item and the behavior under test.
- **Structure** each test as arrange, act, assert, with a blank line between the parts. Name it for the behavior: `test_dip_below_baseline_does_not_alert_until_window_elapses`.
- **Use fixtures** (`conftest.py`) for shared setup and factory helpers for varied data. Avoid setup inheritance and deep fixture chains.
- **Parametrize** instead of copying a test for each input: `@pytest.mark.parametrize`.
- **Control time and randomness.** Use clock injection or `freezegun`. Seed any `random` and `Faker`. A test that uses `time.sleep` is a defect.
- **Isolate.** Each test starts from a known state and leaves none behind. Never rely on test order.
- **Mocks.** Mock at the boundary you own (the clock, an outbound HTTP client), not the module under test. Prefer a fake with real behavior over a long chain of `Mock` calls. Use `pytest-mock`'s `mocker`.
- **Assert specifically.** Compare to an expected value, use `pytest.approx` for floats, and use `pytest.raises(..., match=...)` for errors.
- **Skips and xfails** need a reason and a tracking ID. A strict `xfail` is acceptable. A permanent `skip` isn't.
- **Coverage** is collected in CI without a numeric gate. New and changed lines SHOULD be covered.

## Security

Run Bandit in CI at severity and confidence of at least medium **[automated]**.

- Use `secrets`, not `random`, for tokens, salts, and anything an attacker must not guess. `random` is for simulation and jitter, and a `# nosec B311` with a reason marks it.
- Hash passwords with a slow, salted algorithm. Compare secrets with `hmac.compare_digest`.
- Never use `eval`, `exec`, `pickle` on untrusted data, `yaml.load` (use `safe_load`), or `subprocess` with `shell=True`. Parse XML with `defusedxml`.
- Validate and normalize file paths and URLs that come from input. Set timeouts on every outbound HTTP call.
- Escape or neutralize data written to formats that execute or render it: spreadsheet formulas in CSV exports, HTML, and log lines.
- Don't put secrets in exception messages, `repr()`, or response bodies.

## Scripts

Everything in a scripts folder follows the same rules as application code, plus:

- Put logic in functions and guard the entry point with `if __name__ == "__main__":`. Importing a script has no effects.
- Use `argparse` with help text for every option. Return a meaningful exit code (`0` for success, non-zero for failure) and print errors to stderr.
- Make operational scripts safe by default: a dry run or an explicit confirmation before anything destructive, and a clear statement of the target environment.
- Prefer Python over shell for anything beyond a few lines. Scripts MUST work on Windows and Linux: use `pathlib` and avoid platform-specific commands.

## Tooling and commands

| Purpose | Command | Status |
| --- | --- | --- |
| Byte-compile | `python -m compileall -q <packages>` | **[automated]** |
| Lint | `ruff check .` | **[automated]** |
| Format check | `ruff format --check .` | **[automated]** |
| Type check | `mypy` or `pyright` | **[target]** |
| Tests | `python -m pytest -q` | **[automated]** |
| Security | `bandit -r <packages> -ll -ii` and `pip-audit` | **[automated]** |
| Migrations match models | `alembic check` (on the production engine) | **[automated]** |

### Recommended Ruff configuration

Add rule families one at a time, fixing or baselining each before the next. A good order is `I` and `UP` (mostly automatic fixes), then `B`, `C4`, `SIM`, `DTZ`, `T20`, `N`, `S`, then `C90` and `PLR09`, then `BLE001`.

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["F", "E", "W", "I", "N", "UP", "B", "C4", "SIM", "DTZ", "T20", "S", "G", "C90", "PLR09"]

[tool.ruff.lint.mccabe]
max-complexity = 10

# FastAPI's Depends() and friends in default arguments are the framework's idiom, not a bug.
[tool.ruff.lint.flake8-bugbear]
extend-immutable-calls = [
  "fastapi.Depends", "fastapi.Query", "fastapi.Body",
  "fastapi.Header", "fastapi.File", "fastapi.Form",
]

[tool.ruff.lint.pylint]
max-args = 5
max-branches = 12
max-returns = 6
max-statements = 50

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101", "PLR0915"]
```

Set `target-version` to match your [runtime floor](#runtime-floor).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
