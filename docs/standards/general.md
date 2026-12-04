# General Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/general.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | All code, scripts, configuration, and documentation, in any language |
| **Last reviewed** | 2026-12-04 |
| **Related** | [README](./README.md) for how to read the rules |

## Purpose

The rules every repository follows whatever its language. The stack documents add detail and never loosen anything here.

## Principles

1. **Readable beats clever.** Code is read many more times than it is written. Prefer the obvious version a new teammate understands in one pass.
2. **Explicit beats implicit.** Name things, type boundaries, and pass dependencies in. Avoid hidden state and "magic" behavior.
3. **Small and focused.** A function does one thing, a module has one reason to change, and a pull request tells one story.
4. **Make illegal states unrepresentable.** Use types, schemas, and database constraints so wrong data can't exist, instead of checking for it later.
5. **Fail closed and fail loudly.** Deny by default, never swallow an error, and never continue with data you couldn't validate.
6. **Privacy and security by default.** Collect, log, and return the minimum data the feature needs. See [security.md](./security.md).
7. **One way to do it.** Follow the existing pattern in the module you're editing. Introduce a new pattern only with a reason and, if it's architectural, a decision record.
8. **Automate what can be automated.** A formatter or linter settles style so reviews can be about design and risk.
9. **Say why, not what.** Code shows what it does. Comments and commit messages explain the reason.

## Formatting

Formatters win arguments. If a formatter exists for a file type, its output is the standard. Never hand-format against it and never debate it in review.

| Setting | Default |
| --- | --- |
| Encoding and line endings | UTF-8 without a byte order mark, LF |
| Final newline | One, at the end of every text file |
| Trailing whitespace | None (Markdown may keep two trailing spaces for a line break) |
| Indentation | 2 spaces. Python uses 4. No tabs, except where a format requires them |
| Line width | 100 columns. A repository may choose another width but sets it once in the formatter configuration |
| Quotes | Single in JavaScript and TypeScript. Double in Python, JSON, YAML, HCL, and HTML attributes |
| Trailing commas | In multi-line literals and calls |
| Semicolons | Required in JavaScript and TypeScript |

- Every repository commits its formatter configuration and an `.editorconfig`. See the [project baseline](../templates/project-baseline.md).
- CI runs the formatter in check mode **[automated]**. Developers run the same command locally.
- Don't disable the formatter for a block. If the output is ugly, restructure the code: extract a variable or shorten a name.
- Line width doesn't apply to URLs, long literals that can't be split, and Markdown tables.
- Documentation: ATX headings (`#`), one `#` title per file, sentence-case headings, one blank line between blocks, fenced code blocks with a language tag, relative links, and pipe tables.

### Formatters by file type

| File type | Formatter |
| --- | --- |
| Python | `ruff format` |
| JavaScript, TypeScript, CSS, HTML, JSON | Prettier |
| Terraform and HCL | `terraform fmt` |
| Shell | `shfmt` |
| YAML | Prettier, or the editor's formatter with the `.editorconfig` |
| SQL | Upper-case keywords and `snake_case` identifiers in hand-written SQL |

### Windows pitfalls

The team works on Windows and Linux, so guard against the differences:

- Commit a `.gitattributes` with `* text=auto eol=lf` so line endings don't depend on each developer's Git settings. Until it exists, set `git config core.autocrlf input`. Add the file in its own pull request, because it can renormalize existing files.
- Windows PowerShell 5.1 writes UTF-8 **with** a byte order mark when you use `>` or `Out-File`. Create files in the editor, or pass `-Encoding utf8NoBOM` in PowerShell 7 or write them from a script in another language.
- Windows is case-insensitive. Two files MUST NOT differ only by case.

## Naming

Names are the main documentation. A reader should know what a thing is, and for a function what it does, from the name alone.

### Rules for every language

- **MUST** use intention-revealing names: `suppression_seconds`, not `s` or `tmp2`.
- **MUST** put the unit in the name when a value has one: `timeoutSeconds`, `payloadBytes`, `latencyMs`.
- **SHOULD** name booleans as a state or a question: `isActive`, `hasAlert`, `canApprove`. Avoid negatives such as `isNotEnabled`.
- **SHOULD** name functions with a verb and types and classes with a noun.
- **SHOULD** use only common abbreviations: `id`, `url`, `db`, `api`, `tz`, `ip`. Spell out everything else.
- **MUST NOT** put personal data, credentials, or customer identifiers in names, labels, keys, or file names.
- **MUST** use the domain's exact vocabulary. Don't invent synonyms in code, UI, or metrics. Keep a glossary where the domain has terms of art.
- Acronyms count as one word in `PascalCase` and `camelCase`: `HttpClient`, `parseUrl`, `userId`. A fixed external token keeps its spelling.
- Avoid `data`, `info`, `item`, `manager`, `helper`, and `util` as the main word of a name. Junk-drawer files such as `utils.ts` aren't allowed. Group code by purpose.
- A name that needs a comment to be understood needs a better name.
- No type information in names (`userList`, not `userArray`).

### Casing by artifact

| Artifact | Convention | Example |
| --- | --- | --- |
| Variable, function, parameter, method (JS/TS) | `camelCase` | `fetchUserList` |
| Variable, function, module (Python) | `snake_case` | `record_audit_event` |
| Class, interface, type alias, React component | `PascalCase`, no `I` prefix | `UserService` |
| Module-level constant | `SCREAMING_SNAKE_CASE` | `PAGE_SIZE` |
| Generic type parameter | `T`, or `T` plus a meaning | `TItem` |
| Environment variable | `SCREAMING_SNAKE_CASE`, grouped by prefix | `DATABASE_URL` |
| CSS class | `kebab-case`, block-element-modifier where used | `alert-card`, `alert-card--critical` |
| Database table and column | `snake_case`, plural table names | `user_roles` |
| URL path segment | Plural `kebab-case` noun | `/api/audit-events` |
| JSON property | `camelCase` | `displayName` |
| Terraform label, variable, output | `snake_case`, `this` for the only instance of a type | `aws_db_subnet_group.this` |
| Prometheus metric | `<service>_<component>_<what>_<unit>`, counters end `_total` | `billing_api_requests_total` |
| Workflow file | `kebab-case.yml` | `deploy-prod.yml` |
| Markdown document | `kebab-case.md` | `code-review.md` |
| Decision record | `NNNN-kebab-title.md` | `0023-user-administration.md` |

Per-stack naming rules live in the stack documents.

### Files and directories

- Directories are `kebab-case`. Name them after the feature, not the file type.
- A file's name matches its main export. One class or one component per file.
- Source files that need a role suffix use `kebab-case` plus the suffix: `users.controller.ts`, `users.rules.ts`.
- Tests sit next to the code they test, or in a parallel test tree that mirrors it. The test name says what it covers. See [testing.md](./testing.md).
- No spaces in names. No upper-case letters outside the file kinds that require them, such as React component files.

## Complexity and size

Limits keep code testable and reviewable. They are measured per function unless stated otherwise. They are **[target]** values that become linter warnings first and errors once the existing hits are fixed or baselined.

| Measure | Target | Limit for new code |
| --- | --- | --- |
| Cyclomatic complexity | 7 | 10 |
| Cognitive complexity | 10 | 15 |
| Nesting depth | 2 | 3 |
| Parameters | 3 | 5. Group related values into an options object, dataclass, or model |
| Return statements | 3 | 6 |
| Function length (excluding the docstring) | 30 lines | 50 lines |
| UI component (function body plus markup) | 150 lines | 250 lines |
| File length (excluding tests, generated code, seed data) | 300 lines | 500 lines |
| Public methods on a class | 10 | 15 |

Cyclomatic complexity counts independent paths: one, plus each `if`, loop, `case`, `and`, `or`, and `catch`. Cognitive complexity also penalizes nesting, so it tracks how hard code is to read.

When a limit is hit, work down this list:

1. **Return early.** Use guard clauses so the main path isn't indented.
2. **Extract a function** with a name that describes the step. If you need a comment to introduce a block, that block wants to be a function.
3. **Replace branching with data.** A lookup table or a discriminated union with an exhaustive `switch` beats a long `if` chain.
4. **Separate decision from effect.** Compute what to do in a pure function, then do it. Pure functions are cheap to test.
5. **Introduce a type** when several values always travel together.
6. **Avoid boolean parameters.** Pass an options object or split the function.
7. **Use `async`/`await`**, not deep callback or promise chains.
8. **Split by responsibility, not by line count.** A 400-line file with one clear job beats four files with tangled imports.

A limit MAY be exceeded when splitting would hurt readability, for example a flat sequence of independent checks or a table-driven file. The pull request description MUST say why, and the code MUST carry a reviewed [suppression](#suppressions).

Existing code over the limits isn't a blocker, but a change that adds to it SHOULD put the new logic in its own unit instead of growing it.

## Structure and dependencies

- **Dependency direction.** Applications may import shared packages. Packages never import from applications. Applications never import from each other. Share through a package.
- **Group by feature, not by file type.** A feature folder holds its controller, service, types, and rules.
- **No circular imports.** If two modules need each other, extract the shared part. Workarounds such as lazy imports or `forwardRef` to dodge a cycle are design smells **[automated]** with a cycle-detection tool.
- **Barrel files** (`index.ts`) only at a package's public boundary, never inside a feature folder. They hide cycles and slow tooling.
- **Pure core, impure shell.** Business rules are pure functions over plain data. Reading the database, the clock, the network, or the environment happens at the edges and is passed in.
- Prefer composition over inheritance.
- **Delete dead code.** Don't leave commented-out code or unused exports. Version control keeps history.
- **One responsibility per layer.** Entry points (HTTP handlers, CLI commands, job handlers) parse input, call one use case, and shape the output. Business rules and persistence live below them.

## Comments and documentation

- Comment the **why**: the business rule, the constraint, the trade-off, the decision behind a surprising line. Don't narrate what the code says.
- Document every exported function, type, and constant whose meaning isn't obvious from its name, in a short doc comment. State the contract: inputs, outputs, side effects, and errors.
- Reference the work item or decision (`TODO(ABC-123)`, `see decision 0023`). IDs outlive file moves.
- `TODO` and `FIXME` MUST name an owner or a tracking ID. Anonymous TODOs are removed in review.
- Module and file headers state the purpose and cite the document that owns the behavior.
- A change to public behavior updates the documentation in the same pull request: README, setup and operations guides, response contracts, metrics, alerts, and API documents.
- Link to the owning document instead of copying its content.
- Write comments and documents in plain English, in the present tense, in short sentences.

## Error handling

These principles hold in every language. Stack documents give the details.

- **Fail fast at the boundary.** Validate input where it enters (a request, a file, the environment, a queue message), reject it with a specific error, and keep invalid data out of the core. Trust the validated type inside.
- **Never swallow an error silently.** Handle it, translate it, or let it propagate. An empty `catch`, or one that only logs and continues, is allowed only with a comment explaining why continuing is safe.
- **Catch at a boundary that can do something useful**: translate to an HTTP response, retry a job, show a message. Don't catch in every layer. A broad catch is allowed only where a process must keep running (a worker loop, an isolated check). It MUST log with context and count the failure in a metric.
- **Throw error types, not strings or plain objects.** Use a stable, searchable message, and preserve the cause (`new Error('Could not import file', { cause: error })`, `raise X from exc`).
- **Errors are for the people who must act.** Say what failed, with which identifier, and what to do next.
- Error messages shown to users or written to logs MUST NOT contain personal data, secrets, SQL, internal paths, or stack traces. Use ids instead of names and emails.
- **Idempotent and retryable by default** for anything a queue, a connector, or a deploy may run twice.
- Handle the empty, loading, error, and permission-denied states of every feature, not only the happy path.

## Logging

- **Structured output, one event per line**, written to standard output. The platform collects it. See [observability.md](./observability.md).
- Levels: `error` (a human must act), `warn` (unexpected but handled), `info` (a significant state change), `debug` (diagnostics, off in production). No info-level chatter inside loops.
- Include the correlation or trace id so a log line can be tied to a request and its audit records.
- **Never log** credentials, tokens, session ids, connection strings, full request bodies, or personal data. Log ids. Use a shared redaction helper where a value can't be avoided.
- Use the language's logger, not `print` or `console.*`, in application code.

## Dates, time, and units

- Store and compute instants in UTC. Exchange them as ISO 8601 strings with an explicit offset or `Z`.
- Business dates (a reporting month, a transaction date) are calendar dates in a documented time zone. Don't derive them from a server's local time zone.
- Convert to a local zone and format for people only at the display edge, with the user's locale. Never store formatted strings.
- Inject the clock (`now: () => Date`) into code that depends on time, so tests are deterministic. Never read the clock inside a pure rule.
- Measure durations with a monotonic clock, not the wall clock.
- Use integers for counts and money-like values. Don't compare floating-point values for equality. Store measured values with explicit units and precision.

## Dependencies

- Add a dependency only when it removes real work and is maintained, widely used, licensed compatibly, and small enough for its role. Prefer the platform and libraries already in the stack.
- Check maintenance, license, and install scripts. Don't install packages from unknown scopes or by typo-prone names.
- Pin versions. Never use `latest` or `*`. Commit the lockfile and install from it in CI (`--frozen-lockfile`, `npm ci`, `pip install --require-hashes` or a lock file).
- One version of a library per repository unless there is a documented reason.
- Keep dependencies current: patch and minor updates routinely, major updates as planned work with notes in the pull request. Use an update bot such as Dependabot or Renovate **[target]**.
- Put runtime dependencies and development tooling in separate groups.
- A library the team has deliberately deferred needs its decision record revisited first.

## Configuration and secrets

- Configuration comes from environment variables, read in **one** typed configuration module per application and validated at startup. The application refuses to start on bad configuration. Don't read the environment anywhere else.
- A settings parser MUST NOT silently fall back to a default on an invalid value for a safety-relevant setting. Fail instead.
- Document every variable in an `.env.example` file with a safe placeholder, its default, and its unit. Real values and `.env` files are never committed.
- Secrets live in the approved secrets manager (for example AWS Secrets Manager), never in code, images, logs, tests, or screenshots. Use obviously fake values in tests and fixtures. See [security.md](./security.md#secrets).
- Don't scatter environment-name checks (`if env == "prod"`) through the code. Use explicit settings.
- Anything that differs per environment is configuration, not a code change.

## Scripts and tooling

- Put logic in functions and guard the entry point. Importing a script has no effects.
- Make scripts idempotent where possible, and print what they will do before anything destructive.
- Prefer a named script in the package manifest or task runner over a loose command in a README, so the command is discoverable.
- CI steps run the same commands developers run locally.

Shell, PowerShell, and Python script rules are in [scripting.md](./scripting.md).

## Suppressions

A suppression tells a tool to ignore a rule. It's a decision, so it needs a record.

| Tool | Form |
| --- | --- |
| Ruff | `# noqa: F821 -- reason` |
| Bandit | `# nosec B608` with a comment above explaining why it's safe |
| Checkov | `# checkov:skip=CKV_AWS_338:reason` |
| ESLint | `// eslint-disable-next-line rule-name -- reason` |
| TypeScript | `// @ts-expect-error -- reason` |

- **MUST** name the specific rule. A blanket `# noqa`, `# nosec`, or `eslint-disable` is rejected.
- **MUST** state the reason, or link a work item, on the same line or the line above.
- **MUST** scope it as narrowly as possible: one line, not one file.
- Review suppressions in the pull request that adds them. Don't add one to get CI green without understanding the finding.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
