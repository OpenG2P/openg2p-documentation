---
description: Load test of the Composite and the registries behind it, December 2026.
---

# Load Test, December 2026

**Date:** 11 December 2026, four runs between 00:41 and 05:55 UTC · **Build:** Composite `0.0.0-develop.86`; Farmer Registry `0.0.0-develop.462`, Crop Sown Registry `0.0.0-develop.70`, Livestock Registry `0.0.0-develop.20`; Commons Services `0.0.0-develop.419` (Consent Manager `0.0.0-develop.117`, Audit Manager `0.0.0-develop.26`)

## Summary

| Setup | Queries/s | p95 at that rate | What limits it |
| --- | --- | --- | --- |
| **1 pod of each** (as installed) | **about 10** | 1.5 s | The Composite's CPU limit (1 CPU) |
| **2 Composite pods, the rest sized to keep up** (recommended) | **about 16–17** | 1.9–2.9 s | The Composite's 2 pods (1 CPU limit each) |

"The rest sized to keep up" means: more capacity for the Consent Managers' partner APIs, 2 pods of each registry's partner API, more Audit Manager pods, and the busy pods on separate nodes ([configuration of each run](#configuration-of-each-run)). The settings are under [Recommended setup](#recommended-setup-2-composite-pods), also in [Performance and Capacity](README.md).

* **Two Composite pods serve about 16–17 full queries a second** (the `loan-profile` use case, 4 registry calls per query). Plan on 13. This is the recommended production setup.
* **The Composite is the limit only if the services behind it keep up:** the Consent Managers' partner APIs, the registries' partner APIs (the Crop Sown Registry needs 2 pods) and the Audit Managers need to be scaled with it.
* **Where the pods run matters.** With the same pods, throughput was about 13 queries a second when the busy pods were crowded on two nodes, and 16–17 when they were on separate nodes.
* **Audit needs the most pods, and a fix.** One Audit Manager pod records about 19 events a second, and a query makes 6 in the Exchange. With 1 pod each, audit events were lost above about 3 queries a second. With 8 (Exchange), 4 (dept1) and 2 (trial), every event sent under load was recorded, but the Exchange's fell up to 4–10 minutes behind, and events still queued when a pod stopped were lost ([Finding 1](#findings)).
* Across the four runs, 31,018 queries were sent; 45 failed (0.15%).

## Terms

| Term | Meaning |
| --- | --- |
| Query | One partner request to the Composite for one farmer's loan profile, answered with the data of all its sources |
| Concurrent callers | Simulated partners sending at the same time; each sends its next query as soon as the last is answered |
| Queries/s (ok) | Successful queries answered per second (throughput) |
| Latency | Time from sending a query to receiving its full answer, as the caller sees it |
| p50, p95, p99 | Percentiles of latency: p50 (the median) is the time half of the queries took at most; p95, the time 95% of queries took at most (1 in 20 took longer); p99, 1 in 100 took longer. p95 is the usual measure of what partners experience |
| Max | The slowest query in the step |
| Error | A query not answered with every source ok (HTTP 503 or 403, or a source unavailable, failed or refused) |
| CPU millicores (m) | Thousandths of a CPU core: 1000m is one full core. Averages are over the step's samples, taken every 15 s |
| CPU-seconds per query | CPU time a service spends on one query: its average CPU divided by queries per second |
| Throttled | A pod that tries to use more than its CPU limit is paused by Kubernetes until the next period. Throttling shows that a pod is capped by its limit |
| Saturation | The load beyond which more callers no longer bring more throughput, only longer waits |
| Ceiling | The most queries a second a service can serve, from its CPU per query and its CPU limit (or worker count) |

## What was tested

| | |
| --- | --- |
| Query | Use case `loan-profile`: the farmer from the Farmer Registry, then crop season summaries and crop seasons from the Crop Sown Registry and animals from the Livestock Registry (4 registry calls, the last 3 in parallel) |
| Each request | What a partner sends: a consent signed by the partner for one farmer, inside a query signed by the partner. Checked by the Exchange Consent Manager, each registry's Partner API (with its department's Partner Management and Consent Manager), and answered with the Composite's signature (verified on every 20th response: all valid) |
| Farmers | 10 sample farmers with records in all three registries, chosen at random per request |
| Topology | Exchange (Composite, Consent Manager, Partner Management, Audit Manager) in namespace `agrix`; Farmer Registry in `trial`; Crop Sown and Livestock Registries in `dept1`. Each namespace has its own Consent Manager, Partner Management, Audit Manager and Postgres. The Composite reaches the registries on their public hostnames (nginx and Istio ingress), as in production |
| Pods as installed | Composite: 1 pod, 2 workers, CPU limit 1, memory limit 512 MiB. Consent Managers' partner APIs: 1 pod each, 4 workers, CPU limit 1, memory limit 512 MiB. Registries' partner APIs: 1 pod each, 3 workers, no CPU limit (request 50m). Audit Managers: 1 pod each |
| Load | Generated by a pod in `agrix` calling the Composite's Service, so the partner-to-Composite leg skips nginx and ingress. Steps of concurrent callers, each sending its next query as soon as the last answered; 15 s warm-up, then 3 minutes (run 1) or 2.5 minutes (runs 2–4) measured per step |
| Limits | The use case's per-partner rate limit (60/min) was raised for the tests and restored afterwards; the edge rate limit is off in this install. Every scaling change was undone afterwards |

### Configuration of each run

Pods per service. Run 4 is the recommended setup: 2 Composite pods, with the services behind them scaled to keep up.

| Service | Run 1 | Run 2 | Run 3 | Run 4 |
| --- | --- | --- | --- | --- |
| Composite | 1 | 2 | 2 | **2** |
| Consent Managers' partner APIs (Exchange, dept1, trial) | 1 each, CPU limit 1 | 1 each, no CPU limit | 1 each, no CPU limit | **1 each, no CPU limit** |
| Farmer, Crop Sown and Livestock Registries' partner APIs | 1 each | 1 each | 2 each | **2 each** |
| Audit Managers (Exchange, dept1, trial) | 1, 1, 1 | 8, 4, 2 | 8, 4, 2 | **8, 4, 2** |
| Partner Managements, Postgres, Redis, the registries' other services | 1 each | 1 each | 1 each | **1 each** |
| Busy pods kept on separate nodes | No | No | No | **Yes** |

## Results

### 1. One pod of each (run 1)

| Concurrent callers | Queries/s (ok) | Errors | p50 | p95 | p99 | Max |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1.9 | 0 | 0.50 s | 0.62 s | 0.70 s | 0.81 s |
| 5 | 7.3 | 1 (0.08%) | 0.66 s | 0.87 s | 1.00 s | 1.07 s |
| **10** | **9.6** | **0** | **0.99 s** | **1.49 s** | **1.71 s** | **1.94 s** |
| 25 | 7.8 | 2 (0.14%) | 2.72 s | 5.09 s | 6.21 s | 7.97 s |
| 50 | 6.5 | 2 (0.17%) | 7.19 s | 10.43 s | 11.97 s | 15.18 s |

The Composite reaches its 1 CPU limit from 25 callers on (932m and 947m average, 1002m peak). Past that, more callers only make every query wait longer; throughput even drops a little.

### 2. Two Composite pods, Consent Managers and Audit Managers scaled, registries at 1 pod (run 2)

2 Composite pods; the Consent Managers' partner APIs without CPU or memory limits; Audit Managers at 8 (Exchange), 4 (dept1) and 2 (trial) pods.

| Concurrent callers | Queries/s (ok) | Errors | p50 | p95 | p99 | Max |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 8.7 | 2 (0.15%) | 1.13 s | 1.54 s | 1.75 s | 2.03 s |
| 20 | 9.4 | 2 (0.14%) | 2.20 s | 2.99 s | 3.35 s | 3.87 s |
| 30 | 10.7 | 3 (0.18%) | 2.76 s | 4.01 s | 4.68 s | 5.45 s |
| **45** | **10.9** | **6 (0.36%)** | **4.04 s** | **5.54 s** | **6.27 s** | **7.58 s** |
| 60 | 10.8 | 8 (0.48%) | 5.21 s | 8.39 s | 9.95 s | 11.32 s |

The Crop Sown Registry's single pod became the limit: its 3 workers reached about 2.1 CPU, on a node that was 81% busy. That node also ran all three Consent Managers' partner APIs, which competed with it for CPU. The Composite's 2 pods used 1.3 of their 2 CPU. Every audit event was recorded, but the Exchange's up to 10 minutes late.

### 3. Plus two pods of each registry's partner API (run 3)

| Concurrent callers | Queries/s (ok) | Errors | p50 | p95 | p99 | Max |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 10.7 | 0 | 0.90 s | 1.29 s | 1.59 s | 2.06 s |
| 20 | 13.0 | 3 (0.15%) | 1.45 s | 2.34 s | 2.95 s | 4.41 s |
| **30** | **13.1** | **2 (0.10%)** | **1.93 s** | **4.41 s** | **5.10 s** | **6.42 s** |

Up to 13 queries a second; the Composite's pods were at about 0.6 CPU each. The Crop Sown Registry's second pod landed on the node running dept1's Postgres, the Livestock Registry's second pod and one of the Farmer Registry's, which reached 93% busy. The run was stopped after 30 callers, when the cluster's administrators began moving workloads between nodes.

### 4. Busy pods on separate nodes (run 4)

As run 3, with the Composite's 2 pods on one node, the Crop Sown Registry's 2 on a second, the Farmer and Livestock Registries' on a third, the three Consent Managers' partner APIs on a fourth and the load generator on a fifth.

| Concurrent callers | Queries/s (ok) | Errors | p50 | p95 | p99 | Max |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 13.1 | 1 (0.05%) | 0.74 s | 1.01 s | 1.13 s | 1.24 s |
| 20 | 16.0 | 5 (0.21%) | 1.18 s | 1.87 s | 2.23 s | 3.73 s |
| **30** | **16.6** | **6 (0.24%)** | **1.64 s** | **2.91 s** | **3.39 s** | **4.17 s** |
| 45 | 16.0 | 1 (0.04%) | 2.80 s | 3.80 s | 4.23 s | 6.12 s |
| 60 | 15.3 | 1 (0.04%) | 3.69 s | 5.99 s | 7.09 s | 9.37 s |

The Composite became the limit, as intended: from 30 callers on, its 2 pods used 1.6–1.9 of their 2 CPU and were throttled (for 462 s and 388 s over the run). The Crop Sown Registry's 2 pods used 3.2 CPU together, about half of what their 6 workers can use. The Exchange Consent Manager's partner API used about 1.05 CPU. No source answered "denied", and the Exchange's audit events were up to 4 minutes late ([Finding 1](#findings)). The errors were single registry calls failing or timing out, and the Composite not getting the Exchange Consent Manager's answer in time.

### Where the CPU went

At 16.6 queries a second (run 4, 30 callers):

| Service | Pods | CPU limit per pod | CPU used | CPU-seconds per query |
| --- | --- | --- | --- | --- |
| Composite | 2 | 1000m | 1596m (1931m at 45 callers: at its limit) | 0.10 (0.12 at 45 callers) |
| Exchange Consent Manager partner API | 1 | none for the test | **1038m** | 0.06 |
| dept1 Consent Manager partner API (Crop Sown, Livestock) | 1 | none for the test | 819m | 0.05 |
| trial Consent Manager partner API (Farmer) | 1 | none for the test | 334m | 0.02 |
| Crop Sown Registry partner API (called twice per query) | 2 | none (3 workers each) | 3175m | 0.19 |
| Farmer Registry partner API | 2 | none (3 workers each) | 1933m | 0.12 |
| Livestock Registry partner API | 2 | none (3 workers each) | 1334m | 0.08 |
| Postgres, dept1 | 1 | none | 973m | 0.06 |
| Postgres, agrix | 1 | none | 475m | 0.03 |
| Postgres, trial | 1 | none | 378m | 0.02 |
| Audit Managers | 8, 4, 2 | none | 940m together | 0.06 |
| Redis (3) | 1 each | | 114m together | 0.01 |
| Partner Managements' partner APIs | 1 each | | under 10m each | 0 |

**One query costs about 0.8 CPU-seconds across the stack** (not counting the Istio ingress, about 0.02 more): 16.6 queries a second keep about 13 CPU busy.

## Capacity and scaling

These figures are for `loan-profile`, which calls 3 registries (one of them twice). A use case that calls more or fewer registries loads them differently; test your main use cases the same way before sizing.

### What one pod serves

| Service | Ceiling | Plan on | Why |
| --- | --- | --- | --- |
| Composite | about 10 queries/s for 1 pod; 16–17 for 2 | 8 for 1 pod; 13 for 2 | CPU limit 1 per pod, 0.10–0.12 CPU-seconds per query |
| Exchange Consent Manager partner API | about 13 | 10 | 0.06 CPU-seconds per query |
| A department's Consent Manager partner API | about 15 (dept1, 2 consent checks per query) to 40 (trial, 1) | 70% of the ceiling | 0.02–0.05 CPU-seconds per query |
| Crop Sown Registry partner API | about 11 (measured, one pod on a busy node) | 8 | 3 workers; 0.19 CPU-seconds per query |
| Farmer Registry partner API | about 25 | 15 | 3 workers; 0.12 CPU-seconds per query |
| Livestock Registry partner API | about 35 | 20 | 3 workers; 0.08 CPU-seconds per query |
| Audit Manager | about 19 **events** a second | 15 events | Records one event at a time ([Finding 1](#findings)). Events per query: Exchange 6 (2, plus one per registry call), each registry 1 per call to it |

The lowest ceiling in the request path sets the rate; scaling one service only helps until the next one is reached.

### Recommended setup: 2 Composite pods

For about 16 queries a second (plan on 13):

| Service | Setting | Why |
| --- | --- | --- |
| Composite | 2 pods (Min Replicas 2), CPU limit 1 (chart default) | 16–17 queries/s; also keeps partners served through an upgrade or node drain |
| Exchange Consent Manager partner API | 2 pods | Needs about 1.1 CPU at 16 queries/s |
| Each department's Consent Manager partner API | 2 pods | dept1's needs about 0.85 CPU at 16 queries/s, and bursts above it |
| Crop Sown Registry partner API | 2 pods, CPU request 1500m each | 3.2 CPU at 16 queries/s |
| Farmer Registry partner API | 2 pods, CPU request 1000m each | 1.9 CPU at 16 queries/s |
| Livestock Registry partner API | 2 pods, CPU request 750m each | 1.3 CPU at 16 queries/s; the second pod is for availability |
| Audit Managers | Exchange 8 pods or more, dept1 4, trial 2; fix [Finding 1](#findings) before relying on audit at these rates | 6 events per query in the Exchange. With 8 pods every event under load was recorded, but up to 4–10 minutes late |
| Placement | Keep the Composite pods, the Crop Sown Registry's pods and the Consent Managers' partner APIs on different nodes (pod anti-affinity or topology spread) | Crowding cost about a fifth of the throughput ([Finding 5](#findings)) |
| Postgres | No CPU limit, or one sized to the peak (dept1: about 1 CPU) | 0.06 CPU-seconds per query for dept1 |
| Nodes | About 13 CPU free across the nodes, plus headroom | 0.8 CPU-seconds per query |
| Rate limits | Edge limit (`edgeRateLimit`) at about 16 queries a second; each partner's `rate_per_partner` at its expected peak, with the sum below the edge limit | Overload is refused at the edge instead of slowing every partner |

### Going beyond 2 Composite pods

Not measured; from the figures above:

* Each further Composite pod adds about 8 queries a second.
* Add a Crop Sown Registry pod for each further 8 queries a second, and a Farmer Registry pod for each further 15.
* Add an Exchange Consent Manager partner API pod for each further 10 queries a second, and a department's per its row above.
* Audit Managers: events a second ÷ 15 pods.
* dept1's Postgres: about 0.06 CPU-seconds per query.
* Nodes: 0.8 CPU per query a second.

## Findings

1. **Audit Managers record at most about 19 events a second per pod**, whatever their CPU, because each event is sent on to Kafka only after the previous one is acknowledged. Above that rate, events wait in an in-memory queue of 10,000; once it is full, the Audit Manager answers 503 and the event is not recorded (the services only log a warning).
   * With 1 pod each (run 1), the Exchange's Audit Manager fell behind from 7 queries a second on, filled its queue, and about 31% of its events were not recorded; those recorded were up to 10 minutes late. dept1's recorded every event, up to 3 minutes late.
   * With 8, 4 and 2 pods (runs 2–4), every event sent under load was recorded. dept1's and trial's were at most 15 seconds late; the Exchange's fell up to 10 minutes behind at 11 queries a second (run 2) and 4 minutes at 16 (run 4), then caught up. The services keep their connections to the Audit Manager open, and Kubernetes spreads connections, not events, over its pods, so some pods likely got more than their share.
   * **Events still in a pod's queue when it stops are lost:** stopping the Audit Manager cancels its sender without sending what is queued. When the tests scaled the Audit Managers back down, the Exchange's events of the last minutes were lost (1.5–2% of runs 3 and 4's); a few reached the database only 70 minutes later, at the next scale-up. An upgrade, a node drain or a pod restart would do the same.
   * Fix: the Audit Manager should send events to Kafka in batches, and send what is queued before it stops. Until then, run more Audit Manager pods, and expect audit delays of minutes at these rates.
2. **The Consent Managers' partner APIs need more than one pod at these rates:** the Exchange's used about 1.05 CPU at 16 queries a second, and dept1's about 0.85, with bursts above. Run 2 pods of each.
3. **The Composite's CPU limit sets the ceiling once the rest keeps up:** about 10 queries a second for 1 pod and 16–17 for 2, at the chart default of 1 CPU per pod. A query cost the Composite 0.07 CPU-seconds at light load and 0.12 at saturation, so 2 CPU allow about 2 ÷ 0.12 ≈ 17. Requests are spread over the pods per connection, so one pod reaches its limit first (0.88 against 0.75 CPU at 30 callers).
4. **The registries' partner APIs request 50m CPU and use up to 1.6 CPU per pod** (the Crop Sown Registry at 16 queries a second, 2 pods), with no limit. Their requests do not reserve what they use, so the scheduler places them as if they were idle.
5. **Busy pods sharing a node cost about a fifth of the throughput.** With the same pods, at 30 callers, run 3 (busy pods crowded on two nodes, one of them 93% busy) reached 13.1 queries a second and run 4 (busy pods on separate nodes) 16.6. With 1 pod per registry (run 2), the Crop Sown Registry's pod shared a node with the three Consent Managers' partner APIs and stopped the stack at 10.9. Spread them with pod anti-affinity or topology spread, and set realistic CPU requests (Finding 4).
6. **Crop Sown Registry answered "denied" for a farmer with no crop records** (not a load issue). Fixed in Registry Platform 1.3: a farmer with no records in an activity register now gets `no_record`; a farmer whose records belong to another person is still refused. Reaches the registries with their next version.

## Not covered

* The partner-to-Composite leg through nginx and the Istio ingress (the load bypassed them), and partners spread over many IPs.
* More than 2 Composite pods; the Consent Managers' partner APIs at 2 pods (the tests gave them 1 pod without a CPU limit; their use stayed under 1.1 CPU); an Audit Manager with batched sends.
* Consents held by the Exchange Consent Manager (lookup by consent ID or by farmer) instead of signed in each request; batch queries; other use cases.
* Long runs (soak), and failures under load (a registry down, a pod restarting).

The cluster is shared with other environments, and some nodes were cordoned or being drained during the runs, so these figures are a cautious lower bound.

## Re-running

`scripts/load_test_composite.py` in the agri-stack repository (uses `scripts/test_install.py`'s partner and signing; run `test_install.py` first).

1. Raise the use case's `rate_per_partner` for the test: in the Exchange's namespace, ConfigMap `composite-use-cases`, key `<use case>.yaml`, `limits.rate_per_partner`. The Composite reloads it within 30 seconds. Keep a copy to restore.
2. For a scaling step, scale the deployments (for example `composite-api` in the Exchange's namespace, `<registry>-partner-api` in a department's, `commons-services-auditmanager` and `commons-services-cm-partner-api` in each).
3. Check where the busy pods run (`kubectl get pods -o wide`, `kubectl top nodes`); keep them on separate nodes, or the result measures the node, not the service.
4. Run the script from a pod in the Exchange's namespace against the Composite's Service, and sample CPU (`kubectl top pods`) during the run.
5. Restore the ConfigMap, limits and replica counts. The test leaves consents (3 per query in the Exchange's Consent Manager, 1–2 in each department's), audit events and Composite activity entries for the test partner.
