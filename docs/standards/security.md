# Security and Privacy Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.3 |
| **Source** | `docs/standards/security.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | All code and operations |
| **Last reviewed** | 2026-12-23 |
| **Related** | [general.md](./general.md), [data-and-api.md](./data-and-api.md), [ci-cd.md](./ci-cd.md), [infrastructure-as-code.md](./infrastructure-as-code.md), [test-data.md](./test-data.md) |

## Purpose

The day-to-day security and privacy checklist for developers. Security and privacy are requirements of every work item, not a final review step. The baseline is the [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) and the [OWASP Top 10](https://owasp.org/www-project-top-ten/).

Organization-level security policy, where it exists, takes precedence over this document. Architectural decisions (identity provider, authorization model, network exposure) live in decision records.

## Principles

1. **Deny by default.** A route, permission, network path, or database grant exists only when someone asked for it.
2. **Least privilege.** Users get the permissions they need. The application database role can't alter the schema. The CI role can deploy only what it must.
3. **The server decides.** Anything the browser sends can be forged. The UI hides, the API enforces.
4. **Minimize and protect personal data.** Collect less, keep it shorter, and expose it to fewer people and systems.
5. **Leave evidence.** Privileged actions are audited. Failures are recorded.
6. **Use vetted components** for authentication, cryptography, parsing, and HTML or CSV generation. Don't write your own.

## Secrets

- Never commit secrets, keys, tokens, passwords, connection strings, account IDs, or `.env` files. `.env.example` has placeholders only.
- Secrets come from the approved secrets manager at runtime (for example AWS Secrets Manager).
- CI reaches the cloud with short-lived federated credentials (for example GitHub OIDC). No long-lived cloud keys in the repository or in CI secrets.
- A leaked secret is **rotated first**, then removed from history. Report it immediately. See [Reporting a problem](#reporting-a-problem).
- Tests, fixtures, documents, and screenshots use obviously fake values.
- Run secret scanning in CI (for example gitleaks) **[automated]**.
- Never put secrets in exception messages, `repr()` output, response bodies, or build arguments. Anything in an image layer can be recovered.

## Authentication and sessions

- Use the organization's identity provider (OIDC or SAML) with multi-factor authentication enforced by the provider. No local passwords, shared accounts, or custom login forms.
- Sessions are server-side, referenced by an opaque cookie with the `__Host-` prefix, `HttpOnly`, `Secure`, `SameSite`, and `Path=/`. The database stores a hash of the token, never the token.
- Session ids and tokens are never logged, put in URLs, or stored in JavaScript-readable storage.
- Redirect targets after sign-in are accepted only as same-origin paths. Never redirect to a user-supplied URL.
- Deactivating a user ends their sessions and blocks sign-in.
- Hash any password you must store with a slow, salted algorithm (bcrypt, scrypt, or Argon2) through a vetted library. Compare secrets with a constant-time function.

## Authorization

- Every route declares its permission, or is explicitly public. A test pins this. See [nestjs.md](./nestjs.md#controllers).
- Check the **resource**, not only the route. An agent may open their own records, a supervisor their team's, an administrator any. Never rely on an id in the URL being unguessable.
- Code checks permissions, never role names or email domains. Roles are data.
- Safeguards on privilege (no self-escalation, the last administrator stays) are enforced in the service and tested.
- Return `404` rather than `403` when revealing that a resource exists would itself leak information.

## Input and output handling

- Validate every external input with a schema at the boundary, with length, range, and format limits. Reject unknown or malformed values. Don't silently "fix" them.
- **Injection.** Use parameterized queries only. No string-built SQL. No unsafe raw-query functions with variable input. No shell execution with user data. No `eval`, `exec`, or `new Function`.
- **Cross-site scripting.** Let the framework escape output and don't bypass it (no `dangerouslySetInnerHTML`, no `innerHTML` with data). Encode data placed into URLs and headers.
- **Mass assignment.** Map accepted fields explicitly. Never spread a request body into a database call.
- **SSRF and open redirects.** Outbound requests use fixed hosts or an allowlist. The server doesn't fetch user-supplied URLs.
- **Unsafe deserialization.** No `pickle` or unsafe YAML loading on untrusted data. Parse XML with a hardened parser.
- **Output.** Return contract types only. Never serialize a database row, an error object, or a stack trace directly.
- **Limits.** Apply rate limits and size limits on authentication endpoints, search, exports, and uploads **[target]**. Provide them at the load balancer or web application firewall for external surfaces.
- Set timeouts on every outbound call.
- Validate and normalize file paths and URLs that come from input.

## Personal data

Personal data is anything that identifies or evaluates a person: names, emails, identifiers, positions, performance, attendance, free-text notes, and so on.

- **Minimize.** A feature stores and returns only the fields it needs. Ask "what breaks if we drop this field?" before adding one.
- **Never put personal data in** logs, metric labels, error messages, URLs, analytics events, browser storage, test fixtures, or audit values. Use ids. A redaction helper is a safety net, not the only control.
- **Audit reads** of personal data when it's listed or opened by someone other than its subject.
- **Retention.** Every store that holds personal data has a documented retention rule, confirmed with the privacy officer. Don't create unbounded stores of personal data.
- **Free text** can contain anything. Bound its length, treat it as personal data, and don't copy it into logs or audit values.
- **Exports** carry only the columns the report needs, are audited, and expire.
- **Data subject requests** (access, correction, deletion) must be possible. Keep personal data reachable by person id. Prefer deactivation with scheduled anonymization to ad hoc deletes.
- **Environments.** Production data isn't copied to development or test. Use seeds and synthetic data. Anything derived from real records stays inside the approved environment. Masked production-derived data is allowed only through an authorized refresh, and non-production environments can't send messages to real players. See [test-data.md](./test-data.md).
- Files that hold real personal data are git-ignored and never committed, pasted, or uploaded.

## Files and CSV

For imports (bulk changes, migrations) and exports:

- Accept only expected types, with a maximum size, a maximum row count, and a validated header. Check content, not the file extension or `Content-Type`.
- Store uploads in a private, encrypted location with an expiry. Never serve user-uploaded files from the application origin.
- Parse in a background worker, row by row, reporting each rejected row with a reason. Never evaluate or interpolate cell contents.
- **Spreadsheet injection.** On export, neutralize any cell that starts with `=`, `+`, `-`, `@`, tab, or carriage return, for example by prefixing a single quote, so opening the file can't run a formula.
- Stage imports, preview them with a dry run, commit them only after approval, and audit them with the operator and timestamp.
- Don't log file contents or row values.

## HTTP and browser hardening

Set these at the application or the edge, and test them **[target]**. Some may be provided by the platform. Verify before assuming.

- `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin` (or stricter), and `X-Frame-Options: DENY` or a CSP `frame-ancestors 'none'`.
- A restrictive `Content-Security-Policy` with no `unsafe-inline` scripts.
- `Cache-Control: no-store` on responses that contain personal data.
- CORS: allow only the specific origins that need it. No wildcard CORS on authenticated APIs. Prefer serving the web app and API from one origin.
- Protect state-changing requests against CSRF (same-site cookies plus a token or origin check, as the session design requires).

## Dependencies and supply chain

- Add dependencies deliberately. See [general.md](./general.md#dependencies).
- Commit the lockfile and install from it in CI.
- Run a dependency audit (for example `npm audit`, `pip-audit`) and enable an update bot **[automated]**. Treat high and critical advisories as blockers. A person decides that one isn't reachable, in triage, and records the reason and an expiry date. See [vulnerability-management.md](./vulnerability-management.md#triage).
- Findings in deployed code are triaged, fixed by severity deadlines, and excepted through [vulnerability-management.md](./vulnerability-management.md).
- Pin third-party CI actions to a commit SHA, and keep CI permissions minimal. See [ci-cd.md](./ci-cd.md#security).
- Container images use a pinned base, run as a non-root user, and are scanned in the registry. See [containers.md](./containers.md).

## Infrastructure

- Use private subnets and security groups with the narrowest rules. No public databases. Private storage buckets with public access blocked and encryption on.
- Infrastructure changes go through code and review, never by hand in the console. See [infrastructure-as-code.md](./infrastructure-as-code.md).
- Database roles follow least privilege. The application role can't alter the schema or modify append-only tables. Migrations run under a separate role.

## Reviewing for security

Every pull request that adds or changes a route, a data field, file handling, or an integration answers these in its description:

- Who is allowed to do this, and where is it enforced and tested?
- What personal data is read, stored, logged, or returned, and is it minimal?
- What happens with hostile input (huge, malformed, unexpected type)?
- Is it audited? Is a failure audited?
- Does it add a secret, a dependency, a network path, or a permission?

New external surfaces, new identity flows, and new places where personal data is stored need a short threat model (assets, actors, abuse cases, mitigations) in the work item or a decision record, and a security review before release.

## Reporting a problem

Suspected vulnerabilities, leaked secrets, and personal-data exposure are reported privately and immediately to the **DevSecOps team**, through its shared mailbox. The DevSecOps team escalates confirmed incidents and any personal-data exposure to the **Cyber Security Manager**. Names and contact details are in [Governance](../governance/README.md#contacts).

Don't open a public issue or describe the details in a pull request, chat channel, or commit message. If you can't reach the DevSecOps team, go straight to the Cyber Security Manager. Don't wait.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-18 | Benjie Velarde | High and critical advisories block regardless of reachability. A person decides a finding is unreachable in triage, with a reason and an expiry date |
| 0.3 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-020 v1.2: masked production data only through an authorized refresh, and no outbound messages to real players from non-production |
