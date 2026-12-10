# Reference patterns

[Standards index](README.md) · [简体中文](../zh-CN/reference-patterns.md)

Choose a pattern that fits the project and record the decision.

| Situation | Recommended approach |
| --- | --- |
| Multiple components in one repository | Keep a top-level index and component owners, with component-specific build instructions and release triggers. Test shared dependencies across affected components. |
| Existing integration or maintenance branches | Document each branch's purpose and protection, who promotes changes, and how fixes reach all supported versions. Keep release environments independent of branch names where practical. |
| Configuration spans several layers | Update safe defaults, bindings, [deployment manifests](../glossary.md#manifest), validation and onboarding docs together as applicable. |
| A [shared contract](../glossary.md#contract) changes | Inventory consumers, stage a compatible contract as needed, and verify clients against the exact version they consume. Track [rollout](../glossary.md#rollout) order and old-version support. |
| Build and deployment have different owners | Hand off the [immutable artifact](../glossary.md#artifact) identifier and build evidence. The deployment owner approves [promotion](../glossary.md#promotion), reconciles [desired state](../glossary.md#desired-state) and verifies what is running. |
| A [migration](../glossary.md#migration) or restore needs rehearsal | Use an isolated environment and representative sanitized or synthetic data. Record the tested version, duration, recovery result and unverified production conditions. |

## Correlated process telemetry

This example applies [COD-04](02-development/coding-standards.md) and [SEC-01](03-quality/security-standards.md) to a fictional queued `report.generate` operation. Reuse existing [instrumentation](../glossary.md#instrumentation), adding only the missing business meaning.

| Boundary | Signals and interpretation |
| --- | --- |
| Request and queue handoff | Reuse the framework request trace. Carry approved correlation into background processing through [trace context or links](../glossary.md#distributed-tracing); the worker need not share one long-lived request trace. |
| Worker begins and calls a dependency | Measure queue waiting as a duration, and reuse the dependency trace. Keep queue wait distinct from execution time. |
| Retry scheduled | Add a structured `retry_scheduled` event with the attempt number and a reviewed, bounded reason category when existing instrumentation lacks it. Distinguish attempt failures from the eventual operation outcome. |
| Operation completes | Record a terminal operation outcome such as `succeeded`, `rejected`, `failed` or `cancelled`. Assign one instrumentation owner to the operation counter and duration so overlapping wrappers do not double-count them. |

Use bounded `operation` and `outcome` [metric dimensions](../glossary.md#metric-cardinality). Approved nonsensitive correlation identifiers belong in logs or traces, not metric labels. Exclude credentials, raw URLs with queries, file contents and request/response/job payloads.

For verification, drive synthetic success, rejection, retry-and-recovery, final-failure and cancellation cases through the configured gateway/proxy, application and collection destination as applicable. Query collected logs, traces and metrics to check correlation, outcomes and the defined attempt/operation measurements. Send distinctive synthetic sensitive-value markers and confirm they are absent from upstream access logs and all collected signals. Keep per-run evidence outside the repository under [TST-06](03-quality/testing-standards.md) and [MNT-09](05-maintenance/maintenance-standards.md#keep-acceptance-records-outside-source-repositories).
