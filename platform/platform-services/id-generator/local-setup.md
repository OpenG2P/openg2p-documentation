---
description: >-
  Run the ID Generator service on your own computer without Docker, check that
  it works, and fix common problems.
---

# Local Setup

This page covers running the service directly with Python. To start the service and its database together with one command, use [Docker Compose](deployment.md#docker-compose-recommended-for-local) instead.

## Prerequisites

* Python 3.11+
* PostgreSQL 14+, running locally or in Docker

## 1. Set up PostgreSQL

**With Docker:**

```bash
docker run -d \
  --name idgen-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=idgenerator \
  -p 5432:5432 \
  postgres:16
```

**With an existing local PostgreSQL**, create the database:

```bash
psql -h localhost -U postgres -c "CREATE DATABASE idgenerator;"
```

{% hint style="info" %}
On macOS, always pass `-h localhost` to `psql` when PostgreSQL runs in Docker. Without it, `psql` looks for a local socket that Docker does not provide.
{% endhint %}

## 2. Install

Run these from the root of the `id-generator` repository:

```bash
python3 -m venv venv
source venv/bin/activate

pip install -e .
pip install -r requirements-test.txt   # only needed to run the tests
```

## 3. Configure

Set the database connection:

```bash
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=idgenerator
export DB_USER=postgres
export DB_PASSWORD=postgres
```

The service reads its settings from `config/default.yaml`, which defines three ID types: `farmer` (6 digits), `household` (6 digits) and `test_perf_id` (10 digits). Edit that file, or point to your own:

```bash
export CONFIG_PATH=/path/to/my-config.yaml
```

For the available settings, see [Configuration](functional-specifications.md#configuration). For adding and removing ID types, see [ID types](functional-specifications.md#id-types).

## 4. Run

```bash
uvicorn id_generator.main:app --host 0.0.0.0 --port 8000 --reload
```

On first start, the service creates a table for each ID type and fills its pool. It accepts requests once the log shows `Startup complete. All ID type pools are ready.`

## 5. Check that it works

Open [http://localhost:8000/docs](http://localhost:8000/docs) for the interactive API page, or use `curl`:

```bash
# Health
curl http://localhost:8000/v1/idgenerator/health

# Configured ID types and filter rules
curl http://localhost:8000/v1/idgenerator/config

# Issue an ID
curl -X POST http://localhost:8000/v1/idgenerator/farmer/id

# Validate an ID (use the one you just received)
curl http://localhost:8000/v1/idgenerator/farmer/id/validate/<id>
```

To run the tests, see [Testing](testing.md).

## Troubleshooting

### "Config file not found"

Run `uvicorn` from the root of the repository, where `config/` is, or set `CONFIG_PATH` to the full path of your config file.

### The service cannot connect to the database

Check that PostgreSQL is running, that the database exists, and that the `DB_*` variables are correct. The service does not create the database.

### Startup takes too long

Long IDs take longer to generate. See [Startup behaviour](technical-architecture.md#startup-behaviour) for typical times. For development, lower `pool_min_threshold` and `pool_generation_batch_size`.

### "ID space exhausted" soon after startup

Short IDs have a small [ID space](functional-specifications.md#id-space-by-length-after-filters): only 3,723 IDs at 5 digits. If `pool_min_threshold` is higher than that, every ID is generated at startup and the log shows this warning. The service still issues the IDs in the pool.
