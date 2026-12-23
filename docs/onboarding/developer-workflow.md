# Developer workflow

The path a change takes from a work item to production, with a link to the rule behind each step. Read it once, then use it as a checklist.

## 1. Pick up the work

- Read the work item and its acceptance criteria. Ask when they're unclear. Don't guess. The Product Owner agrees the criteria before development starts. See [requirements-and-design.md](../standards/requirements-and-design.md).
- Check whether a decision record already covers the area. See [decisions](../decisions/README.md).
- Find the existing pattern in the module you'll edit. [One way to do it](../standards/general.md#principles).

## 2. Branch

```text
git switch develop
git pull
git switch -c feature/abc-123-short-description
```

Branch from `develop`, and use a `<type>/<work-item>-<slug>` name. A production hotfix branches from `main`. See [Branching model](../standards/version-control.md#branching-model).

## 3. Build it

- Follow [general.md](../standards/general.md) and the standard for your stack: [TypeScript](../standards/typescript.md), [React](../standards/react.md), [NestJS](../standards/nestjs.md), [Python](../standards/python.md), [web front end](../standards/web-frontend.md), [infrastructure as code](../standards/infrastructure-as-code.md).
- Write the test first for a bug fix, and alongside the code for a feature. Every acceptance criterion gets an automated test. See [testing.md](../standards/testing.md).
- Use synthetic data. Never copy production data to test with. See [test-data.md](../standards/test-data.md).
- Keep the change small and focused. One work item and one concern per pull request.
- Validate input at the boundary. Never log secrets or personal data. See [security.md](../standards/security.md).
- Run the formatter, linter, type check, and tests locally before you push. CI runs the same commands.

## 4. Commit

```text
feat(users): ABC-123 add user deactivation
```

Use [Conventional Commits](../standards/version-control.md#commits), one logical change per commit.

## 5. Open a pull request

- Open it as a draft until CI is green and you've reviewed your own diff.
- Fill in the [pull request template](../templates/pull-request-template.md): what and why, how it was tested, risks and rollback, and the security answers where they apply.
- Update documentation in the same pull request.

## 6. Review

- Respond to every comment. Fix it, or explain why not.
- Reviewers respond within one working day. See [Code review](../standards/version-control.md#code-review).
- Don't merge red, and don't skip checks to get green.

## 7. Merge and release

- Squash-merge into `develop` once approved and green. Delete the branch. You can't approve your own pull request.
- A release is cut as a `release/` branch from `develop`, and a release candidate tag builds the artifact once and deploys it to UAT. The Product Owner accepts it there. Only then does the release merge to `main`, with the final tag on the same commit. See [Releases](../standards/version-control.md#releases).
- Production is deployed by the pipeline, not by you, under an approved change request. See [change management](../standards/change-management.md) and [release management](../standards/release-management.md).
- Migrations run before the new version starts, and the old version must keep working with the new schema. See [Migrations](../standards/data-and-api.md#migrations). A change to a production database also follows [production database changes](../standards/data-and-api.md#production-database-changes).

## 8. Done

A work item is done when it meets the [definition of done](../standards/version-control.md#definition-of-done): criteria tested, standards met, CI green and approved, documentation updated, follow-ups recorded, and verified in a non-production environment where required.

## When a standard gets in the way

Use the smallest [exception](../standards/README.md#exceptions) possible, say why in a comment, and mention it in the pull request. If you need the same exception three times, propose changing the standard. See [CONTRIBUTING.md](../../CONTRIBUTING.md).
