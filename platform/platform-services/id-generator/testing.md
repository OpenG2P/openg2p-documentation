---
description: >-
  Test plan for the ID Generator service — test categories, execution,
  and reporting.
---

# Testing

## Approach

Most tests are **API-level integration tests** executed against a running instance of the ID Generator service. The service can be local (`http://localhost:8000`) or a remote deployment.

These exercise the real service end-to-end through its HTTP API, without mocking. A small set of **unit tests** covers exhaustion detection and needs no running service.

## Test categories

Tests are organized into 6 categories:

| Phase | Category       | Marker          | Description                                                |
| ----- | -------------- | --------------- | ---------------------------------------------------------- |
| 0     | Unit           | `unit`          | Exhaustion detection logic; needs no running service       |
| 1     | API Contract   | `api_contract`  | Response envelope, HTTP status codes, error codes, OpenAPI |
| 2     | Filters        | `filters`       | Validate API correctly accepts/rejects IDs per filter rules|
| 3     | Exhaustive     | `exhaustive`    | Drain all IDs from small ID types, verify uniqueness       |
| 4     | Exhaustion     | `exhaustion`    | Verify correct IDG-002 errors after space is consumed      |
| 5     | Performance    | `performance`   | Response time percentiles (p50, p95, p99)                  |

## Test cases

For all 56 tests and what each one checks, see [Test Cases](test-cases.md).

## Running tests

### Prerequisites

```bash
pip install -r requirements-test.txt
```

### Commands

```bash
cd tests

# Fast tests (~2 seconds). FLT-015 needs the exhaustive tests, so it is left out
pytest -m "(api_contract or filters) and not slow" --base-url=http://localhost:8000 -v

# All tests, with an HTML report
pytest test_pool_exhaustion.py test_api_contract.py test_exhaustive.py \
  test_exhaustion.py test_filters.py test_performance.py \
  --base-url=http://localhost:8000 --html=report.html --self-contained-html -v

# Against a remote service
pytest -m "(api_contract or filters) and not slow" --base-url=https://idgen.staging.example.com -v

# Individual categories
pytest -m unit -v
pytest -m api_contract --base-url=http://localhost:8000 -v
pytest -m "filters and not slow" --base-url=http://localhost:8000 -v
pytest -m performance --base-url=http://localhost:8000 -v

# Exhaustive and exhaustion tests must run together, in this order
pytest test_exhaustive.py test_exhaustion.py --base-url=http://localhost:8000 -v

# One test
pytest -k test_version_endpoint --base-url=http://localhost:8000 -v
```

Run all commands from the `tests/` folder. Instead of `--base-url`, you can set the `IDGEN_BASE_URL` environment variable. The default is `http://localhost:8000`.

{% hint style="info" %}
List the test files in the order shown when you run all tests. By default, pytest runs the exhaustion tests before the exhaustive tests, and they fail.
{% endhint %}

{% hint style="warning" %}
**Exhaustive tests** drain all IDs from the two smallest-ID-length types. After running them, those ID types are fully consumed. Never run them against ID types that are in real use.
{% endhint %}

To run the exhaustive tests again, stop the service, drop the tables of those two ID types and start the service:

```bash
psql -h localhost -U postgres -d idgenerator \
  -c "DROP TABLE IF EXISTS id_pool_farmer, id_pool_household;"
```

## Test auto-discovery

Tests **auto-discover** ID type names and ID lengths from the running service via `GET /v1/idgenerator/config`. No ID type names are hardcoded in test code.

The test framework:

1. Fetches config from the service at session start
2. Sorts ID types by `id_length`
3. Uses the two smallest for exhaustive/exhaustion tests
4. Uses the largest for performance tests

The service must therefore have at least three ID types: two with short IDs and one with long IDs. For quick exhaustive tests, use 5 digits, which gives 3,723 IDs per type:

```yaml
id_types:
  farmer:
    id_length: 5
  household:
    id_length: 5
  test_perf_id:
    id_length: 12
```

## Skipped tests

| Test             | When it is skipped                                              |
| ---------------- | --------------------------------------------------------------- |
| FLT-010, FLT-011 | The longest ID type has fewer than 11 digits                    |
| FLT-012          | Always, because the tests do not configure restricted numbers   |

## Independent checks

`tests/helpers/` contains a second implementation of the checksum and all 10 filters, separate from the service code. The filter tests use it to build valid and invalid IDs, so a mistake in the service's own filters is not repeated in the tests.

## Adding tests

All tests share one HTTP client and one event loop. Mark new asynchronous API tests with `@pytest.mark.asyncio(loop_scope="session")`, otherwise they fail with "event loop is closed". Add each new test to [Test Cases](test-cases.md).

## HTML report

The test report includes:

* **Service version** — fetched from `GET /v1/idgenerator/version`
* **Git commit** and **build time**
* **Target URL** — which service instance was tested
* **Test run time** — UTC timestamp
* Per-test results with pass/fail/skip status

## Technology stack

| Component         | Choice            | License      |
| ----------------- | ----------------- | ------------ |
| Framework         | pytest            | MIT          |
| HTTP Client       | httpx (async)     | BSD-3-Clause |
| Async support     | pytest-asyncio    | Apache 2.0   |
| Reporting         | pytest-html       | MPL 2.0      |
| Test ordering     | pytest-ordering   | MIT          |
| Report metadata   | pytest-metadata   | MPL 2.0      |
