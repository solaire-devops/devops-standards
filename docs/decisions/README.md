# Decisions

Decision records capture the context and reasoning behind a standard, so future readers understand why a rule exists before proposing to change it.

Create a record from the [decision record template](../templates/decision-record-template.md). Number records sequentially, and never renumber or delete them. When a decision is replaced, set the old record to `Superseded` and link to the new one.

An [exception](../governance/README.md#exceptions) is recorded here too, from the [exception record template](../templates/exception-record-template.md). Its title starts with `Exception:`, and the record carries the expiry date. A renewal is a new record that supersedes the old one; an exception that lapses is set to `Expired`, with the outcome recorded in it. `Expired` applies to exceptions only; a refused request is `Rejected`, as for any decision.

| ID | Title | Status | Date |
| --- | --- | --- | --- |
| [0001](./0001-change-management-tool.md) | Change management tool | Proposed | 2026-12-09 |
| [0002](./0002-dynamic-application-security-testing.md) | Dynamic application security testing | Proposed | 2026-12-09 |
| [0003](./0003-operating-model-for-production-control.md) | Operating model for production control | Proposed | 2026-12-10 |
| [0004](./0004-release-candidate-flow-and-production-gate-integrity.md) | Release candidate flow and production gate integrity | Proposed | 2026-12-18 |
