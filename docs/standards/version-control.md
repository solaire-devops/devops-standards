# Version Control, Pull Request, and Review Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.4 |
| **Source** | `docs/standards/version-control.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Every change to every repository, by people and by AI assistants |
| **Last reviewed** | 2026-12-23 |
| **Related** | [general.md](./general.md), [ci-cd.md](./ci-cd.md), [cloud-access.md](./cloud-access.md), [pull request template](../templates/pull-request-template.md), [OLG procedure alignment](../governance/olg-procedure-alignment.md) |

## Purpose

A consistent way to branch, commit, review, and release, so history is readable, reviews are fast, and every change is traceable.

This standard implements OLG-IT-PRC-023. Most of its requirements are settings that are either on or off, and a repository's configuration page shows which. That makes them easy to evidence and easy to fail. Where this standard and the procedure differ, the procedure wins.

## Repositories

### Register and classification

1. Every repository that holds OLG code, configuration, infrastructure definitions, or pipeline definitions **MUST** be in the Repository Register before it holds any code. An entry records the repository, its Repository Owner, the system it serves, its classification, its protected branches, the Code Owner paths, and whether it feeds a production deployment.
2. The Repository Owner is a named person who is accountable for the content, classification, and access list. A repository with no owner is assigned one, or archived, within 30 days of being found.
3. The classification follows the OLG asset criticality of the system the repository serves:

   | Class | Applies to | Protection |
   | --- | --- | --- |
   | Critical | The gaming platform, player wallet, payment and cashier, authentication, KYC, and game-outcome logic | The full baseline, two approvals, mandatory Code Owner review, and signed commits |
   | High | Back-office systems, internal applications that handle player data, and infrastructure as code for production | The full baseline, one approval |
   | Standard | Internal tooling, reporting, and automation with no production write path | The full baseline, one approval |
   | Sandbox | Experiments with no route to production and no OLG data | A register entry and an owner. Protection is optional |

4. GRC reviews the register each quarter, with the access recertification.

## Branching model

- **`main`** is the release branch. **`develop`** is the integration branch.
- **Application code repositories MUST have both `main` and `develop`.** Both are long-lived and protected, and neither is deleted.
- **Documentation-only repositories**, such as this standards repository, **MAY** omit `develop`. Their only long-lived branch is `main`, which is protected.
- Changes arrive through pull requests with passing CI, never by direct push. Branch protection on every long-lived branch enforces this, with the settings in [Branch protection baseline](#branch-protection-baseline) **[automated]**.
- Branch protection also applies to administrators, dismisses approvals when new commits are pushed, and requires a code owner's approval for pipeline and infrastructure files. See [ci-cd.md](./ci-cd.md#gate-integrity) **[automated]**. The same rules protect `release/` branches, which a ruleset covers because a branch pattern can't be protected one by one.
- Commits on protected branches are signed and shown as verified, so a change can be tied to the person who made it. This **MUST** be on for Critical repositories, and is a **[target]** elsewhere. Until then, the platform audit log evidences authorship.
- **Branch from `develop`**, or from `main` in a repository without `develop`. A production hotfix branches from `main` and merges into `main`. Then `main` is merged back into `develop`, so `develop` always contains everything on `main`.
- Keep branches short-lived (days, not weeks) and update them often from the branch they started from. One branch, one purpose.
- Which branch may change which environment is defined in one place, in the repository's pipeline configuration. Don't restate it in documents. See [ci-cd.md](./ci-cd.md#environments-and-promotion).

![Branching model: two feature branches from develop, one rebased after the other merges, a release merged into main, and a hotfix merged into main and back into develop](./diagrams/branching-model.png)

The diagram summarizes the rules in this section, [Updating your branch](#updating-your-branch), and [Merge methods](#merge-methods). Where they differ, the text wins. Source: [branching-model.svg](./diagrams/branching-model.svg).

### Branch protection baseline

Apply these settings to every protected branch **[automated]**. The aggregating check is the single required check described in [ci-cd.md](./ci-cd.md#pipeline-principles).

| Setting | Required state |
| --- | --- |
| Required approvals | At least 1. At least 2 for Critical repositories |
| Authors approve their own pull request | Prevented |
| Approvals dismissed on new commits | On |
| Review from code owners | On for Critical repositories. On for pipeline and infrastructure paths in every repository |
| Status checks must pass | On, through the single aggregating check |
| Branch up to date before merging | On |
| Conversations resolved before merging | On |
| Signed commits | On for Critical repositories. A target elsewhere |
| Bypass of these rules | Not allowed, administrators included |
| Who can push | The deployment service identity only. Merge is the only way in |
| Force pushes | Off |
| Branch deletion | Off |
| Tag protection on release tags | On. A release tag can't be moved or deleted |

1. **A rule that administrators can bypass is advice.** It makes every other setting conditional, and most platforms allow the bypass by default. Turn it off explicitly.
2. Where a break-glass bypass must exist, it is a **named identity**, not a role or a group. It is documented under the OLG break-glass guide, logged each time it is used, and reviewed quarterly by GRC. It is never left as a silent platform default.
3. Only two people administer a repository: the DevOps lead and the DevSecOps lead. Repository Owners hold *maintain*. Administrator access is privileged access. Where the DevSecOps lead role is unfilled, the IT Director names the second administrator and records them in the register.
4. A repository's configuration is sampled each quarter against this baseline.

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

### Updating your branch

When other pull requests merge into `develop` while you're working, your branch falls behind and may conflict. Bring it up to date at least once a day while it's open, and again before you ask for review.

There are two ways to do it. **Rebase** replays your commits on top of the latest `develop`, which rewrites your branch's history. **Merge** adds a commit to your branch that brings in the latest `develop`, and rewrites nothing. Because pull requests are squash-merged, either way your change lands on `develop` as one commit. The choice only affects how you resolve conflicts and what the reviewer sees.

The base is the branch you started from: `develop` for most branches, and `main` for a hotfix or in a repository without `develop`.

#### Which to use

| Situation | Use | Why |
| --- | --- | --- |
| Only you have pushed commits to the branch. This is the usual case, even when other people's branches also started from `develop` | **Rebase** | The pull request shows only your changes, and you resolve conflicts one commit at a time |
| Someone else has pushed commits to the same branch | **Merge** | A rebase rewrites the commits they have locally, and they would have to recover their copy |
| A reviewer has checked out your branch, or a review with many comments is in progress | **Merge** | A rebase changes the commits the reviewer is looking at |
| A rebase keeps stopping on the same conflict in commit after commit | **Merge**, or squash your own commits into one and then rebase | One conflict resolution instead of many |
| You aren't sure which applies | **Merge** | It's always safe. The squash merge removes the extra commit from `develop` |
| The branch is `main` or `develop` | **Never rebase** | They are shared by everyone. Branch protection blocks force-pushes to them |

Rules for both:

- Fetch first, and update from the remote branch (`origin/develop`), not from a local copy that may be out of date.
- After resolving conflicts, run the tests locally before you push. CI runs them again on the push.
- After a rebase, push with `git push --force-with-lease`, **never** `git push --force`. `--force-with-lease` refuses to push if the remote branch has commits you haven't fetched, so you can't overwrite someone else's work.
- Don't rebase a branch someone else has pushed to, even if you're sure they've finished.

#### Example 1: rebase your own branch

Two developers start stories from `develop` on the same day:

- Developer 1 creates `feature/abc-123-user-deactivation`.
- Developer 2 creates `feature/abc-124-audit-export`.

Both stories change the same service. Developer 2's pull request merges first, so Developer 1's branch is now behind `develop` and conflicts with it.

Developer 1 is the only person who has pushed to their branch, so they rebase:

```bash
git fetch origin
git switch feature/abc-123-user-deactivation
git rebase origin/develop
```

Git stops at the first commit that conflicts. Developer 1 fixes the files it lists, then continues:

```bash
git add <the files you fixed>
git rebase --continue
```

They repeat this until the rebase finishes. To give up and return the branch to how it was before the rebase, they run `git rebase --abort`.

Then they run the tests and push:

```bash
git push --force-with-lease
```

The pull request now shows only Developer 1's changes, on top of the current `develop`.

#### Example 2: merge into a shared branch

Developer 1 and Developer 3 pair on `feature/abc-130-billing-retry`, and both push commits to it. A pull request from another story merges into `develop` and conflicts with their branch.

Developer 3 has commits on the branch, so Developer 1 merges instead of rebasing:

```bash
git fetch origin
git switch feature/abc-130-billing-retry
git pull                       # get Developer 3's latest commits first
git merge origin/develop
```

If there are conflicts, Developer 1 fixes the files, then completes the merge:

```bash
git add <the files you fixed>
git commit
```

To give up instead, they run `git merge --abort`.

Then they run the tests and push normally:

```bash
git push
```

Developer 3 gets the merge with an ordinary `git pull`. Nothing was rewritten, so their copy of the branch still matches.

GitHub's **Update branch** button on a pull request does the same merge. Use it when there are no conflicts and you don't need to test locally first.

#### Example 3: a hotfix

A hotfix branch starts from `main`. If another hotfix merges into `main` first, update from `main`, not from `develop`. The same table applies:

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease
```

#### Fewer conflicts

How you update matters less than how often conflicts happen in the first place:

- Keep pull requests small and branches short-lived. See [Pull requests](#pull-requests).
- Update your branch every day, so each conflict is small.
- Tell the team before changing shared hot spots, such as migrations, route tables, and shared configuration.
- Keep mass reformatting and renaming in their own pull requests.
- Run `git config --global rerere.enabled true`. Git then remembers how you resolved a conflict and applies the same resolution when it meets that conflict again.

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
- **Base** is `develop`, or `main` for a hotfix or in a repository without `develop`.
- **Description** uses the [pull request template](../templates/pull-request-template.md). It states what changed and why, links the work item or decision, lists how it was tested with the exact commands and their results, notes risks and rollback, shows screenshots for UI changes, and answers the [security questions](./security.md#reviewing-for-security) where they apply.
- **Draft until ready.** Mark it ready when CI is green and you have reviewed your own diff.
- **CI must pass.** Don't merge red. Don't skip hooks or checks to get green. Fix the cause.
- **Merge with the method for the pull request's type.** See [Merge methods](#merge-methods). The author doesn't merge their own change without an approving review **[automated]** through branch protection.
- Delete the branch after merge.
- Update documentation in the same pull request.
- Don't claim a change is "verified" without evidence. State the commands you ran and what they showed.

### Merge methods

| Pull request | From | Into | Method |
| --- | --- | --- | --- |
| Feature, fix, refactor, chore, docs | A working branch | `develop`, or `main` in a repository without `develop` | **Squash** |
| Hotfix | `hotfix/` branch | `main` | **Squash** |
| Fix found in UAT | A working branch | The `release/` branch | **Squash** |
| Release, after UAT acceptance | The `release/` branch | `main` | **Merge commit** |
| Back-merge after a release, and after a hotfix | `main` | `develop` | **Merge commit** |

Squashing gives each piece of work one commit on the trunk, with the pull request title as its message. Release pull requests and back-merges use a merge commit instead, because squashing them would give `main` commits that `develop` doesn't have. The two branches would then drift apart, and every later release and back-merge would conflict.

- Enable squash merging and merge commits in the repository settings. Disable rebase merging.
- The reviewer checks that the merge method matches this table **[review]**.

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
- Approval says you have read and understood the change, not that it compiled. If you can't assess a change, ask for a code owner or a subject-matter reviewer instead of approving. Declining a review you aren't qualified for is correct.
- Resolve every comment that needs action before merge. The conversation-resolution setting enforces this.
- Review turnaround is measured. How many reviews each person does is not, because counting them produces fast approvals and not good ones.
- Record the review on the pull request using the reviewer's checklist in the [pull request template](../templates/pull-request-template.md). It records the pull request, the linked requirement, scope, secure coding categories, secrets, error handling and logging, tests, data handling, compatibility, dependencies, rollback, whether a code owner reviewed, and the reviewer, who isn't the author.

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
| Scope | Does the change do what the linked requirement says, and nothing else? An oversized pull request is returned to be split |
| Secrets | No credentials, keys, tokens, or connection strings. Secret scanning is a backstop, not the control |
| Dependencies | Is each new dependency justified and scanned? |

Review a change to the code that handles wallets, payments, credits, or game outcomes with a code owner, because these are Critical paths.

## Definition of done

A work item is done only when all of these hold:

1. Acceptance criteria and edge cases are implemented and tested.
2. The change meets the standards, or deviations are documented.
3. CI is green and the pull request is approved.
4. Documentation is updated.
5. Manual follow-ups (migrations, configuration, secrets) are recorded where the team tracks them.
6. The change is deployed to a non-production environment and checked there, where the work item requires it.

## Repository access

1. Access is requested through the access request process, naming the repository, the role, and the business reason. The repository must be in the register.
2. Roles are read, write, maintain, and administrator, granted on least privilege.
3. Use individual named accounts. Shared repository accounts are prohibited.
4. Automation uses a registered service identity, scoped to the minimum it needs. See [ci-cd.md](./ci-cd.md#pipeline-principles).
5. Vendor and contractual access is named, sponsored, and time-bound to at most **90 days**, renewable only with a fresh approval. For someone without an employee ID, access expires at the earlier of the end of the engagement and 90 days.
6. Standard access is recertified every six months. Administrator access is recertified every three months. The quarterly review in [cloud-access.md](./cloud-access.md#granting-reviewing-and-removing-access) covers both.
7. Access is removed within **24 hours** of someone leaving, and at once for an involuntary or high-risk departure. Removal includes personal access tokens, SSH keys, and any service identity held in the person's name.
8. A secret that is committed is treated as compromised and rotated, because removing the commit doesn't undo the exposure. See [security.md](./security.md#secrets).

## Releases

Proposed in [decision 0004](../decisions/0004-release-candidate-flow-and-production-gate-integrity.md). The pipeline side is in [ci-cd.md](./ci-cd.md#release-candidates).

1. **Cut a release branch.** `release/<version>` is created from `develop` and names the work it contains. Only fixes for what UAT finds are added to it, through pull requests squashed into the branch.
2. **Tag a release candidate.** `vMAJOR.MINOR.PATCH-rc.N` on the release branch builds the artifact once and deploys it to UAT. A fix found in UAT gets the next candidate number.
3. **Accept in UAT.** The product owner accepts a candidate. See [change-management.md](./change-management.md#release-package).
4. **Merge to `main`.** A pull request from the release branch to `main`, merged with a merge commit, lists the included work and any manual steps (migrations, configuration, secrets). A release pull request is opened only for an accepted candidate.
5. **Tag the release.** The final tag `vMAJOR.MINOR.PATCH` is placed on the accepted candidate's commit, not on the merge commit, so the tag and the artifact UAT accepted refer to the same code. The production run deploys that artifact by digest.
6. **Back-merge.** `main` is merged into `develop` with a merge commit, so fixes made on the release branch reach `develop`.

- In a repository without `develop`, a release candidate is a tag on `main` and the final tag is on the same commit. A hotfix follows the same path from `main`, with a UAT run proportionate to its risk, unless it is an emergency change under [change-management.md](./change-management.md#emergency-changes).
- Releases are tagged `vMAJOR.MINOR.PATCH` ([SemVer](https://semver.org/)) **[target]**. Release candidates are tagged `vMAJOR.MINOR.PATCH-rc.N`, and neither kind of tag is moved or deleted once pushed **[automated]**.
- Migrations run before the new application version starts. The previous application version MUST keep working with the new schema. See [data-and-api.md](./data-and-api.md#migrations).
- Container images are versioned and immutable per release, so rollback is a redeploy.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
| 0.2 | 2026-12-10 | Benjie Velarde | Application code repositories must keep protected `main` and `develop` branches. Documentation-only repositories may omit `develop`. Added when to rebase and when to merge to update a branch, with examples. Release pull requests and back-merges use a merge commit. Added a branching model diagram |
| 0.3 | 2026-12-18 | Benjie Velarde | Proposed in decision 0004: releases go through a `release/` branch and release candidate tags, UAT accepts a candidate before it is merged to `main`, and the final tag is placed on the accepted commit. Branch protection applies to administrators and requires code owners for pipeline files. Signed commits are a target. Tags are never moved |
| 0.4 | 2026-12-23 | Benjie Velarde | Aligned with OLG-IT-PRC-023 v1.2. The repository register, owners, and the Critical, High, Standard, and Sandbox classes. A branch protection baseline table, with two approvals and signed commits for Critical repositories, up-to-date and conversation-resolved merges, push restricted to the deployment identity, and a named break-glass identity. Two named administrators. Repository access: named accounts, 90-day vendor limit, six-month and three-month recertification, and removal within 24 hours. Review conduct and the reviewer's checklist |
