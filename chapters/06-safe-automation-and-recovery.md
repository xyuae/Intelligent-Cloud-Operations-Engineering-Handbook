# Chapter 6: Safe Automation and Recovery

[Back to table of contents](../README.md)

**Objective:** Prevent automation from creating or amplifying production incidents.

- Policy-based remediation and risk classification.
- Human-in-the-loop approval and scoped identities.
- Blast-radius budgets, canaries and progressive remediation.
- Health gates, circuit breakers, rate limits and emergency stops.
- Reversible actions, rollback and compensating steps.
- Audit logs, action provenance and recovery validation.
- Independent safety enforcement for model-suggested actions.

A remediation plan is not an execution authorization. Verify its target scope, freshness, preconditions, budget and authorization at execution time. Start with a limited cohort, observe health for an appropriate interval, and stop expansion if health deteriorates or evidence becomes unavailable. Do not assume rollback is always possible.

**Exercise:** Design safe instance restart, deployment rollback and regional traffic shifting. Consider a storage outage where restarting healthy downstream instances worsens dependency load.

**Principal-level question:** How would you expand automation coverage while measuring and limiting automation-induced harm?
