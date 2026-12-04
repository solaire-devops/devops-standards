# Scripting and Configuration File Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/scripting.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Shell scripts, PowerShell, YAML, and JSON |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md#scripts-and-tooling), [python.md](./python.md#scripts) |

## Purpose

Scripts and configuration files are code. They are small, easy to get wrong, and often run with broad permissions, so they follow rules too.

## Choosing a language

Prefer Python for anything beyond a few commands. The team works on Windows and Linux, and Python scripts can run on both with `pathlib` and no platform-specific commands. See [python.md](./python.md#scripts). Use shell when it's the right tool: gluing commands together, or running inside a CI step or a container.

## Shell scripts

- Start with `#!/usr/bin/env bash` and `set -euo pipefail`.
- State the purpose, the required permissions, and the usage in a header comment.
- Quote every expansion (`"$var"`), use `[[ ... ]]`, and use `local` in functions.
- Check required tools and arguments up front, with a clear error.
- Make scripts safe by default: a dry run or a confirmation before anything destructive, and print the target environment first.
- Lint with `shellcheck` and format with `shfmt` **[automated]**.
- Name files `kebab-case.sh` or `snake_case.sh` to match their directory.
- Never `echo` a secret. Don't enable `set -x` around one.

## PowerShell

Use PowerShell only where it's unavoidable, for example Windows administration.

- Name functions `Verb-Noun`, with an approved verb.
- Start with `Set-StrictMode -Version Latest` and `$ErrorActionPreference = "Stop"`.
- Pass `-Encoding utf8` (or `utf8NoBOM` on PowerShell 7) explicitly on file writes. Windows PowerShell 5.1 writes a byte order mark by default.
- Support `-WhatIf` and `-Confirm` for scripts that change state (`[CmdletBinding(SupportsShouldProcess)]`).
- Lint with PSScriptAnalyzer.

## YAML

- 2 spaces, no tabs, no trailing whitespace, and a newline at the end of the file.
- Use consistent quoting. Quote strings that YAML would misread: `"on"`, `"1.10"`, `"0755"`, and anything with `: `.
- Keep one concern per file.
- Comment *why* a non-obvious value is what it is, with a work item or document reference.
- Lint with `yamllint`, or the workflow-specific linters in [ci-cd.md](./ci-cd.md).

## JSON

- 2-space indentation, double quotes, and no trailing commas. JSON allows no comments. Use JSONC or YAML where comments are needed.
- Generated records, such as load-test results and API documents, MUST NOT contain secrets. A generator masks sensitive keys such as `api_key` and `password`.
- Validate JSON files against a schema where one exists.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
