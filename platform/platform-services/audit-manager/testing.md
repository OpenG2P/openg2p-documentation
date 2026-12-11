---
description: >-
  Test plan for the Audit Manager — unit tests (schema, sending to Kafka,
  writing to Postgres), end-to-end smoke test against docker compose,
  concurrent load test, and the Postman collection.
---

# Testing

Three layers, each proving a different thing. Full details in
[`tests/README.md`](https://github.com/OpenG2P/audit-manager/blob/develop/tests/README.md).

## 1. Unit tests (no infra needed)

About a second; fake Kafka and Postgres clients, no Docker.

* **Schema** (`test_cloud_event_schema.py`) — every sample event, required
  fields, enum constraints and the Postgres column mapping.
* **Sending to Kafka** (`test_producer.py`) — events are sent in batches,
  not one at a time; key per entity; a full queue answers `503` `AUD-004`;
  failed sends are sent again without resending the rest of the batch; an
  event that cannot be sent is dropped and logged; on stop, new events get
  `503` `AUD-005`, the queue is sent, and the stop is bounded.
* **Writing to Postgres** (`test_consumer.py`) — a failed write is read
  again, not skipped; an event in a month with no partition gets one; a row
  Postgres refuses is dropped and logged without holding up the rest; a
  failed commit does not stop the consumer; before a rebalance and on stop,
  what was read is written and committed (then the consumer leaves the
  group); it subscribes before starting, so its first join gets the topic's
  partitions.

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e ".[test]"
pytest tests/unit/ -v                # 51 tests
```

## 2. Smoke test — end-to-end against `docker compose`

Posts every sample event shape, posts the batch, triggers an expected
4xx, waits for Kafka → Postgres settle, then queries Postgres to verify
every expected id landed. Also verifies idempotency (repost = no
duplicate row).

```bash
docker compose up --build -d
tests/smoke.sh
```

Overrides: `AUDIT_URL`, `SETTLE_SECONDS`, `COMPOSE_PG_SERVICE`.

## 3. Load test — concurrent POSTs, no-drop verification

Sends N unique events with C concurrent workers, then confirms all N are
in Postgres.

```bash
N=1000 C=20 tests/load.sh
```

## Postman collection

Import [`tests/postman/OpenG2P-Audit-Manager.postman_collection.json`](https://github.com/OpenG2P/audit-manager/blob/develop/tests/postman/OpenG2P-Audit-Manager.postman_collection.json)
into Postman, Bruno, or Insomnia. Folders:

* Service endpoints (`/v1/auditmanager/health`, `/v1/auditmanager/version`,
  `/v1/auditmanager/config`, `/v1/auditmanager/docs`)
* Single events — success paths (login, views, updates, payment approve/reverse)
* Single events — failure / denied outcomes
* Batch ingestion
* Negative tests with assertions

Each request ships with test-script assertions (`202 Accepted`, expected
ids, 4xx on invalid). Use the **Runner** to fire the whole collection.

## Sample events

Nine JSON fixtures under [`tests/sample-events/`](https://github.com/OpenG2P/audit-manager/tree/develop/tests/sample-events)
cover every realistic OpenG2P audit shape — reusable as `curl -d @file.json`:

```bash
curl -sX POST http://localhost:8000/v1/auditmanager/events \
  -H 'content-type: application/json' \
  --data-binary @tests/sample-events/04-beneficiary-updated.json
```
