# Chapter 7: Platform Scalability and Reliability

[Back to table of contents](../README.md)

**Objective:** Make the operations platform itself resilient and scalable.

- Regional data planes and a global coordination/control plane.
- Cell-based architecture and failure-domain isolation.
- Hierarchical quotas, multi-tenant fairness and resource protection.
- Horizontal partitioning, workload ownership and hot-key mitigation.
- Strong versus eventual consistency; coordination boundaries.
- RPO, RTO, disaster recovery and replay.
- Graceful degradation, chaos engineering, capacity and cost efficiency.

Health metadata and analytics can often tolerate bounded staleness, but conflicting remediation authorizations require a stronger coordination contract. During loss of that contract, fail closed for unsafe new actions and preserve local detection, operator access and authorized local safeguards.

**Principal-level question:** During a regional outage, the global operations platform becomes unreachable. What remains available locally, what must pause, and how do you reconcile after connectivity returns?
