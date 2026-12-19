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


## 2.1 Why telemetry is not just alerts

An event is a unit of operational evidence: a metric sample, structured log, trace span, deployment notification, or probe result. An alert is a derived observation indicating a condition requiring attention. An incident is a coordinated response to one or more related symptoms with potential customer impact.

An outage can produce millions of events per second but only a handful of incidents. We want to preserve information needed to detect and diagnose the incident, not page on every event.

| Signal | Example | Why it matters during an outage |
| --- | --- | --- |
| Metrics | Request count, errors, latency histograms | Cheap aggregated evidence of customer impact. |
| Logs | Structured database timeout messages | Rich diagnostic evidence; can grow rapidly during retries. |
| Traces | Dependency calls and spans | Locate where a request fails; sampling must be considered. |
| Change events | Deployment and configuration changes | Correlate possible causes with incident onset. |
| Heartbeats/probes | Last-seen service heartbeat, independent synthetic request | Distinguish missing telemetry from observed health. |

## 2.2 Capacity planning for an alert storm

Use the interview workload in [Chapter 9](09-end-to-end-intelligent-cloud-operations-system-design.md#97-next-interview-exercise-tenfold-telemetry-storm): 30 regions, 10 million events/s normally, 100 million events/s during a storm, 1 KB average payload before overhead.

| Calculation | Normal | Peak |
| --- | ---: | ---: |
| Raw payload bandwidth globally | 10 GB/s | 100 GB/s |
| Mean per-region bandwidth (uniform traffic, not a sizing guarantee) | 333 MB/s | 3.33 GB/s |
| One hour at this rate | 36 TB | 360 TB |
| 24 hours at normal rate | 864 TB | Not assumed sustained |

Replication factor three implies roughly three times the stored bytes for the replicated log before compression and overhead; network replication and consumer reads add traffic beyond ingress. Actual records and processing cost vary by signal, encoding, cardinality, and tenant. Benchmark the full path, not just the broker.

If one region produces 40% of the peak, it receives 40 million events/s, or 40 GB/s, not the mean 3.33 GB/s. In a failure design, average throughput is not the capacity requirement.

Suppose admitted ingress to that region is 8 GB/s but processing capacity is 5 GB/s. Backlog grows at 3 GB/s; a ten-minute burst creates 1.8 TB of backlog before replication. A new event at the back of a FIFO queue of that size can wait about six minutes at 5 GB/s even if no more events arrive. That fails a 60-second detection objective. A durable stream is a finite shock absorber, not a substitute for controlling admission and latency.

Set a detection latency budget, for example: collection 10 s, transport and queueing 10 s, evaluation window 25 s, correlation and notification 15 s. These are illustrative allocation targets; end-to-end p95 must be measured directly because adding component p95s does not generally yield end-to-end p95.

## 2.3 Regional data plane and global intelligence

```mermaid
flowchart TD
    S["Service SDKs, exporters and node agents"] --> C["Local collectors: batch, aggregate, bound buffers"]
    P["Independent probes and change events"] --> I
    C --> I["Regional ingestion: authenticate, classify, quota"]
    I -->|"Critical health and events"| H["Reserved critical durable stream"]
    I -->|"Sampled diagnostic events"| L["Best-effort diagnostic stream"]
    I -->|"Reject or shed"| X["Drop counters and freshness tracking"]
    H --> E["Stateful windowed SLO evaluator"]
    L --> D["Diagnostic enrichment and processing"]
    H --> R["Bounded raw retention"]
    L --> R
    D --> T["Evidence index and rollups"]
    E --> N["Local incident manager and paging"]
    X --> E
    N --> G["Global correlation: summaries and evidence refs"]
    T -.-> G
    E --> M["Independent pipeline-health monitor"]
```

Regional ingestion avoids a long-distance network hop for every record. Within a region, deploy multiple fault-isolated cells and reserve critical resources at collectors, gateways, brokers, stream processors and notification paths. A failed broker or noisy cell should not take all regional detection down. Replicate important streams across independent availability zones where available; acknowledge only after the selected durability condition is met.

The global plane receives compact incident summaries and selective evidence references, not the entire firehose by default. It can request authorized diagnostic evidence when needed. Async forwarding means the global view can lag during a network partition, but local detection can still work. Compliance rules may prohibit cross-boundary raw telemetry, so summaries must also be checked.

## 2.4 Partitioning and horizontal scalability

A stream partition permits one ordered sequence and a unit of parallel consumption. There is no meaningful need for total ordering across all cloud telemetry. Choose keys based on the state a processor must update: e.g., service ID + region + cell + shard. Route a stable observation stream to the same partition when ordering within that stream matters.

One high-volume service may saturate a partition regardless of how many partitions exist. Split it into stable subshards by source or instance; perform partial aggregation, then merge by service/window. Histograms and counts can be merged if compatible; percentiles cannot generally be averaged. Use a stage dedicated to aggregating high-volume keys rather than forcing the original events through a single consumer.

```mermaid
flowchart LR
    A["Service X sources"] --> P1["Shard 0"]
    A --> P2["Shard 1"]
    A --> P3["Shard 2"]
    P1 --> W1["Partial counters / histogram"]
    P2 --> W2["Partial counters / histogram"]
    P3 --> W3["Partial counters / histogram"]
    W1 --> M["Merge service + region + window"]
    W2 --> M
    W3 --> M
    M --> H["SLO evaluation"]
```

If a benchmarked partition sustains 5 MB/s for the actual workload, 3.33 GB/s needs about 667 active partitions at that rate, before headroom. At 70% target utilization, about 953 are needed (3,333 / 3.5, rounded up). This arithmetic is illustrative; broker and consumer constraints, batching, skew, replication, partition management costs, and failure scenarios determine the final count. Autoscaling consumers cannot increase parallelism once all partitions are assigned, and autoscaling takes time.

Stateful processors need checkpoints and a controlled reassignment mechanism. Ownership epochs or the processing framework's partition assignment prevent stale writers to a sink that enforces them. Replay uncommitted events when a worker fails.

## 2.5 Survive overload: backpressure versus load shedding

**Backpressure** tells a producer or upstream stage that a downstream stage cannot keep up, so it slows or buffers. **Load shedding** deliberately rejects or reduces lower-value work when finite capacity is exhausted. Both are necessary for predictable overload behavior.

A service must not become customer-unavailable because exporting debug logs blocks its request path. Use bounded asynchronous exporter buffers, aggregation and explicit overflow policies. A collector may back off on temporary throttling with jitter, but retries must be budgeted; unbounded retries cause amplification.

| Condition | Response |
| --- | --- |
| Increasing critical queue age or consumer lag | Scale if feasible, reserve workers, throttle lower-priority admissions early. |
| Large debug log burst | Sample duplicate messages, preserve error examples and counts, drop debug traffic according to policy. |
| Tenant exceeds quota | Reject or throttle at the earliest ingress stage; do not let it occupy shared buffers. |
| Disk or memory near limit | Enforce bounded retention and queue size; signal degraded coverage. |
| Critical traffic also exceeds capacity | Aggregate essential counters, apply fair priority admission, notify operators of blind spots; never claim an unconditional latency or loss guarantee. |

Keep critical and diagnostic lanes physically or resource-isolated where needed. A priority label on records behind millions of debug records in a FIFO partition does not preserve latency. Similarly, separate topics sharing a fully saturated disk do not provide meaningful isolation. Reserve CPU, network, disk I/O, processing concurrency and notification capacity in the critical path.

When a gateway returns overload, distinguish retryable from permanent rejection and provide a bounded retry policy. Avoid synchronized retry storms.

## 2.6 Multi-tenant protection through hierarchical quotas

The analogous Kubernetes problem is protecting shared control-plane resources from a noisy project while preserving service for other projects.

For telemetry, define budgets such as platform/region → organization → service → priority class. Authenticate the source and derive identity and authorized priority from a trusted service catalog, not a self-declared critical flag. Account for bytes, events, expensive parsing, active series/cardinality, queue memory and downstream cost; a count-only quota is insufficient.

```mermaid
flowchart TD
    R["Region budget"] --> A["Organization A budget"]
    R --> B["Organization B budget"]
    A --> S1["Service A1"]
    A --> S2["Service A2"]
    B --> S3["Service B1"]
    S1 --> H["Critical reserve"]
    S1 --> L["Diagnostic cap"]
    H --> QH["Bounded critical queue"]
    L --> QL["Bounded diagnostic queue"]
```

A token bucket limits a rate while permitting a bounded burst. Admission must account for all applicable levels together (e.g., atomic local reservation or validated token leases with refund/expiry semantics); otherwise rejection at a parent can leak child tokens. Partition regional budgets among ingress replicas or allocate bounded token leases so that every request is not dependent on a global quota RPC. Leases limit overshoot; configure their size, expiration, failover behavior and reconciliation. Unused reserve may be borrowed only if it can be reclaimed promptly without starving critical traffic.

Quota admission alone does not guarantee fair processing. Use per-tenant bounded queues and a weighted-fair or deficit-round-robin scheduler, with per-tenant concurrency and storage limits. Protect small tenants' minimum share during a storm, while allowing idle capacity to be shared.

## 2.7 Time, delivery semantics, and duplicates

Distinguish event time (when a source observed a condition), ingestion time, and processing time. Network delay and replay can deliver events out of order. Maintain bounded event-time windows and a watermark indicating progress, with explicit late-data policy. Do not wait forever for a silent partition: mark it idle or missing using a bounded policy, and expose completeness limitations. Produce provisional results quickly, then revise them if late evidence arrives; keep an audit trail of incident updates.

A practical default for durable admitted events is at-least-once delivery. If a broker accepts a record but the acknowledgment is lost, a producer may retry the same event. If a worker writes a sink then crashes before committing the offset, another worker may process the event again.

Use an envelope such as:

```json
{
  "schema_version": 1,
  "event_id": "producer-epoch:sequence",
  "service_id": "billing",
  "region": "region-a",
  "cell": "cell-1",
  "source_id": "instance-42",
  "event_time": "2026-01-01T10:00:00Z",
  "signal_type": "request_error_count",
  "priority_class": "health"
}
```

The real key namespace must include source identity (or another globally unique namespace) as well as epoch and sequence; preserve it across retries. Generate IDs before enqueue. Avoid trusting arbitrary client IDs for dedup across tenants. Dedup in a bounded retention window using producer identity and event ID; choose retention to cover realistic retry/replay delays and handle older replays separately. Use versioned/upserted aggregates and stable alert identities rather than appending a new incident for every retry. Checkpoint offsets and state consistently where possible. Exactly-once processing within a transactional stream boundary does not guarantee exactly-once external notifications or remediation; those require sink idempotency or explicit reconciliation.

Best-effort sampled/rejected data has different guarantees from admitted durable records. Document them separately, and never describe dropped source data as at-least-once delivered.

## 2.8 Missing telemetry is not healthy telemetry

If a service usually reports 1,000 requests/s and zero errors, then disappears from the stream, zero received error records does not imply zero errors. The exporter, network, or monitoring platform may have failed.

Track last-seen timestamps per expected source or service scope; heartbeat intervals, synthetic probes through a separate path, expected traffic, queue age, dropped-record counts and collection coverage. A source may have a legitimate zero-traffic window, so measure coverage independently of request counts.

| State | Evidence | Operational meaning |
| --- | --- | --- |
| Healthy | Fresh, sufficient valid observations meet SLO | No detected violation for this scope/window. |
| Degraded | Fresh observations violate threshold | Open/update incident. |
| Unknown | Evidence stale or critically incomplete | Investigate monitoring or service connectivity; do not close incidents automatically. |

An independent probe might confirm degradation while telemetry is unknown; record signal-level unknown and observed customer health separately. Track freshness of the monitoring platform using an independent path to page operators even when the primary pipeline fails. Use explicit coverage and confidence when computing global service health. Do not replace missing numerator/denominator samples with zeros.

## 2.9 Worked failure scenario

A storage outage in Region A creates a 10x global telemetry storm. The affected region emits 40% of peak volume while the global network link is down.

1. Collectors aggregate repeated timeout logs and preserve error counters, histograms, critical change events and heartbeat/probe signals; exporters never block customer requests indefinitely.
2. Regional gateways enforce service and organizational budgets; expensive diagnostics use a separate admission pool. Lower-priority records are sampled or rejected before saturating the durable critical stream.
3. Reserved critical processors continue evaluating fresh SLO windows. Region A pages its storage and affected service owners; independent healthy regions continue operating. Affected-service incidents retain local IDs.
4. Global correlation is unavailable. Local incident processing and pre-authorized, valid-policy regional recovery continue without it. Incident summaries are buffered in a bounded durable outbox, retried asynchronously, and regenerated from authoritative incident state if retention is exceeded.
5. On reconnect, global correlation consumes summaries with stable identities, revisions and event times; duplicate or stale revisions cannot overwrite newer state. Global merges remain revisable.
6. If critical signals exceed even the reserved capacity, surface the degraded observation state immediately, maintain the fairest available critical sampling and independent probes, and escalate. No architecture can detect a service failure reliably when every independent observation path is unavailable.

Test this with skewed load, failed brokers/AZs, an unavailable global plane, a noisy tenant, clock skew, slow sinks, repeated events and silence from a producer. Measure per-class drops, queue age and detection latency, not only total throughput.

## 2.10 Principal-level model answer

> I would keep ingress and real-time detection regional, with fault-isolated cells, and send compact incident summaries to a global correlation plane. At 100 million 1 KB events per second, raw peak bandwidth is 100 GB/s globally, so capacity must be estimated from regional skew and per-stage benchmarks, not the average.
>
> Because outages generate the greatest load exactly when detection is needed, I would design reserved critical lanes with bounded queues and fair tenant admission. We prioritize SLO samples, probes and change events over verbose logs, applying aggregation, budgeted retries and diagnostic sampling before shared resources saturate. Autoscaling helps sustained load but cannot be the sole protection.
>
> I would partition by service, region and stable subshards; use partial aggregation for hot keys; and use at-least-once durable streams with event IDs, bounded deduplication, checkpointing and idempotent sinks. We track event time and freshness so delayed or missing telemetry produces explicit uncertainty rather than false green health.
>
> I would validate the critical path using incident replay and failure injection, including a regional partition and 10x skewed traffic. The SLO is critical detection under a specified admitted workload and signal availability, not unconditional real-time delivery for all debug telemetry.

### Review exercises

- If critical signals consume 5% of normal bytes but 30% of peak bytes, what capacity must the reserved lane actually support?
- How do local leased quota tokens bound overshoot when an ingestion replica dies?
- How do you revise an incident when a delayed deployment event changes the diagnosis?
- Which metrics reveal an overloaded pipeline before customer-impact signals become stale?
- How would you test that an overloaded diagnostic lane cannot degrade critical notification latency?

The planned Go lab below provides an implementation exercise; this chapter is an architectural lesson, not a completed runnable lab.


**Go lab (planned):** A bounded telemetry ingestion pipeline with batching, per-tenant quotas, queue limits and explicit overload behavior. Test burst traffic, slow consumers and tenant fairness.

**Principal-level question:** A widespread outage increases telemetry volume tenfold. How would you preserve critical signals and enforce fairness without hiding customer-impacting failures?
