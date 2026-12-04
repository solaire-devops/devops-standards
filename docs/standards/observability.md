# Observability Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/observability.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Logs, metrics, alerts, dashboards, and health checks for every service |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md#logging), [security.md](./security.md), [nestjs.md](./nestjs.md), [python.md](./python.md) |

## Purpose

Every failure leaves a signal, and the people on call can act on it. The examples use Prometheus and Grafana. The principles apply to any monitoring stack.

## Before you add anything

Confirm that the metric, dashboard panel, or alert you want doesn't already exist, and find where it's wired. Don't add panels for components that aren't deployed. Keep a catalog of metrics and service-level objectives where the team can find it.

## Logs

The rules for log content and levels are in [general.md](./general.md#logging). In addition:

- Write one structured event per line to standard output. The platform collects it.
- Give every request a server-generated correlation id, return it in a response header, and put it in every log line and audit record for that request. Never accept it from the client.
- Log ids, outcomes, and durations. Don't log request bodies, headers, tokens, or personal data.
- Log an unexpected error once, at the boundary that handles it.

## Metrics

- Name metrics `<service>_<component>_<what>_<unit>` in `snake_case`, with a base unit (`_seconds`, `_bytes`, never milliseconds). Counters end in `_total`. A gauge or histogram doesn't. Examples: `billing_api_requests_total`, `billing_api_request_latency_seconds`.
- **Labels have low, bounded cardinality.** Allowed: method, route template, status code, tier, source. **Never** a user id, account id, email, trace id, or free text. This is both a performance rule and a privacy rule.
- Use the route *template* (`/users/{id}`), not the raw path.
- Write help text that states what is measured and the unit. Pick histogram buckets around the objective you alert on.
- Don't expose the metrics endpoint without a recorded access-control decision.
- Count caught errors at the boundaries that swallow them, such as worker loops.

## Alert rules

- Name alerts `<Service><Component><Condition>` in `PascalCase` (`BillingBacklogHigh`).
- Every alert has:
  - a `severity` label (`warning` or `critical`), with the conditions for each documented;
  - a `for:` duration, so a blip doesn't fire it;
  - `summary` and `description` annotations that say what is wrong and what to look at;
  - a runbook link annotation once a runbook exists.
- **Alert on symptoms users or operators feel** (latency, backlog, failures), not on every internal cause.
- A threshold changed from a default carries a comment with the evidence, such as a load test.
- Validate the rules in CI (`promtool check rules`) **[automated]**.

## Dashboards

- Provision dashboards from files in the repository, not by editing them in the UI.
- Panels use the standard metric names and show units.
- Each service has one overview dashboard: traffic, errors, latency, saturation.

## Health checks

- The health route stays cheap, public, and free of detail.
- Separate liveness (the process is up) from readiness (dependencies are reachable) where the platform supports it.
- Health checks don't write data and don't call slow dependencies on every request.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
