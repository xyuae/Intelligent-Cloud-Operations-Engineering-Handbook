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


## 1.1 Start with the customer, not the infrastructure

Imagine a cloud storage API running on 100 healthy servers. Every process is alive, CPU utilization is 30%, and Kubernetes reports all Pods as Ready. However, a shared database is slow and 25% of customer requests time out.

Is the service healthy? From the customer's perspective, no. Infrastructure health is useful diagnostic information, but it is not a substitute for customer-facing service health.

An intelligent cloud operations platform must answer three different questions:

1. **What is happening?** Are customers experiencing errors, excessive latency, stale data, or failed workflows?
2. **Why might it be happening?** Which dependency, deployment, resource bottleneck or configuration change is consistent with the evidence?
3. **What can safely improve it?** Which operational action is authorized, and how do we verify that it actually restores customer health?

This chapter focuses on the first question and the evidence needed for the second. [Chapter 3](03-incident-detection-and-correlation.md) develops incident correlation, and [Chapter 4](04-intelligent-root-cause-analysis.md) develops diagnostic reasoning.

```mermaid
flowchart TD
    U["Customer request"] --> A["API gateway"]
    A --> S["Service"]
    S --> D["Storage dependency"]
    A --> B["Customer-facing SLIs"]
    S --> C["Application metrics, logs and traces"]
    D --> E["Dependency metrics and events"]
    B --> H["Evaluate customer health"]
    C --> I["Collect diagnostic evidence"]
    E --> I
    H --> J["Detect impact"]
    I --> K["Investigate possible causes"]
    J --> L["Incident response"]
    K --> L
```

**Key distinction:** An SLO violation can tell us that a service is failing its objective. It does not by itself tell us which component is responsible. Conversely, a component may fail without affecting customers when redundancy is working.

## 1.2 Monitoring, observability and operational intelligence

Monitoring evaluates known conditions: for example, checking whether an API's error rate exceeds a threshold. Observability, in the engineering sense used here, is the ability to infer relevant internal behavior from external observations. It helps investigate questions that were not anticipated when dashboards were created. Having large amounts of telemetry does not automatically make a system observable.

Operational intelligence adds another layer: evaluate service objectives, interpret evidence across services and time, and help humans or authorized automation make better decisions.

| Layer | Example question | Output |
| --- | --- | --- |
| Instrumentation | How many requests failed? | Raw observations |
| Monitoring | Is the five-minute error rate elevated? | Condition or alert |
| Observability | Why are requests failing only in one region after a rollout? | Evidence and diagnostic queries |
| Incident intelligence | Are these 200 alerts symptoms of the same dependency failure? | Incident hypothesis and supporting evidence |
| Recovery orchestration | Which action is safe and did it work? | Authorized action, audit record, verified result |

### 1.2.1 The four complementary signal types

| Signal | Structure | Best use | Cost and limitations |
| --- | --- | --- | --- |
| Metrics | Numeric time series | Dashboards, SLO evaluation, aggregate detection | Label cardinality and collection frequency drive cost; limited per-request context |
| Logs | Timestamped free-form or structured records | Detailed errors, local execution context, forensic investigation | Volume, retention, sensitive data, expensive searches |
| Traces | Related spans across distributed requests | Latency breakdown and dependency paths | Sampling bias, incomplete propagation, storage and query cost |
| Structured events | Discrete typed changes or observations | Deployments, configuration changes, resource transitions, incidents | Missing/duplicate events and inconsistent identities can mislead correlation |

A single failed request might create all four kinds of observations:

- **Metric:** increment the failed-request counter.
- **Log:** record the error category and request correlation ID.
- **Trace:** show the storage RPC taking 900 ms before timing out.
- **Event:** record that a new storage configuration was deployed shortly before the failure.

The metric establishes aggregate impact. The log explains an individual failure. The trace identifies where time was spent. The change event supplies a plausible hypothesis, not proof of causation.

### 1.2.2 Metric types and the questions they answer

| Type | Example | How to interpret |
| --- | --- | --- |
| Counter | Total requests, total errors | Calculate change or rate over a window; handle resets when a process restarts |
| Gauge | Queue depth, current connections, memory bytes | Snapshot of a value that can rise or fall |
| Histogram | Request latency bucket counts | Count observations within latency ranges, calculate threshold compliance, estimate percentiles |
| Summary/quantile | Reported local p99 | Useful locally; generally cannot combine precomputed per-instance percentiles by averaging |

To compute regional error rate, aggregate the changes in failed-request counters and total-request counters before dividing. Averaging individual instance error-rate percentages incorrectly gives equal weight to busy and idle instances.

Similarly, averaging p99 values from ten instances does not produce the p99 of all requests. Use compatible histogram buckets or a suitable mergeable distribution representation and then estimate the regional quantile. Ensure instrumentation covers a consistent population and that each observation is counted once at the intended SLI boundary.

### 1.2.3 Instrumentation contracts

A useful observation identifies its service, region, cell, signal type, observation time, source, units and relevant version. Propagate trace context across requests where appropriate. Keep customer-identifying information out of unrestricted metric labels and redact sensitive data before collection or storage.

Use bounded dimensions for metric series. A request-ID label on a counter can create one series per request; request IDs are better suited to controlled logs or traces. Instrumentation overhead must also be bounded so a telemetry failure cannot exhaust the service itself.

See [Chapter 2](02-large-scale-telemetry-platforms.md) for collection pipelines, partitioning, overload, and event delivery.

## 1.3 SLI, SLO, SLA and error budget

These concepts separate measurement, engineering intent, external commitments and the amount of failure a service can tolerate.

| Term | Meaning | Example |
| --- | --- | --- |
| SLI (Service Level Indicator) | Quantitative measure of delivered service | Successful eligible requests divided by eligible requests |
| SLO (Service Level Objective) | Target for an SLI over a defined evaluation period | At least 99.9% successful eligible requests over a rolling 30 days |
| SLA (Service Level Agreement) | External contractual service commitment with specified terms | A published availability commitment with defined exclusions and potential service credits |
| Error budget | Amount of non-compliance permitted by the SLO | 0.1% bad eligible requests for a 99.9% request-availability objective |

An internal SLO may be more demanding than the external SLA so engineers can act before contractual commitments are threatened. Actual SLA calculations and exclusions depend on the agreement; an SLA is not automatically equivalent to the internal SLO.

### 1.3.1 Availability is a ratio of meaningful outcomes

For a request-driven service:

```text
Availability SLI = good eligible requests / all eligible requests
Bad-event fraction = bad eligible requests / all eligible requests
```

Define "eligible" and "good" before collecting data. For an API, a successful response might require a correct result before a deadline. An HTTP 200 carrying an application-level error is not necessarily good. Invalid requests may be excluded if that matches the user-facing objective; quota rejection, authentication errors, cancellations and timeouts must be classified explicitly rather than assigning all 4xx responses to the same category.

Measure at the customer-facing boundary when possible. One user request that triggers three backend attempts is one user-facing request, not necessarily three failed requests. Track backend retries separately for diagnosis. Requests that time out upstream before reaching the service must not disappear from the customer-facing SLI.

Availability can also be measured by successful synthetic probe intervals or good service-minutes, if appropriate. Request-based and time-based measures answer different questions and cannot be freely converted.

### 1.3.2 Choose SLIs based on what customers need

| Workload | Candidate SLI | Important consideration |
| --- | --- | --- |
| Interactive API | Correct response within deadline; request success ratio | Measure at the caller-facing boundary |
| Batch job platform | Fraction of accepted jobs completed by the deadline | Include delayed and stuck jobs; define canceled-job eligibility |
| Streaming pipeline | Fraction of records delivered within freshness objective | Track end-to-end delay and missing records |
| Data service | Read correctness and freshness | HTTP success alone may conceal stale data |
| Kubernetes control plane | Fraction of eligible API requests meeting success/latency targets; provisioning completion | Separate API responsiveness from asynchronous operation completion |

One service may have separate availability, latency, correctness and freshness SLOs. Keep the objectives understandable and tied to user experience. A fast incorrect response is not a success just because latency is good.

### 1.3.3 Worked error-budget example

Assume a service has a request-based availability SLO of 99.9% over a rolling 30-day window. It receives 1,000,000 eligible requests within the window, of which 920 fail.

```text
Allowed bad fraction = 1 - 0.999 = 0.001
Allowed bad requests = 1,000,000 × 0.001 = 1,000
Observed availability = 999,080 / 1,000,000 = 99.908%
Budget consumed = 920 / 1,000 = 92%
Remaining budget = 80 bad requests (8% of the budget)
```

The service currently satisfies the SLO, but it has almost exhausted its reliability budget. If the next observation contains 200 additional eligible requests, all failed, the denominator becomes 1,000,200 and the bad count becomes 1,120. Before any older observations expire, availability falls to about 99.888%, violating the objective.

A rolling window changes as old requests age out and new ones arrive, so 80 remaining bad requests is a snapshot at the current denominator, not a fixed allowance for future traffic.

For a **time-based** 99.9% availability objective evaluated over 30 days, 0.1% of 43,200 minutes equals 43.2 permitted unavailable minutes. That is not the same as 1,000 failed requests; request volume and impact vary over time.

Organizations use error budgets to make informed reliability-versus-feature-delivery decisions. Budget exhaustion can trigger increased reliability work, restrictions on risky releases, or explicit risk acceptance according to the agreed policy. Avoid a central policy that blindly freezes every emergency security fix or essential mitigation.

## 1.4 Golden signals: from symptom to diagnostic evidence

The four golden signals provide a useful starting point for a request-serving system.

| Signal | Question | Example | Interpretation |
| --- | --- | --- | --- |
| Latency | How long do operations take? | p50, p95, p99, fraction within deadline | Customer symptom when measured end-to-end |
| Traffic | How much work is offered and completed? | Requests/s, jobs/s, bytes/s | Context for rates; demand and completed throughput may differ |
| Errors | How much work fails or produces incorrect results? | Bad-request fraction, timeouts | Direct customer symptom at the correct boundary |
| Saturation | How close is a resource to its effective limit? | Queue age, DB connections, CPU throttling, I/O pressure | Leading indicator and potential diagnostic evidence |

CPU utilization of 30% does not imply a service has spare capacity: it could be blocked on the database, rate-limited by a downstream API, or exhausted on a bounded worker pool. Saturation can appear in a dependency or a narrower resource domain such as a shard.

### 1.4.1 Worked latency example

An API processes 10,000 eligible requests in five minutes. Of these, 9,600 receive their correct result within 200 ms; 350 succeed but take longer, and 50 fail.

- Request success SLI: 9,950 / 10,000 = 99.5%.
- Correct result within 200 ms: 9,600 / 10,000 = 96%.
- If the latter objective is 99%, the observed bad-event fraction is 4%, versus an allowed 1%.

This is a short observation window, not proof that a rolling 30-day SLO has been violated. A latency SLI based only on successful requests would have a different denominator and must be defined as a separate metric. Record success and failure latency separately as well: fast failures can make overall latency look better while the service is degrading.

### 1.4.2 Leading versus lagging indicators

A leading indicator often changes before customer impact: rising queue age, falling spare capacity, increasing storage latency or a rapidly depleting connection pool. A lagging indicator measures impact that has already occurred: failed requests or failed job deadlines.

A useful platform combines both. Page on an actionable customer-impact condition or a well-validated imminent threat. Use diagnostic indicators to support investigation and mitigation before an SLO is breached. Avoid paging on every infrastructure threshold independently.

## 1.5 Alert on error-budget burn rate

Checking whether a 30-day SLO is currently violated is too slow for paging; checking only a one-minute error percentage can be noisy. Burn rate expresses current bad-event fraction relative to the allowed bad fraction.

```text
Burn rate = observed bad-event fraction / allowed bad-event fraction
```

For a 99.9% request-availability SLO:

| Recent bad-event fraction | Burn rate | Interpretation |
| --- | ---: | --- |
| 0.01% | 0.1× | Below the budget's allowed fraction |
| 0.1% | 1× | Burning at the allowed fraction |
| 0.5% | 5× | Five times the permitted fraction |
| 2% | 20× | Rapid degradation |

Under constant request volume and a sustained bad-event fraction, a 20× burn would consume a full 30-day budget in 30 / 20 = 1.5 days if starting from a full budget. Real request rates, the remaining budget, and the rolling window affect the actual time.

### 1.5.1 Why use two evaluation windows?

A one-hour window helps distinguish sustained degradation from an isolated spike. A short five-minute window helps confirm that it is still happening and lets the alert clear after recovery. An illustrative fast-burn rule pages when **both** the one-hour and five-minute burn rates exceed 14.4×. With constant traffic, sustaining 14.4× burn for one hour consumes 14.4 / (30 × 24) = 2% of a 30-day budget. A slower-burn rule might use 6× over six hours and 30 minutes (about 5% of the budget over six hours at constant traffic).

These thresholds are examples, not universal defaults. Choose alert windows and thresholds based on the SLO period, impact tolerance, request volume, staffing and measured false alerts. Add coverage checks and population-aware low-traffic handling; a single failed request out of one request has a mathematically high burn rate but may warrant different treatment from a major high-throughput outage.

```mermaid
flowchart TD
    M["Eligible and bad request counts"] --> L["Long-window burn rate"]
    M --> S["Short-window burn rate"]
    F["Freshness and coverage"] --> V{"Evidence sufficient?"}
    L --> V
    S --> V
    V -->|"No"| U["Unknown or monitoring degraded"]
    V -->|"Yes"| B{"Both exceed threshold?"}
    B -->|"Yes"| P["Create or update actionable alert"]
    B -->|"No"| N["Continue evaluating"]
```

Illustrative implementation logic:

```text
if evidence_insufficient:
    report insufficient observation; evaluate independent probes
else if burn_rate(long_window) > threshold and
        burn_rate(short_window) > threshold:
    create_or_update_alert(slo_id, scope, policy_id)
else:
    continue evaluation
```

In a real system, define alert state transitions, identity, recovery windows, notification suppression and escalation. Chapter 3 covers the incident layer that groups related alerts without treating all of them as identical.

## 1.6 Why health must be scoped: avoid the global-average trap

Cloud services operate across regions, cells, tenants, APIs and rollout versions. A global number provides a useful overview but is insufficient for finding partial outages.

Suppose a service serves 1,000,000 requests:

| Region | Eligible requests | Failed requests | Availability |
| --- | ---: | ---: | ---: |
| A | 999,000 | 0 | 100% |
| B | 1,000 | 1,000 | 0% |
| Global | 1,000,000 | 1,000 | 99.9% |

The global request-weighted availability meets a 99.9% target exactly, although Region B is completely unavailable. At the same time, an unweighted mean of regional availabilities would be 50%, which misrepresents the global request-level success ratio.

Both facts matter: the global objective reflects aggregate requests, while a scoped incident shows that a particular population has lost service entirely. Establish region/cell or critical-customer objectives where business requirements warrant them, and report localized impact separately.

| Dimension | Diagnostic question |
| --- | --- |
| Service / API | Is one product or endpoint failing? |
| Region / zone / cell | Is a fault domain isolated or broadly affected? |
| Deployment version | Did failures begin in the canary or new release? |
| Dependency | Do multiple services share a potentially failing component? |
| Tenant or customer impact cohort | Are particular permitted customer populations disproportionately affected? |

Use a bounded set of common dimensions and support deeper, authorized investigation through logs or traces rather than creating a metric series for every possible label combination. Keep SLO scope, routing scope, and diagnosis scope explicit. A scope may have low or no traffic; use synthetic signals or an appropriate workload-specific objective as needed.

## 1.7 Dependencies, partial failure and causality

Imagine a request traverses a gateway, an authentication service and a storage backend. The arrows below indicate logical dependencies, not proof of causal relationships.

```mermaid
flowchart TD
    G["Gateway"] --> A["Authentication"]
    G --> B["Billing"]
    A --> D["Shared storage"]
    B --> D
    B --> Q["Payment provider"]
    D -.->|"Timeouts propagate to callers"| A
    D -.->|"Timeouts propagate to callers"| B
```

At 10:00, storage latency rises. At 10:01, authentication errors rise. At 10:02, billing starts timing out. At 10:03, gateway error rate exceeds the alert threshold.

A correlation engine can use the topology, time ordering and affected region to propose shared storage degradation. However:

- A gateway deployment may have caused excess storage load.
- Authentication and billing may be affected by two concurrent failures.
- The topology may be stale, or storage may be healthy outside one cell.
- The apparent ordering may be affected by clock skew, windowing and collector delays.

Distinguish **observed impact** from **suspected cause**. Record supporting and contradicting evidence, freshness and scope. Do not automatically restart a shared database merely because several callers fail.

### 1.7.1 Serial versus parallel dependencies

If a request needs two mandatory dependencies whose success probabilities are independent and each is 99.9%, the probability both succeed is:

```text
0.999 × 0.999 = 0.998001 = 99.8001%
```

If either of two independent alternatives suffices, each succeeds with probability 99.9%, and failover is instantaneous and reliable, their combined success probability would instead be:

```text
1 - (0.001 × 0.001) = 99.9999%
```

Those are simplified reliability calculations. Real cloud dependencies may share storage, network, identity systems, credentials, code, power, or a control plane. Failover may take time or exceed remaining capacity, and retries consume resources. Independence and reliable failover are assumptions to validate, not defaults. Measure actual customer outcomes and test shared failure modes rather than inferring production availability solely by multiplying advertised SLOs.

## 1.8 Missing telemetry is not zero errors

Imagine an exporter reports 1,000 requests/s and zero failures. It then stops reporting. Are there now zero errors?

No. The service might be healthy, unreachable, overloaded, or experiencing a failure that prevents it from exporting metrics. A monitoring platform must explicitly represent uncertainty.

| Evidence state | Example | What to report |
| --- | --- | --- |
| Healthy | Fresh, sufficiently complete evidence meets the defined objective | Healthy for that scope and window |
| Degraded | Fresh evidence indicates a violation | Degraded, with impact evidence |
| Unknown | Missing/stale data or insufficient coverage | Health not established; investigate collection or connectivity |

A separate independent synthetic probe could show customer failure while the service's metric stream is missing. Report confirmed observed degradation alongside incomplete telemetry; do not silently replace it with unknown. Similarly, a heartbeat confirms a reporting path is alive, not that the customer workflow is correct.

```mermaid
flowchart TD
    T["Service telemetry"] --> V["Freshness and coverage check"]
    P["Independent synthetic probes"] --> V
    C["Expected sources and collection status"] --> V
    V --> E{"Reliable evidence of degradation?"}
    E -->|"Yes"| D["Degraded; include coverage"]
    E -->|"No"| F{"Sufficient fresh positive evidence?"}
    F -->|"Yes"| H["Healthy for evaluated scope"]
    F -->|"No"| U["Unknown; investigate telemetry gap"]
```

Track event time versus arrival time, last-seen heartbeats, expected reporting sources, sample coverage, observed request counts and dropped-event information. Clock uncertainty and late events can change the evaluated result. Distinguish a valid zero-traffic period from a broken collector; do not turn an absent or zero denominator into 100% availability.

An independently observed health signal can be valuable even when the main telemetry pipeline is unavailable. Independence means avoiding relevant common dependencies, not merely using a different process.

## 1.9 Shared health reporting contract for thousands of services

If every service publishes a different metric named "health", global operations cannot compare states consistently. If the platform imposes one CPU or HTTP threshold on every workload, it misrepresents job schedulers, streaming systems and storage services.

A principled contract standardizes **semantics and metadata**, while service owners define objectives appropriate to their product.

| Shared platform owns | Service team owns |
| --- | --- |
| Versioned schema, identity and allowed scope | Meaningful customer journeys and eligible events |
| Collection, evaluation framework and freshness semantics | SLI instrumentation and workload-specific thresholds |
| Access, retention, cardinality and tenant quotas | Dependency metadata, ownership and runbooks |
| Incident interfaces, routing and auditability | Validating impact and authorized remediation |

An example health evaluation record (illustrative schema, not a production API):

```json
{
  "schema_version": 1,
  "service_id": "checkout-api",
  "owner_id": "checkout-operations",
  "region": "region-a",
  "cell": "cell-3",
  "slo_id": "request-availability",
  "slo_version": 3,
  "evaluation_window_seconds": 300,
  "window_end": "2026-01-01T10:05:00Z",
  "target": 0.999,
  "observed_sli": 0.98,
  "eligible_requests": 10000,
  "bad_requests": 200,
  "burn_rate": 20,
  "health_state": "degraded",
  "coverage_state": "sufficient",
  "evaluated_at": "2026-01-01T10:05:08Z",
  "evidence_ref": "evidence:checkout-api:region-a:cell-3:1005"
}
```

This example has a five-minute bad-event fraction of 2%, so its burn rate is 20× for the 99.9% target. The short-window result does not itself establish violation of the full SLO period. The production record should additionally specify the SLO period, source/coverage semantics, policy version, revisions for late evidence and authorization of evidence references. For unknown health, use an explicit unknown state and nullable observations rather than inventing numeric values. Do not use service-supplied ownership or criticality claims without verification against authoritative metadata.

A regional evaluator materializes per-scope health from telemetry; a global intelligence plane combines health summaries with topology and change records asynchronously. The global projection may be stale, so expose when each scope was last evaluated and do not block local paging on global availability. See [Chapter 9](09-end-to-end-intelligent-cloud-operations-system-design.md) for the federated architecture.

## 1.10 Worked end-to-end case: managed Kubernetes control plane

A managed Kubernetes service operates several cells in each region. In one cell, the API server's p99 latency rises, then customer requests time out. The number of Ready control-plane processes is unchanged.

| Observation | What it tells us |
| --- | --- |
| Customer-facing request SLI deteriorates in one cell | Confirmed scoped impact |
| API server inflight requests and queue age grow | Possible concurrency/saturation bottleneck |
| CPU utilization remains low | CPU may not be limiting; blocked I/O, locks or downstream dependencies remain possible |
| Database write latency increases | Evidence for a storage or contention hypothesis, not definitive cause |
| A recent rollout affects only that cell | Additional deployment hypothesis; investigate differences |
| Some metric exporters stop reporting | Observation coverage is incomplete |

A useful investigation sequence:

1. Validate the customer-facing SLI, affected APIs and regional/cell scope with independent probes if possible.
2. Check recent change events, concurrency limits, queue age, database latency and error categories. Compare the affected cell against unaffected peers with similar traffic.
3. Retrieve representative traces and logs, inspect waiting versus active processing time, and investigate contention and retry amplification.
4. Construct competing hypotheses, identify evidence that would distinguish them, and involve the relevant owners.
5. Preserve evidence and apply only an approved, scoped mitigation. Verify customer success and latency, queue drainage and coverage before declaring recovery.

The SLO answers whether customers are served reliably. Saturation and dependency observations guide diagnosis. Neither a falling error count after a telemetry interruption nor the completion of a rollback by itself demonstrates recovery.

## 1.11 Common pitfalls and review exercises

### Pitfalls

- Treating infrastructure liveness as customer health.
- Reporting percentages without eligible-event definitions, population, window and coverage.
- Averaging regional percentages or per-instance percentiles.
- Reporting only global aggregates while a smaller region is completely unavailable.
- Measuring backend attempts as though they were customer requests.
- Treating an SLO target as an instantaneous threshold for every short window.
- Confusing request-based availability with time-based uptime.
- Interpreting correlation or deployment timing as proven causality.
- Treating missing telemetry as zero failures, or automatically resolving an alert on missing data.
- Enforcing identical SLIs on workloads with different success semantics.

### Exercises (try before reading the answers)

1. A 99.95% request-based availability objective covers 2 million eligible requests in its window. There are 750 bad requests. How much error budget has been consumed?
2. A service observes a 1% recent bad-event fraction. Its SLO is 99.9%. What is its burn rate? Does that alone prove the rolling SLO is violated?
3. Region A has 99,000 good requests out of 100,000. Region B has 9,000 good requests out of 10,000. What is the global request-weighted SLI? Why also report each region?
4. All Pods are Ready and request traffic is normal, but end-to-end p99 doubles. Which observations would help differentiate CPU throttling, a downstream bottleneck, and a slow deployment?
5. A collector stops reporting during a deployment, but independent probes succeed in three of four cells. How would you represent health and coverage for the four cells?
6. How would you introduce the shared health contract to fifty teams using incompatible monitoring tools without requiring an immediate migration?

<details>
<summary>Answers and discussion</summary>

1. Allowed bad fraction = 0.0005. Allowed bad requests = 1,000. Budget consumed = 750/1,000 = 75%; remaining 250 at this denominator.
2. Burn rate = 0.01/0.001 = 10×. It describes recent budget consumption, not necessarily compliance over the full rolling window.
3. Global = 108,000/110,000 = 98.1818%. Region A = 99%, Region B = 90%. Scoped objectives and impact visibility prevent the larger region from hiding the smaller region's degradation.
4. Compare latency histograms and trace stages, CPU throttling/time and queue age, dependency RPC latency and saturation, deployment versions, and matched healthy cells. CPU averages alone are insufficient.
5. Show the three successfully probed scopes as having positive probe evidence, with missing metric coverage. Only report healthy if the probes supply sufficient evidence for the intended objective; the unobserved cell is unknown unless other evidence establishes its state. Do not infer global health from the three observed cells.
6. Agree on minimal versioned identity, scope, SLI semantics, freshness/coverage and ownership. Build adapters, pilot with representative services in shadow mode, demonstrate value and correctness, then migrate incrementally with compatibility tests and clear responsibilities. Preserve service-specific SLOs.

</details>

## 1.12 Principal-level interview discussion

**Question:** How would you design a common service health model for thousands of independently owned cloud services?

**Example answer:**

> I would start from customer journeys and define what constitutes a successful outcome for each workload. For a request-serving API that could be correctness, success and latency; for an asynchronous platform it may be completion by a deadline and freshness. I would not use infrastructure readiness as the customer health objective.
>
> I would standardize service identity, scope, SLI numerator and denominator semantics, evaluation window, SLO and policy versions, observation freshness, coverage and ownership. Service owners would define and validate their own SLOs. We would establish common interfaces and adapters rather than requiring every service to emit identical internal metrics.
>
> Regional evaluators would compute customer-impact signals locally and publish freshness-aware health summaries to a global intelligence plane. We would track scoped objectives and burn rates so aggregate health cannot hide a failed region. Missing evidence would produce explicit uncertainty, and independent probes would help distinguish a monitoring failure from a service failure.
>
> For adoption, I would select representative service teams, replay real incidents to test detection quality, shadow-evaluate health without changing paging, and measure detection delay, missed incidents, false alerts and integration cost. We would then broaden adoption with versioned contracts and clear ownership. Our goal is actionable customer health, not the number of metrics collected.

**Follow-up challenges:**

- What happens if two teams report different availability values for the same dependency?
- How can you support an availability SLO for a service with very low request volume?
- How do you aggregate SLOs across regions without masking localized outages?
- What happens if the observability platform itself is degraded?
- How do you avoid false alerts when a metric is delayed or a counter resets?
- How would you prove that the shared platform reduces customer impact rather than merely reducing alert counts?

## Summary

- Customer impact, diagnostic evidence and remediation authority are distinct concepts.
- Metrics detect patterns; logs, traces and change events provide complementary evidence.
- An SLI measures delivered service; an SLO defines a target and an error budget; burn rate indicates how quickly the budget is being consumed.
- Health is scoped, freshness-aware and explicit about incomplete observations.
- A shared platform standardizes contracts and safety-relevant semantics while preserving service-owner responsibility for workload-specific objectives.

Next: [Chapter 2 — Large-Scale Telemetry Platforms](02-large-scale-telemetry-platforms.md) explains how to deliver these signals reliably under extreme load; [Chapter 3](03-incident-detection-and-correlation.md) explains how to turn scoped health observations into actionable incidents.

**Exercise:** Model health for a service whose request latency increases because its storage dependency is degraded. Distinguish customer impact from suspected cause, and explicitly represent unknown health.

**Principal-level question:** How can you establish a shared health model and reporting contract across thousands of service teams without discarding meaningful service-specific indicators?
