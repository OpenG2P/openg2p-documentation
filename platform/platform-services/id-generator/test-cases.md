---
description: >-
  List of all 59 test cases for the ID Generator service, by category.
---

# Test Cases

To run these tests, see [Testing](testing.md).

In these tables, *type 1* and *type 2* are the two ID types with the shortest IDs, and *the longest type* is the one with the longest IDs. The tests find them automatically.

## Unit: exhaustion detection

File: `test_pool_exhaustion.py`. Marker: `unit`. These run the pool code with an in-memory stand-in for the database, so they need no running service.

| ID | Test | What it checks |
| --- | --- | --- |
| UNT-001 | `test_long_ids_not_reported_exhausted` | Filling a 20-digit pool reaches the target, and the space is not reported exhausted |
| UNT-002 | `test_small_space_filled_then_exhausted` | Filling a 4-digit pool adds every valid ID, and the space is then reported exhausted |
| UNT-003 | `test_startup_ends_when_all_ids_used` | After a restart with every ID taken, startup finishes and the space is reported exhausted |
| UNT-004 | `test_few_used_ids_is_not_exhaustion` | When a request generates 100 IDs that all exist, it tries again instead of reporting exhaustion |
| UNT-005 | `test_no_candidate_found_is_temporary` | When a request finds no valid candidate, the failure is temporary |
| UNT-006 | `test_impossible_filters_end` | When the filters allow no ID, startup finishes and the space is reported exhausted |
| UNT-007 | `test_generate_batch_limits` | Batch generation stops at its limits and counts repeats correctly |

## Unit: configuration

File: `test_config.py`. Marker: `unit`. These need no running service.

| ID | Test | What it checks |
| --- | --- | --- |
| UNT-008 | `test_file_used_without_environment` | Settings come from the config file, and defaults fill the rest |
| UNT-009 | `test_environment_overrides_file` | An environment variable replaces the value in the file and leaves other settings alone |
| UNT-010 | `test_environment_changes_and_adds_id_types` | Environment variables can change an ID type in the file and add new ones |

## API contract

File: `test_api_contract.py`. Marker: `api_contract`.

| ID | Test | What it checks |
| --- | --- | --- |
| API-001 | `test_issue_response_envelope` | Issuing an ID returns 200 and the full response envelope, with the ID as a string of digits |
| API-002 | `test_validate_response_envelope` | Validating an ID returns 200 and the full response envelope, with `valid` as true or false |
| API-003 | `test_unknown_id_type_returns_404` | Issuing from an unknown ID type returns 404 and `IDG-003` |
| API-004 | `test_validate_unknown_id_type_returns_404` | Validating against an unknown ID type returns 404 and `IDG-003` |
| API-005 | `test_health_endpoint_returns_healthy` | The health endpoint returns 200 |
| API-006 | `test_issued_id_is_numeric` | An issued ID contains only digits |
| API-007 | `test_issued_id_correct_length` | An issued ID has the configured length |
| API-008 | `test_issued_id_passes_validation` | An issued ID passes the validate endpoint |
| API-009 | `test_version_endpoint` | The version endpoint returns the service version, build time and git commit |
| API-010 | `test_version_response_envelope` | The version response uses the standard envelope |
| API-011 | `test_issue_id_get_not_allowed` | `GET` on the issue endpoint returns 405 |
| API-012 | `test_invalid_id_type_format_returns_422` | An ID type name in the wrong format returns 422 |
| API-013 | `test_invalid_id_format_returns_422` | Validating a value that is not a number returns 422 |
| API-014 | `test_openapi_spec_available` | `/openapi.json` returns a valid OpenAPI 3 specification |
| API-015 | `test_content_type_json` | All endpoints return `application/json` |

## Filters

File: `test_filters.py`. Marker: `filters`. These use the validate endpoint, so they consume no IDs.

| ID | Test | What it checks |
| --- | --- | --- |
| FLT-001 | `test_valid_id_passes_validation` | An ID built to pass every rule is valid |
| FLT-002 | `test_wrong_checksum_rejected` | A wrong checksum digit is rejected |
| FLT-003 | `test_starts_with_zero_rejected` | An ID starting with 0 is rejected |
| FLT-004 | `test_starts_with_one_rejected` | An ID starting with 1 is rejected |
| FLT-005 | `test_ascending_sequence_rejected` | An ascending sequence at the limit, such as `123`, is rejected |
| FLT-006 | `test_descending_sequence_rejected` | A descending sequence at the limit, such as `321`, is rejected |
| FLT-007 | `test_repeating_digit_rejected` | A digit repeated too close to itself, such as `11`, is rejected |
| FLT-008 | `test_repeating_block_rejected` | A repeated block, such as `48xx48`, is rejected |
| FLT-009 | `test_conjugative_even_digits_rejected` | Too many even digits in a row are rejected |
| FLT-010 | `test_first_equals_last_rejected` | An ID whose first digits equal its last digits is rejected |
| FLT-011 | `test_first_equals_reverse_last_rejected` | An ID whose first digits equal its last digits reversed is rejected |
| FLT-012 | `test_restricted_number_rejected` | An ID containing a restricted number is rejected. Always skipped at present, because no restricted numbers are configured |
| FLT-013 | `test_cyclic_number_rejected` | An ID containing the cyclic number `142857` is rejected |
| FLT-014 | `test_wrong_length_rejected` | An ID one digit too short or too long is rejected |
| FLT-015 | `test_all_exhaustive_ids_pass_validation` | Every ID issued by EXH-001 passes validation |
| FLT-016 | `test_boundary_sequence_allowed` | A sequence just below the limit is allowed |
| FLT-017 | `test_boundary_repeating_allowed` | A digit repeated just outside the limit is allowed |
| FLT-018 | `test_non_numeric_rejected` | Values with letters or symbols are rejected |

## Exhaustive

File: `test_exhaustive.py`. Marker: `exhaustive`. These issue every ID of type 1 and type 2.

| ID | Test | What it checks |
| --- | --- | --- |
| EXH-001 | `test_all_ids_unique_ns1` | Issuing every ID of type 1 gives no duplicates |
| EXH-002 | `test_all_ids_unique_ns2` | Issuing every ID of type 2 gives no duplicates |
| EXH-003 | `test_ids_not_sequential_ns1` | The IDs of type 1 are not issued in numerical order |
| EXH-004 | `test_ids_not_sequential_ns2` | The IDs of type 2 are not issued in numerical order |
| EXH-005 | `test_ids_not_clustered` | The gaps between consecutive IDs vary |
| EXH-006 | `test_digit_distribution` | No digit makes up more than half of the values at any middle position |
| EXH-007 | `test_id_type_independence` | The two ID types issue their IDs in different orders |
| EXH-008 | `test_total_count_within_expected_range` | The number of IDs issued is between 5% and 100% of the raw space |

## Exhaustion

File: `test_exhaustion.py`. Marker: `exhaustion`. These need the exhaustive tests to have run first in the same session.

| ID | Test | What it checks |
| --- | --- | --- |
| EXS-001 | `test_exhaustion_returns_error` | Once every ID is issued, the next request returns 410 and `IDG-002` |
| EXS-002 | `test_exhaustion_error_is_permanent` | Later requests return the same error |
| EXS-003 | `test_other_id_type_unaffected` | The longest type still issues IDs |
| EXS-004 | `test_exhaustion_response_format` | The error uses the standard envelope |

## Performance

File: `test_performance.py`. Marker: `performance`. These use the longest type.

| ID | Test | What it checks |
| --- | --- | --- |
| PRF-001 | `test_issue_id_response_time` | Issuing 100 IDs one by one: p50 under 100 ms, p95 under 500 ms, p99 under 1 s |
| PRF-002 | `test_issue_id_concurrent_response_time` | Issuing 50 IDs at the same time takes under 5 s in total |
| PRF-003 | `test_validate_id_response_time` | Validating 100 IDs one by one: p50 under 50 ms, p95 under 200 ms |
| PRF-004 | `test_health_endpoint_response_time` | 50 health checks: p95 under 200 ms |
