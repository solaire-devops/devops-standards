# Version Control, Pull Request, and Review Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/version-control.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every change to every repository, by people and by AI assistants |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [ci-cd.md](./ci-cd.md), [pull request template](../templates/pull-request-template.md) |

## Purpose

A consistent way to branch, commit, review, and release, so history is readable, reviews are fast, and every change is traceable.

## Branching model

- **`main`** is the release branch. **`develop`** is the integration branch.
- Changes arrive through pull requests with passing CI, never by direct push. Branch protection enforces this: required CI, required review, no force-push **[automated]**.
- **Branch from `develop`.** A production hotfix branches from `main` and is merged back into both.
- Keep branches short-lived (days, not weeks) and update them from `develop` often. One branch, one purpose.
- Which branch may change which environment is defined in one place, in the repository's pipeline configuration. Don't restate it in documents. See [ci-cd.md](./ci-cd.md#environments-and-promotion).

### Branch names

`<type>/<work-item>-<short-slug>`, or `<type>/<short-slug>` when no work item applies. Lower-case `kebab-case`, digits, and hyphens only. No spaces, no personal names, under about 60 characters.

| Type | Use | Example |
| --- | --- | --- |
| `feature/` | A user-visible change or work-item story | `feature/abc-123-user-deactivation` |
| `fix/` | A bug fix | `fix/audit-viewer-pagination` |
| `docs/` | Documentation, decision records, standards | `docs/engineering-standards` |
| `refactor/` | A change with no behavior change | `refactor/split-billing-service` |
| `chore/` | Tooling, dependencies, CI | `chore/eslint-complexity-rules` |
| `hotfix/` | An urgent production fix, from `main` | `hotfix/session-cookie-flags` |
| `release/` | Release preparation, where the repository uses release branches | `release/1.4.0` |

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <WORK-ITEM> <summary in the imperative, lower case, no period>

<body: why, not what; wrap at 72 columns; optional>

<footer: BREAKING CHANGE:, references; optional>
```

Examples:

```text
feat(users): ABC-123 add user deactivation
fix(audit): ABC-210 stop pagination skipping the last page
docs: add the branching standard
```

- **Types:** `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- **Scope:** the module or area (`users`, `api`, `web`, `infra`, `docs`). Omit it when a change spans many.
- **Work item ID** goes right after the colon when the change belongs to a tracked item.
- The subject is 72 characters or fewer, imperative, lower case after the colon, with no trailing period.
- The body explains the reason and any trade-off. The diff already shows the how.
- A breaking change adds `!` after the scope (`feat(api)!: ...`) and a `BREAKING CHANGE:` footer.
- One logical change per commit. The build and tests pass at each commit where practical. Squash fixup noise before merge.
- Commit messages and diffs never contain secrets or personal data.
- Never commit `.env` files, build output, dependency folders, or generated files that the repository ignores.

### AI-assisted changes

AI assistants follow the same rules as people. A commit created with AI assistance carries the assistant's `Co-Authored-By` trailer. The author is still responsible for every line, and a human reviews every change.

## Pull requests

- **Small and focused.** Aim for under about 400 changed lines, excluding generated files, lockfiles, and snapshots. If a change can't be reviewed in about 30 minutes, split it into a reviewable sequence (schema first, then API, then UI) or explain why it can't be.
- **Title** follows the commit format, because the squashed commit takes it.
- **Base** is `develop`, or `main` for a hotfix.
- **Description** uses the [pull request template](../templates/pull-request-template.md). It states what changed and why, links the work item or decision, lists how it was tested with the exact commands and their results, notes risks and rollback, shows screenshots for UI changes, and answers the [security questions](./security.md#reviewing-for-security) where they apply.
- **Draft until ready.** Mark it ready when CI is green and you have reviewed your own diff.
- **CI must pass.** Don't merge red. Don't skip hooks or checks to get green. Fix the cause.
- **Merge with squash**, so `develop` keeps one commit per pull request. The author doesn't merge their own change without an approving review **[automated]** through branch protection.
- Delete the branch after merge.
- Update documentation in the same pull request.
- Don't claim a change is "verified" without evidence. State the commands you ran and what they showed.

## Code review

Review the change for what a tool can't see. Be kind, specific, and prompt.

### As the author

- Review your own diff first. Remove debug code, stray files, and unrelated edits.
- Keep the description current. Explain non-obvious choices in code comments or in the description.
- Respond to every comment: fix it, or explain why not. Don't resolve a thread you didn't address.
- Push follow-up commits rather than force-pushing over a reviewed history, unless asked.

### As the reviewer

- Respond within one working day. Review in one or two passes, not many.
- Comment on the code, not the person. Ask questions and propose alternatives. Mark optional remarks as `nit:`.
- Check in this order: correctness and edge cases, security and data handling, tests, design and complexity, then naming and style. Style a tool can check isn't discussed in review.
- Approve when the change is correct, safe, and understandable, even if you'd have written it differently. Block only for the items in the checklist below.

### Review checklist

| Area | Questions |
| --- | --- |
| Correctness | Does it meet every acceptance criterion and edge case? Are error and empty states handled? Is behavior correct under concurrent edits? |
| Design | Is the change in the right module and layer? Is logic pure where it can be? Is anything duplicated that already exists? Does it follow accepted decision records? |
| Readability | Can I understand it without the author? Are names accurate? Are the [complexity limits](./general.md#complexity-and-size) respected? |
| Types and contracts | No `any` or unsafe casts? Is input validated with the shared schema? Are API and contract changes compatible and committed? |
| Security and privacy | Is authorization declared, with resource-level checks? Is personal data minimized and absent from logs? No secrets? See the [security checklist](./security.md#reviewing-for-security). |
| Data | Is the migration new, backward compatible, and reviewed as SQL? Are constraints and indexes present? Are queries bounded? |
| UI | Is it accessible (keyboard, labels, contrast)? Are the loading, error, empty, and denied states there? |
| Tests | Are the criteria covered, deterministic, and at the right layer? Would the tests fail without the change? |
| Operations | Are logs useful and safe? Is configuration documented? Is rollback clear? |
| Docs | Are the README, API documents, and decision records updated? For a change to a standard, are the version and revision history updated? |

## Definition of done

A work item is done only when all of these hold:

1. Acceptance criteria and edge cases are implemented and tested.
2. The change meets the standards, or deviations are documented.
3. CI is green and the pull request is approved.
4. Documentation is updated.
5. Manual follow-ups (migrations, configuration, secrets) are recorded where the team tracks them.
6. The change is deployed to a non-production environment and checked there, where the work item requires it.

## Releases

- `main` is released from `develop` by a pull request that lists the included work and any manual steps (migrations, configuration, secrets).
- Releases are tagged `vMAJOR.MINOR.PATCH` ([SemVer](https://semver.org/)) **[target]**.
- Migrations run before the new application version starts. The previous application version MUST keep working with the new schema. See [data-and-api.md](./data-and-api.md#migrations).
- Container images are versioned and immutable per release, so rollback is a redeploy.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
