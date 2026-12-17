# Chapter 3: Incident Detection and Correlation

[Back to table of contents](../README.md)

**Objective:** Convert noisy signals into actionable incident hypotheses while preserving independent failures.

- Static thresholds, dynamic baselines, anomaly detection and multi-window SLO burn rates.
- Alert fingerprints, deduplication, suppression and routing.
- Temporal, spatial and topological correlation.
- Dynamic dependency graphs and blast-radius estimation.
- Incident state machines, grouping, merging, splitting and resolution.
- Event-time uncertainty, stale topology and incomplete evidence.
- Detection delay, false positives, false merges and missed incidents.

Example: a shared storage service degrades in one region. Two hundred dependent services report elevated latency and fifty page their on-call teams. The correlation engine should preserve every underlying signal, propose a shared incident, and allow independently supported failures to remain visible.

```mermaid
flowchart LR
    A[Health alerts] --> B[Normalize and deduplicate]
    B --> C[Time and region windows]
    D[Versioned dependency graph] --> E[Correlation engine]
    C --> E
    E --> F[Incident hypotheses]
    F --> G[Persistent incident state]
    G --> H[On-call routing and updates]
    I[New contradictory evidence] --> E
```

**Go lab (planned):** Build a streaming correlation engine using time windows, scoped dependency traversal and persistent incident IDs. Test duplicates, late events, independent concurrent incidents and graph changes.

**Principal-level question:** How do you reduce 10,000 alerts to a few actionable incidents without suppressing unrelated failures? Explain how the system handles false correlation, how operators correct it, and what gets measured.
