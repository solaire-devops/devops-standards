# 0004. Release candidate flow and production gate integrity

| | |
| --- | --- |
| **Status** | Proposed |
| **Date** | 2026-12-18 |
| **Deciders** | DevOps lead, DevSecOps lead, Cyber Security Manager |
| **Consulted** | IT Director, product owner |

## Context

The [CI/CD standard](../standards/ci-cd.md) and the [version control standard](../standards/version-control.md) describe the path of a change: pull request, squash-merge, a release pull request to `main`, a tag, one build, deployment to UAT, then production. Review of that path found five problems.

1. **`main` receives a release before UAT has accepted it.** The release pull request merges to `main`, and UAT follows. If UAT fails, `main` already holds code that cannot ship, and the fix is a revert or a hotfix on the branch that is supposed to mean "released". The standards also never say which branch or tag deploys to UAT, so each repository decides for itself.
2. **The change request is checked by people, not by the pipeline.** The diagram says the pipeline checks the change request before deploying. No rule in the text requires it, and the text wins when they differ. The only check in the text is a monthly comparison after the fact.
3. **The people who build a change can alter the gate.** The gate is workflow files and environment settings. The standards require reviewers on the production environment but not on the files that define it, and they don't require that administrators follow the same rules.
4. **The pipeline's cloud trust is wider than the gate.** A trust policy that names the repository and the environment accepts any workflow in that repository that reaches the environment.
5. **Every release is a normal change.** Three approvers and two business days' notice for each release will slow the team, and the business then bypasses the process. [Decision 0003](./0003-operating-model-for-production-control.md) already asks for a fast route for urgent business changes.

## Options considered

1. **Keep the current order** (merge to `main`, then UAT).
   - Pros: no change.
   - Cons: `main` does not mean "accepted". A failed UAT needs a revert on the release branch. The trigger for UAT stays undefined.
2. **Release candidate before `main` (proposed).** A release candidate tag (`vX.Y.Z-rc.N`) on a `release/` branch builds the artifact once and deploys it to UAT. After acceptance, that same commit is merged to `main` and tagged `vX.Y.Z`. Production deploys the artifact that UAT accepted, by digest.
   - Pros: `main` only ever holds accepted code. UAT has one defined trigger. A failed candidate is fixed on the release branch with a new `-rc.N`, and `main` is untouched. The artifact is still built once.
   - Cons: a release branch exists for each release, and a candidate that needs a fix gets another build and another UAT run.
3. **Trunk-based development with release tags only.** Drop `develop`. Merge to `main` behind feature flags, and tag releases.
   - Pros: the shortest lead time and the least merge work.
   - Cons: it needs mature feature flags and fast, reliable tests. It changes the branching standard for every repository. It is a possible later step, not a fix for today's gaps.

## Decision

Option 2, with these controls for the gate. Detailed rules are in the standards named in the right-hand column.

| Area | Decision | Standard |
| --- | --- | --- |
| UAT trigger | A release candidate tag on a `release/` branch builds and deploys to UAT. A merge to `main` never deploys to UAT | [ci-cd.md](../standards/ci-cd.md#environments-and-promotion), [version-control.md](../standards/version-control.md#releases) |
| Same artifact | The final tag is placed on the commit that UAT accepted, and production deploys the digest built from it. Production never builds | [ci-cd.md](../standards/ci-cd.md#environments-and-promotion) |
| Change request gate | The production run takes a change request ID and fails unless the change management tool shows it approved, in its window, and for this version | [ci-cd.md](../standards/ci-cd.md#production-gate), [change-management.md](../standards/change-management.md#implementation) |
| Gate integrity | Pipeline, infrastructure, and environment files need review from the DevOps team. Administrators follow the same branch rules | [ci-cd.md](../standards/ci-cd.md#gate-integrity), [version-control.md](../standards/version-control.md#branching-model) |
| Cloud trust | The production role trusts one workflow on one repository ID, not any workflow that reaches the environment | [cloud-access.md](../standards/cloud-access.md#pipeline-roles) |
| Change types | Routine releases that pass every gate can be a pre-approved standard change. An urgent business change has its own fast route | [change-management.md](../standards/change-management.md#change-types) |

Option 3 stays open for a later decision.

## Consequences

- **Easier:** `main` means accepted. UAT has one trigger. A change request cannot be skipped by a pipeline run. A routine release no longer waits for three approvers.
- **Harder:** repositories that merge to `main` before UAT need to change their pipeline. A fix found in UAT costs another candidate build.
- **Needs the change management tool:** the change request check needs an API from the tool chosen in [0001](./0001-change-management-tool.md). Until then, the pipeline takes the ID as input and a DevOps reviewer checks the request by hand. That is a transition step, not the end state.
- **Follow-up:** the diagrams of the pipeline and the branching model show the old order and need redrawing. The text is authoritative until then. Existing repositories record a deviation until they move. They don't need an exception for the time it takes, but a repository that never moves needs one.

## Open questions

1. Which change management API will the pipeline call, and who owns the integration?
2. What are the exact criteria for a pre-approved standard change, and who approves the first list?
3. How long is a release candidate allowed to sit in UAT before it must be rebuilt from a fresher base?

## Update, 2026-12-23

OLG-IT-PRC-024 v1.2 adopts the core of this decision into the OLG procedure: the release candidate, the final tag on the accepted commit, deployment by digest, the ancestor-of-`main` check, rebuilding a stale candidate (default 30 days), and a production gate that fails closed with an independent approver. It answers open question 3: the default is 30 days, and the repository may set a different period.

The procedure also adds what this record didn't have:

- **Staging.** Required for a Significant Release, and for a release with a Balance-Affecting or irreversible database change. Other releases may skip it, recorded on the change request.
- **A Deployment Record** for every production deployment, and a bake time with rollback on a failed health check.
- **Provenance attestation** as a target state, with digest matching enforced now.
- **Routine releases as standard changes** aren't provided for in the OLG procedures. They stay a target in the [change management standard](../standards/change-management.md#routine-releases), and a Significant Release is never routine.

Open questions 1 and 2 are still open. The diagrams still need redrawing, with staging added. This record stays Proposed until the team accepts it, even though the procedure now requires most of it.
