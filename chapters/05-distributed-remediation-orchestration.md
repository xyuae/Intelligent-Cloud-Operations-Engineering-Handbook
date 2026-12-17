# Chapter 5: Distributed Remediation Orchestration

[Back to table of contents](../README.md)

**Objective:** Execute recoveries with durable progress, correct concurrency and safe retries.

- Desired-state reconciliation and persistent workflows.
- Remediation operation IDs, idempotency keys and downstream contracts.
- Optimistic concurrency, leases, fencing and resource ownership.
- Checkpointing, retry policies, exponential backoff and jitter.
- Resource reservations, conflict scopes and bounded worker pools.
- Sagas, compensating operations and uncertain outcomes.
- Authorization and execution-time precondition validation.

Persist intent before executing external actions. Use a stable operation ID and an idempotent downstream API where supported. After a timeout or crash, reconcile observed state rather than assuming the operation failed. A lease alone cannot prevent a stale owner from acting; fencing must be enforced at the relevant downstream write or execution boundary.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Approved
    Approved --> Executing
    Executing --> Verifying: Outcome known
    Executing --> Unknown: Timeout or crash
    Unknown --> Verifying: Observed effect
    Unknown --> Executing: Safe retry established
    Unknown --> ManualReview: Cannot determine safely
    Verifying --> Succeeded: Health and invariants pass
    Verifying --> Compensating: Recovery fails
    Compensating --> ManualReview: Compensation uncertain
    Compensating --> Failed: Safe stopping state
    Pending --> Cancelled
```

**Go lab (planned):** Build a persistent operation controller with a rate-limited queue, optimistic updates, fencing-aware adapters, crash recovery and tests for duplicate submission and ambiguous execution results.

**Principal-level question:** Two controllers attempt conflicting actions on the same dependency. How do you coordinate them under partition, stale ownership and unknown downstream outcomes? Explain why unconditional exactly-once external execution may be impossible.
