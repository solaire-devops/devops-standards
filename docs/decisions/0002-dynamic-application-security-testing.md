# 0002. Dynamic application security testing

| | |
| --- | --- |
| **Status** | Proposed |
| **Date** | 2026-12-09 |
| **Deciders** | DevSecOps lead, DevOps lead, Cyber Security Manager |

## Context

The [CI/CD standard](../standards/ci-cd.md#quality-and-security-gates) already gates releases on static analysis (SAST), dependency scanning, secret scanning, infrastructure policy, and container image scanning. All of these inspect code, packages, or images. None of them tests the running application.

Some weaknesses only show up at runtime:

- Missing or weak security headers.
- Cookies without the `Secure`, `HttpOnly`, or `SameSite` attributes.
- Information leaked in error pages.
- Misconfigured TLS or CORS.
- Injection flaws reachable through the deployed routes.

[security.md](../standards/security.md#http-and-browser-hardening) sets rules for several of these, but nothing in the pipeline checks them. Dynamic application security testing (DAST) closes that gap.

DAST needs a deployed application, so it belongs after deployment to UAT and before promotion to production.

## Options considered

1. **No DAST. Rely on static scans and an annual penetration test.**
   - Pros: no setup or maintenance.
   - Cons: runtime misconfigurations go unchecked between penetration tests. A penetration test covers one moment, not every release.
2. **OWASP ZAP: a baseline scan on every release, plus a scheduled full scan.** ZAP is free and open source, and its maintainers publish GitHub Actions for both scans.
   - Pros: no licence cost. The baseline scan is fast and only observes traffic, so it's safe to run on every release. The full scan adds active attacks on a schedule. Rules live in a file in the repository.
   - Cons: the team configures sign-in for authenticated scans and tunes false positives. Findings need triage.
3. **A commercial DAST product**, for example Burp Suite DAST or Invicti.
   - Pros: stronger crawling of complex applications, better authentication support, and vendor support.
   - Cons: licence cost, and another tool to procure and run. Not justified before we know what ZAP misses.

## Decision

Option 2. Every release passes a ZAP baseline scan against UAT before promotion. High-risk alerts block the release. A full active scan runs against UAT at least monthly and before a major release. Dynamic analysis never runs against production.

Annual penetration testing, where the organization already does it, continues. DAST doesn't replace it.

## Consequences

- Each application needs a ZAP rules file in its repository and, for authenticated pages, dedicated UAT test accounts.
- The baseline scan adds a few minutes to each release. The full scan runs outside the release path.
- UAT must hold only synthetic data, as [security.md](../standards/security.md#personal-data) already requires, because active scans submit forms and can create or change records.
- The DevSecOps lead owns the scan configuration and triages findings. Medium and low alerts are recorded with a decision, like other scanners' findings below the blocking level.
- The rule is marked **[target]** until each repository's pipeline runs the scan.
- Follow-up: after three months, review the findings and false-positive rate, and decide whether ZAP is enough or a commercial tool is worth evaluating.

## References

- [ZAP baseline scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP full scan](https://www.zaproxy.org/docs/docker/full-scan/)
- [OWASP DevSecOps Guideline](https://owasp.org/projects/devsecops-guideline)

## Update, 2026-12-23

OLG-IT-PRC-024 v1.2 now requires most of this decision. A baseline scan against UAT passes before every release. A full active scan runs at least monthly, and before a Significant Release. Dynamic analysis never runs against production. The target of an active scan holds synthetic data only (OLG-IT-PRC-020 Section 7.1). The [CI/CD standard](../standards/ci-cd.md#dynamic-analysis) follows the procedure, so the full scan is now a **MUST**, not a **SHOULD**, and "major release" reads "Significant Release".

The choice of tool (OWASP ZAP) is still the open part of this record, and it stays Proposed until the team confirms it.
