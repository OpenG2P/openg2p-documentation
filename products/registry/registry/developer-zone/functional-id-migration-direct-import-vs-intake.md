# Functional ID Migration: direct import vs intake

### Overview

All new IDs are issued by the [ID generator](https://github.com/OpenG2P/id-generator), through `POST /v1/idgenerator/{id_type}/id`

| **Path**                              | **How `functional_record_id` is set**        |
| ------------------------------------- | -------------------------------------------- |
| Direct import into the register table | Keep the old ID, or queue for a new one (§1) |
| Intake submission, approved           | Platform queue, Celery and ID generator (§2) |

The registry stores the composed ID (_FR-…, HH-…_). The ID generator owns the numeric core in `id_pool_{id_type}`, marked `AVAILABLE` or `TAKEN`. Examples below use the farmer register; substitute your register's table and ID type.

### 1. Direct import into the register table

#### 1.1 Keep the same business ID

1. Store the legacy unique ID in `functional_record_id`.
2. Do not insert into `g2p_functional_id_generation_queue`.
3. Mark that ID as assigned in the ID generator (§3), so it is never issued again.

```
legacy unique_id
  → register.functional_record_id
  → mark numeric core TAKEN in id-generator
  → no queue row
```

#### 1.2 Generate a new ID

1. Insert the register row with `functional_record_id = TEMP-{uuid}`.
2. Insert a queue row with `register_id`, `internal_record_id` and `id_allocation_status = PENDING`.
3. With Celery beat and the allocation worker running, the worker calls the ID generator. It composes prefix + ID + suffix and replaces the TEMP- value.

```
TEMP ID + queue PENDING
  → Celery → id-generator issues ID (marks TAKEN)
  → write real functional_record_id
```

Do not put a real legacy ID on a row that also has a PENDING queue row. Allocation will overwrite it.

##### Queue records in bulk

Both queries pick up every record with no ID or a `TEMP`- ID, and skip those already queued. Test on staging first.

Single statement, for a test or a small load:

```sql
INSERT INTO g2p_functional_id_generation_queue
  (queue_id, register_id, internal_record_id,
   id_allocation_status, id_allocation_no_of_attempts,
   id_updation_status, id_updation_no_of_attempts)
SELECT gen_random_uuid()::text, d.register_id, f.internal_record_id,
       'PENDING', 0, 'NOT_APPLICABLE', 0
FROM g2p_register_farmers f
JOIN g2p_register_definitions d
  ON lower(d.register_mnemonic) = 'farmer'
WHERE f.functional_record_id IS NULL
   OR f.functional_record_id LIKE 'TEMP-%'
ON CONFLICT (register_id, internal_record_id) DO NOTHING;
```

Batched, for millions of records. It commits every 50,000 rows, so run it outside a `BEGIN` block:

```sql
DO $$
DECLARE n bigint;
BEGIN
  LOOP
    INSERT INTO g2p_functional_id_generation_queue
      (queue_id, register_id, internal_record_id,
       id_allocation_status, id_allocation_no_of_attempts,
       id_updation_status, id_updation_no_of_attempts)
    SELECT gen_random_uuid()::text, d.register_id, f.internal_record_id,
           'PENDING', 0, 'NOT_APPLICABLE', 0
    FROM g2p_register_farmers f
    JOIN g2p_register_definitions d
      ON lower(d.register_mnemonic) = 'farmer'
    WHERE (f.functional_record_id IS NULL
           OR f.functional_record_id LIKE 'TEMP-%')
      AND NOT EXISTS (
            SELECT 1 FROM g2p_functional_id_generation_queue q
            WHERE q.register_id = d.register_id
              AND q.internal_record_id = f.internal_record_id)
    LIMIT 50000
    ON CONFLICT (register_id, internal_record_id) DO NOTHING;

    GET DIAGNOSTICS n = ROW_COUNT;
    EXIT WHEN n = 0;
    COMMIT;
  END LOOP;
END $$;

```

##### Throughput

By default the beat job picks up 4 rows every 20 seconds ([design](https://docs.openg2p.org/products/registry/registry/design/functional-id-generation)). At that rate, 1 million records take about 58 days. At 500 per cycle they take about 11 hours, if workers keep up.

Before a bulk run, raise `no_of_tasks_to_process`, add workers, and raise the pool's `pool_min_threshold`. Restore the settings afterwards.

##### Monitor and retry

After 5 failed attempts a row is marked `FAILED`. Fix the cause, then reset it.

```sql
SELECT id_allocation_status, count(*)
FROM g2p_functional_id_generation_queue
GROUP BY 1;

UPDATE g2p_functional_id_generation_queue
SET id_allocation_status = 'PENDING', id_allocation_no_of_attempts = 0
WHERE id_allocation_status = 'FAILED';
```

### 2. Intake submission

No extra work is needed for ID generation. On approval, if generation is required and the ID is empty, the platform:

1. Sets `TEMP-{uuid}`.
2. Inserts a `PENDING` row into `g2p_functional_id_generation_queue`.
3. Allocates through Celery and the ID generator, then writes the real ID.

```
Intake → approve → live insert + queue → Celery → id-generator → ID
```

If the intake payload already carries an ID, mark it as assigned (§3).

### 3. Mark kept IDs as assigned in the ID generator

A legacy ID that exists only in the registry, and is not `TAKEN` in the ID generator, can later be issued to a new record.

| **Endpoint**                                     | **Behaviour**                                  |
| ------------------------------------------------ | ---------------------------------------------- |
| `POST /v1/idgenerator/{id_type}/id`              | Issues one `AVAILABLE` ID and marks it `TAKEN` |
| `GET /v1/idgenerator/{id_type}/id/validate/{id}` | Checks structure only; does not reserve        |

There is [no public API](https://docs.openg2p.org/platform/platform-services/id-generator/api-reference) to mark a specific ID as `TAKEN`. Reserve it in the ID generator database:

1. Take the numeric core from `functional_record_id` (`FR-5738201964 → 5738201964`).
2. Upsert it into the matching pool table (`id_pool_farmer`, `id_pool_household`, …).
3. Do this for every kept ID before enabling online creation.

One ID:

```sql
INSERT INTO id_pool_farmer (id_value, status, created_at, issued_at)
VALUES ('5738201964', 'TAKEN', now(), now())
ON CONFLICT (id_value) DO UPDATE
SET status = 'TAKEN',
    issued_at = COALESCE(id_pool_farmer.issued_at, now());
```

In bulk, export from the registry database with psql. This assumes the prefix and suffix contain no digits.

```sql
\copy (SELECT regexp_replace(functional_record_id, '\D', '', 'g') FROM g2p_register_farmers WHERE functional_record_id NOT LIKE 'TEMP-%') TO 'farmer_ids.csv' CSV
```

Then load into the ID generator database:

```sql
CREATE TEMP TABLE kept_ids (id_value varchar(32));
\copy kept_ids FROM 'farmer_ids.csv' CSV

INSERT INTO id_pool_farmer (id_value, status, created_at, issued_at)
SELECT DISTINCT id_value, 'TAKEN', now(), now() FROM kept_ids
ON CONFLICT (id_value) DO UPDATE
SET status = 'TAKEN',
    issued_at = COALESCE(id_pool_farmer.issued_at, now());
```

### Quick choice

| **Use case**                  | **What to do**                                                |
| ----------------------------- | ------------------------------------------------------------- |
| Direct import, keep legacy ID | Set `functional_record_id`; no queue; mark numeric ID `TAKEN` |
| Direct import, new ID         | `TEMP`- value + `PENDING` queue row; platform allocates       |
| Intake, then approve          | Nothing extra; platform queues and allocates                  |

### Validation checks

* ☐ No imported record has an empty or `TEMP`- ID.
* ☐ For new IDs, no queue row is left `PENDING`, `PROCESSING` or `FAILED`.
* ☐ For kept IDs, every numeric core is `TAKEN` in the matching pool.
* ☐ A sample record can be found by its ID in the Staff Portal.

