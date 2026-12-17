# Chapter 2: Large-Scale Telemetry Platforms

[Back to table of contents](../README.md)

**Objective:** Ingest and analyze operational data at scale, including during correlated outages.

- Regional ingestion, durable streams (e.g., Kafka or Event Hubs), processing and global aggregation.
- Event time, processing time, windows and watermarks.
- At-least-once delivery, deduplication and replay.
- Backpressure, bounded queues, batching and priority-aware load shedding.
- High-cardinality metrics, hot partitions and tenant isolation.
- Time-series storage, object storage, rollups and retention.
- Schema evolution and handling late/missing events.

A telemetry system must remain useful during incidents, when alert volume and diagnostic demand peak simultaneously. Prioritize essential health signals, bound expensive dimensions, and expose ingestion delay and dropped-signal counters so operators know when evidence is incomplete.

**Go lab (planned):** A bounded telemetry ingestion pipeline with batching, per-tenant quotas, queue limits and explicit overload behavior. Test burst traffic, slow consumers and tenant fairness.

**Principal-level question:** A widespread outage increases telemetry volume tenfold. How would you preserve critical signals and enforce fairness without hiding customer-impacting failures?
