# Chapter 1: Service Health and Observability

[Back to table of contents](../README.md)

**Objective:** Establish a common language for service health across independently operated services.

- Metrics, logs, traces, structured events and their respective costs and uses.
- SLIs, SLOs, SLAs and error budgets.
- Golden signals: latency, traffic, errors and saturation.
- Health dimensions: service, region, cell, tenant, dependency and deployment version.
- Leading versus lagging indicators; symptom-based versus cause-based alerts.
- Dependency graphs, partial outages and failure propagation.
- Missing telemetry versus genuinely healthy services.

A customer-facing availability SLI should represent successful eligible requests divided by all eligible requests, not merely host or process health. An upstream dependency failure can violate a downstream service's SLO even when its own implementation is operating correctly.

**Exercise:** Model health for a service whose request latency increases because its storage dependency is degraded. Distinguish customer impact from suspected cause, and explicitly represent unknown health.

**Principal-level question:** How can you establish a shared health model and reporting contract across thousands of service teams without discarding meaningful service-specific indicators?
