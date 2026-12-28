---
description: >-
  Functional specification for the ID Generator service — ID types, generation
  rules, filters, pool management, and exhaustion handling.
---

# Functional Specifications

## ID types

Each consuming application is assigned an **ID type** (e.g., `farmer`, `household`, `national_id`).

* ID types are **pre-configured** via config file or Helm values — not created via API.
* Each ID type has **one configurable parameter: ID length** (2–32 digits).
* All filter rules are **global** (same across all ID types).
* The **same numeric ID may exist in multiple ID types** — pools are fully independent.

### Adding an ID type

1. Add the new ID type to the configuration (YAML config or Helm values).
2. Restart the service. On Kubernetes, `helm upgrade` does this. See [Upgrade](deployment.md#upgrade).
3. The service auto-creates the database table and fills the initial pool.
4. Existing ID type tables and their data are fully preserved.

### Removing an ID type

1. Remove the ID type from the configuration and restart.
2. The service returns `IDG-003 Unknown ID type` for requests to the removed type.
3. The database table is **not** automatically dropped — a safety measure against configuration typos.
4. A DBA can manually drop the orphaned table if storage reclaim is needed.

## ID generation rules

### Structure

* **Numeric only** — no alphabets or special characters.
* **Length** — configurable per ID type, maximum 32 digits.
* **Last digit** — Verhoeff checksum. The generator produces `(length - 1)` random digits and appends 1 checksum digit.
* **Randomness** — Python `secrets` module (cryptographically secure).

### Filters

Every generated ID must pass **all 10 filters**. These filter rules are inspired by [MOSIP UIN generation filters](https://docs.mosip.io/1.2.0/id-lifecycle-management/supporting-components/commons/id-generator#uin-generation-filters).

| #  | Filter                         | Description                                                                 | Config key                         |
| -- | ------------------------------ | --------------------------------------------------------------------------- | ---------------------------------- |
| 1  | **Length**                      | ID must be exactly the configured length for its ID type                    | Per-ID-type `id_length`            |
| 2  | **Not-Start-With**             | ID must not begin with specified digits (e.g., 0, 1)                        | `not_start_with`                   |
| 3  | **Sequence**                   | No ascending/descending sequences beyond limit (e.g., limit=3 → "123" rejected) | `sequence_limit`              |
| 4  | **Repeating Digit**            | No same digit repeating within N positions (e.g., limit=2 → "11" rejected, "1x1" allowed)  | `repeating_limit`                  |
| 5  | **Repeating Block**            | No digit block may occur again anywhere later in the ID (e.g., limit=2 → "4848" and "48xx48" rejected)               | `repeating_block_limit`            |
| 6  | **Conjugative Even Digits**    | No N consecutive even digits (0,2,4,6,8) in a row                            | `conjugative_even_digits_limit`    |
| 7  | **First = Last**               | First N digits must not equal last N digits                                 | `digits_group_limit`               |
| 8  | **First = Reverse(Last)**      | First N digits must not equal reverse of last N digits                      | `reverse_digits_group_limit`       |
| 9  | **Restricted Numbers**         | ID must not contain any blacklisted substrings                              | `restricted_numbers`               |
| 10 | **Cyclic Numbers**             | ID must not contain any of the 9 known mathematical cyclic number patterns  | Hardcoded list                     |

### Cyclic numbers (hardcoded)

The following cyclic number patterns are banned:

1. `142857`
2. `0588235294117647`
3. `052631578947368421`
4. `0434782608695652173913`
5. `0344827586206896551724137931`
6. `0212765957446808510638297872340425531914893617`
7. `0169491525423728813559322033898305084745762711864406779661`
8. `016393442622950819672131147540983606557377049180327868852459`
9. `010309278350515463917525773195876288659793814432989690721649484536082474226804123711340206185567`

## Pool management

The service maintains a **pre-generated pool** of AVAILABLE IDs per ID type in PostgreSQL.

| Setting                        | Description                                              |
| ------------------------------ | -------------------------------------------------------- |
| `pool_min_threshold`           | Trigger replenishment when AVAILABLE count falls below   |
| `pool_generation_batch_size`   | Number of IDs to generate per replenishment cycle        |
| `pool_check_interval_seconds`  | How often to check pool levels (default: 30s)            |
| `exhaustion_max_attempts`      | Valid IDs in a row that already exist before the space is declared exhausted (default: 1000) |
| `sub_batch_size`               | Most IDs generated in one step (default: 10000)          |
| `max_issue_batch_size`         | Most IDs that one batch request can issue (default: 1000) |

* **Background replenishment** runs on every pod, coordinated via PostgreSQL advisory locks.
* **No archive table** — at expected scale (up to 50M IDs per type), a single table with a status column is sufficient.
* **Uniqueness** — every generated ID is checked against all existing IDs (AVAILABLE and TAKEN) before insertion.

## ID space exhaustion

The effective ID space is significantly smaller than the raw numeric range due to filters:

* **Raw space**: `8 × 10^(id_length - 2)` (first digit restricted to 2–9, last digit is checksum)
* **After filters**: with the default settings, 37% of the raw space at 6 digits and only 1.8% at 16 digits. The longer the ID, the more likely it is to break a rule.

### ID space by length (after filters)

| ID Length (digits) | Valid IDs           | Share of raw space |
| ------------------ | ------------------- | ------------------ |
| 6                  | 29,593              | 37%                |
| 7                  | 231,359             | 29%                |
| 8                  | 1,790,577           | 22%                |
| 9                  | 13,682,178          | 17%                |
| 10                 | 103,311,928         | 13%                |
| 11                 | 770,424,368         | 9.6%               |
| 12                 | 5,673,912,075       | 7.1%               |
| 13                 | about 41.3 billion  | 5.2%               |
| 14                 | about 296 billion   | 3.7%               |
| 15                 | about 2.11 trillion | 2.6%               |
| 16                 | about 14.7 trillion | 1.8%               |

These figures are for the default filter settings. Lengths 6 to 12 are exact counts. Lengths 13 to 16 are estimates from [`scripts/space-estimator.py`](https://github.com/OpenG2P/id-generator/blob/develop/scripts/space-estimator.py), accurate to within 0.5%.

The script runs the service's own generator and filters with the settings in `config/default.yaml`. If you change a filter setting, run it again:

```bash
python scripts/space-estimator.py          # 6 to 16 digits
python scripts/space-estimator.py 10 12    # chosen lengths
```

### How exhaustion is detected

The space is declared exhausted when `exhaustion_max_attempts` valid IDs in a row (default 1000) turn out to exist already. Candidates rejected by the filters are not counted, because at long lengths most candidates are rejected even when the space is almost empty.

* **Up to 7 digits**: every possible ID is checked before the space is declared exhausted, so no ID is left unissued.
* **8 digits or more**: detection is statistical, so a small share of the space, up to about 1%, may be left unissued. Raise `exhaustion_max_attempts` to leave less.

When the pool is empty **and** no more valid IDs can be generated:

* The service returns `IDG-002` (HTTP 410 Gone) — ID space permanently exhausted.
* This is distinct from `IDG-001` (HTTP 503) — pool temporarily empty, replenishment in progress.

## Configuration

```yaml
id_generator:
  # Global filter rules
  sequence_limit: 3
  repeating_limit: 2
  repeating_block_limit: 2
  conjugative_even_digits_limit: 3
  digits_group_limit: 5
  reverse_digits_group_limit: 5
  not_start_with: ["0", "1"]
  restricted_numbers: []

  # Pool management
  pool_min_threshold: 10000
  pool_generation_batch_size: 20000
  pool_check_interval_seconds: 30
  exhaustion_max_attempts: 1000
  sub_batch_size: 10000
  max_issue_batch_size: 1000

  # ID types
  id_types:
    farmer:
      id_length: 12
    household:
      id_length: 10
```

The service reads these settings from the YAML file named by `CONFIG_PATH`. On Kubernetes, the Helm chart creates that file from `idGenerator.appConfig`.

Environment variables override the file. The name starts with `ID_GENERATOR__`, with `__` between the levels:

```bash
ID_GENERATOR__POOL_MIN_THRESHOLD=5000
ID_GENERATOR__NOT_START_WITH='["0"]'
ID_GENERATOR__ID_TYPES__NATIONAL_ID__ID_LENGTH=12
```

ID types set this way are added to those in the file. To remove an ID type, remove it from the file.

{% hint style="info" %}
In versions up to 1.1.3, a setting in the file is used even if the environment variable is set.
{% endhint %}

## Database schema

One table per ID type, auto-created on startup:

```sql
CREATE TABLE IF NOT EXISTS id_pool_farmer (
    id_value    VARCHAR(32)   PRIMARY KEY,
    status      VARCHAR(16)   NOT NULL DEFAULT 'AVAILABLE',
    created_at  TIMESTAMPTZ   NOT NULL DEFAULT now(),
    issued_at   TIMESTAMPTZ   NULL
);

CREATE INDEX idx_farmer_available
    ON id_pool_farmer (status) WHERE status = 'AVAILABLE';
```

## API endpoints

For the complete API reference, see [API Reference](api-reference.md).

| Method | Path                                           | Description                          |
| ------ | ---------------------------------------------- | ------------------------------------ |
| POST   | `/v1/idgenerator/{id_type}/id`                 | Issue one ID from the pool           |
| POST   | `/v1/idgenerator/{id_type}/ids?count=N`        | Issue many IDs from the pool         |
| GET    | `/v1/idgenerator/{id_type}/id/validate/{id}`   | Validate an ID's structure           |
| GET    | `/v1/idgenerator/health`                       | Health check                         |
| GET    | `/v1/idgenerator/version`                      | Service version and build info       |
| GET    | `/v1/idgenerator/config`                       | Active configuration                 |

## Not covered by the service

* **Authentication and rate limiting** — the service has none of its own. Restrict access at the network or gateway.
* **Audit trail** — the service records when an ID was issued, but not who requested it.

## Reference

* ID generation filters inspired by: [MOSIP UIN Generator](https://docs.mosip.io/1.2.0/id-lifecycle-management/supporting-components/commons/id-generator#uin-generation-filters)
