# Contributing

Anyone on the team can propose a change to a standard. All changes go through a pull request.

## Types of change

| You want to... | Do this |
| --- | --- |
| Fix a typo or broken link | Open a pull request directly |
| Clarify wording without changing meaning | Open a pull request and explain what was unclear |
| Add or change a rule | Open an issue or draft pull request to discuss first, then add a decision record in `docs/decisions/` |
| Add a new standard | Copy [docs/templates/standard-template.md](docs/templates/standard-template.md) into `docs/standards/` and set its status to `Draft` |
| Retire a standard | Set its status to `Deprecated`, name its replacement, and add a decision record |

## Workflow

1. Branch from `main`. Use a descriptive name such as `docs/add-logging-standard` or `fix/branching-typo`.
2. Make your changes. Keep one topic per pull request.
3. Update [CHANGELOG.md](CHANGELOG.md) under `Unreleased`.
4. Open a pull request describing what changed and why.
5. Address review comments. Approval requirements are in [docs/governance/README.md](docs/governance/README.md).
6. Merge once approved. Maintainers tag releases.

## Writing style

- Write in Markdown. Use one `#` heading per file.
- Use plain, direct language. Prefer short sentences.
- Say what is **required** (must), **recommended** (should), or **optional** (may), and be consistent about it.
- Explain the reason behind a rule. A rule people understand is a rule people follow.
- Show a good and a bad example where it helps.
- Use relative links between documents so they work in any clone.
- File names are lowercase with hyphens, for example `code-review.md`.

## Commit messages

Use short, imperative subject lines (50 characters or fewer), for example `Add branching standard`. Add a body explaining why when the reason isn't obvious.

## Releases

Maintainers cut a release by moving `Unreleased` entries in the changelog under a new version heading and tagging the commit:

```
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

See the [versioning rules in the README](README.md#versioning) for choosing the version number.
