# Project baseline

The files every new repository starts with, so formatting, line endings, and review work the same way everywhere. Copy what you need and adjust it for the repository's languages. Rationale is in [general.md](../standards/general.md#formatting).

## Checklist

- [ ] `.editorconfig`
- [ ] `.gitattributes`
- [ ] `.gitignore` for the languages in use, including `.env`
- [ ] `.env.example` with placeholders for every variable
- [ ] Formatter and linter configuration, committed
- [ ] `README.md` with setup, test, and run commands
- [ ] Pull request template (see [pull-request-template.md](./pull-request-template.md))
- [ ] An entry in the Repository Register, with an owner and a classification (see [version-control.md](../standards/version-control.md#repositories))
- [ ] `CODEOWNERS`, naming the DevOps team for pipeline and infrastructure paths, and the code owners for Critical paths
- [ ] Branch protection set to the [baseline](../standards/version-control.md#branch-protection-baseline): one aggregating check, approvals that go stale, no bypass for administrators, no force-push
- [ ] Tag protection on release tags
- [ ] CI pipeline that runs the same commands developers run locally
- [ ] Dependency update bot (Dependabot or Renovate)
- [ ] Secret scanning in CI

## .editorconfig

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2
max_line_length = 100

[*.py]
indent_size = 4

[*.md]
trim_trailing_whitespace = false
max_line_length = off

[Makefile]
indent_style = tab
```

## .gitattributes

```gitattributes
* text=auto eol=lf
*.md text eol=lf
*.sh text eol=lf
*.ps1 text eol=crlf
```

Add `.gitattributes` in its own pull request, because it can renormalize existing files and make a large diff.

## Prettier

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "trailingComma": "all",
  "semi": true
}
```

## Ruff

See [python.md](../standards/python.md#recommended-ruff-configuration).

## Commit and branch conventions

Commit messages follow Conventional Commits, and branches are named `<type>/<work-item>-<slug>`. See [version-control.md](../standards/version-control.md).
