# Pull request template

Copy this into `.github/pull_request_template.md` in each repository. Delete sections that don't apply, but don't leave one blank without saying why.

```markdown
## What and why

<!-- What changed, and why. Link the work item or decision record. -->

## Work item / decision

<!-- ABC-123, decision 0023 -->

## How it was tested

<!-- The exact commands you ran and what they showed. Screenshots for UI changes. -->

## Risks and rollback

<!-- What could go wrong, and how to undo it. Migrations, configuration, and secrets needed at deploy time. -->

## Security and privacy

<!-- Only for changes to routes, data fields, file handling, or integrations. -->
- Who is allowed to do this, and where is it enforced and tested?
- What personal data is read, stored, logged, or returned?
- What happens with hostile input?
- Is it audited, including failures?
- Does it add a secret, dependency, network path, or permission?

## Manual follow-ups

<!-- Steps a person must do after merge or deploy. -->

## Checklist

- [ ] Follows the engineering standards
- [ ] Tests added or updated, and they fail without the change
- [ ] Format, lint, type-check, test, and build pass
- [ ] No secrets or personal data in code, tests, logs, or docs
- [ ] Documentation and API documents updated
- [ ] Version and revision history updated for any standard I changed
- [ ] I reviewed my own diff
```

See [version-control.md](../standards/version-control.md#pull-requests) for the rules behind each section.
