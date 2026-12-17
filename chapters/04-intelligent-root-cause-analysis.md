# Chapter 4: Intelligent Root Cause Analysis

[Back to table of contents](../README.md)

**Objective:** Rank explainable diagnostic hypotheses using multiple evidence sources rather than treating correlation as causation.

- Dependency graph traversal and fault propagation.
- Statistical correlation versus causal evidence.
- Deployment, configuration and infrastructure change correlation.
- Historical incident retrieval and similarity search.
- Evidence provenance, uncertainty and competing hypotheses.
- Retrieval-augmented generation (RAG), LLM-assisted investigation and tool access.
- Hallucination prevention, evaluation and human review.

Separate observations from conclusions. An incident report could state that storage latency increased before downstream latency, that the affected services share the dependency, and that a recent change coincides with the regression. These observations support a hypothesis but do not prove it.

Design diagnostic output around ranked hypotheses, supporting and contradictory evidence, confidence calibration, missing information and recommended non-destructive checks. Treat operational data as untrusted input. An LLM may propose actions; it must not bypass authorization, policy, or deterministic safety checks.

**Exercise:** Design an engine joining telemetry, topology, changes and historical incidents to rank causes. Evaluate on historical incidents and previously unseen failure classes.

**Principal-level question:** What evidence and validation would you require before an AI-generated diagnosis influences a production remediation decision?
