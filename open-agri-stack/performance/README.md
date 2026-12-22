---
description: What an install serves, and how to size it.
---

# Performance and Capacity

How many partner queries an [OpenAgriStack](../README.md) install serves, what limits it, and how to size each service. The figures come from the [load test of December 2026](load-test-2026-12.md), with the `loan-profile` use case (3 registries, 4 registry calls per query). A use case that calls more or fewer registries loads them differently: test your main use cases the same way before sizing ([re-running the test](load-test-2026-12.md#re-running)).

## What an install serves

| Setup | Queries/s | p95 latency at that rate | What limits it |
| --- | --- | --- | --- |
| 1 pod of each (as installed) | about 10 | 1.5 s | The Composite's CPU limit (1 CPU) |
| **2 Composite pods, the rest sized to keep up** (recommended) | **about 16–17** | 1.9–2.9 s | The Composite's 2 pods |

The recommended setup was measured with 2 Composite pods, 2 pods of each registry's partner API, and 1 pod of each Consent Manager's partner API without a CPU limit: [configuration of each run](load-test-2026-12.md#configuration-of-each-run).

Plan on 80% of these: **13 queries a second for the recommended setup**. One query costs about 0.8 CPU-seconds across all the services it passes through. p95 is the time 95% of queries took at most ([terms](load-test-2026-12.md#terms)).

Why 16–17 and not 20: at full load a query costs the Composite about 0.12 CPU-seconds, and its 2 pods have 1 CPU each, so they top out at about 2 ÷ 0.12 ≈ 17. Requests are spread over the pods per connection, so one pod reaches its limit before the other. For 20 or more, add a third Composite pod (about 8 more queries a second) and scale the services behind it ([going beyond 2 Composite pods](#going-beyond-2-composite-pods)).

## Recommended setup: 2 Composite pods

| Service | Setting | Why |
| --- | --- | --- |
| Composite | 2 pods (Min Replicas 2), CPU limit 1 (chart default) | 16–17 queries/s; also keeps partners served through an upgrade or node drain |
| Exchange Consent Manager partner API | 2 pods | Needs about 1.1 CPU at 16 queries/s |
| Each department's Consent Manager partner API | 2 pods | A department serving two registries needs about 0.85 CPU at 16 queries/s, and bursts above it |
| Crop Sown Registry partner API | 2 pods, CPU request 1500m each | 3.2 CPU at 16 queries/s |
| Farmer Registry partner API | 2 pods, CPU request 1000m each | 1.9 CPU at 16 queries/s |
| Livestock Registry partner API | 2 pods, CPU request 750m each | 1.3 CPU at 16 queries/s; the second pod is for availability |
| Audit Managers | 2 pods each, for availability | The Exchange records 6 events per query: about 100 a second at 16 queries/s, well within one pod |
| Placement | Keep the Composite pods, the Crop Sown Registry's pods and the Consent Managers' partner APIs on different nodes (pod anti-affinity or topology spread) | Busy pods sharing a node cost about a fifth of the throughput |
| Postgres | No CPU limit, or one sized to the peak (about 1 CPU for a department serving two registries) | 0.06 CPU-seconds per query |
| Nodes | About 13 CPU free across the nodes, plus headroom | 0.8 CPU-seconds per query |
| Rate limits | Edge limit at about 16 queries a second; each partner's limit at its expected peak, with the sum below the edge limit | Overload is refused at the edge instead of slowing every partner ([rate limiting](../composite/rate-limiting.md)) |

Where these are set: the Composite's replicas and limits in its chart ([Composite chart settings](../deployment/composite-chart-settings.md)); the Consent Managers' and Audit Managers' in each install's Commons Services; the registries' partner APIs in each registry's chart.

## What one pod serves

| Service | Ceiling | Plan on | Why |
| --- | --- | --- | --- |
| Composite | about 10 queries/s for 1 pod; 16–17 for 2 | 8 for 1 pod; 13 for 2 | CPU limit 1 per pod, 0.10–0.12 CPU-seconds per query |
| Exchange Consent Manager partner API | about 13 | 10 | 0.06 CPU-seconds per query |
| A department's Consent Manager partner API | about 15 (2 consent checks per query) to 40 (1) | 70% of the ceiling | 0.02–0.05 CPU-seconds per query |
| Crop Sown Registry partner API | about 11 | 8 | 3 workers; 0.19 CPU-seconds per query (called twice per `loan-profile` query) |
| Farmer Registry partner API | about 25 | 15 | 3 workers; 0.12 CPU-seconds per query |
| Livestock Registry partner API | about 35 | 20 | 3 workers; 0.08 CPU-seconds per query |
| Audit Manager | about 1,000 **events** a second ([measured](../../platform/platform-services/audit-manager/technical-architecture.md#capacity-envelope)) | 800 events | Events per query: Exchange 6 (2, plus one per registry call), each registry 1 per call to it |

The lowest ceiling in the request path sets the rate; scaling one service only helps until the next one is reached.

## Going beyond 2 Composite pods

Not measured; from the figures above:

* Each further Composite pod adds about 8 queries a second.
* Add a Crop Sown Registry pod for each further 8 queries a second, and a Farmer Registry pod for each further 15.
* Add an Exchange Consent Manager partner API pod for each further 10 queries a second, and a department's per its row above.
* Audit Managers: a pod for each 800 events a second, at least 2.
* A department's Postgres: about 0.06 CPU-seconds per query.
* Nodes: 0.8 CPU per query a second.
