---
description: >-
  Partner Management entities (partners, keys, access policies, requests), their
  lifecycles, and how staff onboard partners, rotate keys and change policies.
---

# Functional Specifications

## Entities

### Partner

A third party whose signatures OpenG2P modules need to verify and whose access
they need to check (see [Access policies](#access-policies)).

| Field | Notes |
| --- | --- |
| `partner_id` | Admin-supplied, unique, stable business key used to fetch keys (e.g. `PARTNER_G2P_BRIDGE`). Free text at onboarding, but no spaces or `/`, `?`, `#`, `%` (it is a URL path segment). |
| `name`, `org_name` | Display fields. |
| `description` | Free text captured at onboarding. |
| `jwks_url` | Optional well-known JWKS endpoint keys may be imported from, or read from (`keys_from_jwks_url`). Must be an `http(s)://` URL. |
| `keys_from_jwks_url` | When true, the partner's keys are read from `jwks_url` whenever they are fetched, in addition to its stored keys ([keys from a JWKS URL](#keys-from-a-jwks-url)). Set at onboarding. |
| `status` | One of `created`, `active`, `disabled` (`created` → `active` → `disabled`). |
| `created_by`, `approved_by` | Audit: staff identity behind each transition. |

### Partner key

| Field | Notes |
| --- | --- |
| `kid` | Key ID. Defaults to the key fingerprint when omitted. Same character rule as `partner_id`. |
| `algorithm` | One of `RS256`, `ES256`, `EdDSA` (case-sensitive). Optional on input: omitted means *auto-detect from the key*. A deployment can narrow the list with `crypto_allowed_algorithms`. |
| `public_key` | Canonical PEM (SubjectPublicKeyInfo), regardless of input format. |
| `key_fingerprint` | SHA-256 of the DER SPKI; used for dedup and display. |
| `status` | One of `pending`, `active`, `revoked` (never hard-deleted, for audit). |
| `not_before`, `not_after` | Optional validity window. |

`(partner_id, kid)` is unique. **Multiple active keys** are allowed per partner.

### Request

The admin-facing workflow record.

| Field | Notes |
| --- | --- |
| `request_type` | One of `onboarding`, `key_update`, `policy`. |
| `description` | Free text — e.g. the reason for a rotation. |
| `proposed_keys` | Normalised keys to activate on approval. |
| `revoke_kids` | Kids to revoke on approval. Each must be a current (non-revoked) key of the partner. |
| `proposed_policies` | Policies to activate on approval (onboarding or `policy` requests). |
| `revoke` | Policies to revoke on approval, by key: `{"data_controller": X}` or `{"use_case": Y}`. |
| `warnings` | For the approver to verify by hand: checks that could not run at submission (a [catalogue source](#catalogue-sources) or the Master Data Service was unreachable), and signing algorithms that match none of the partner's keys. |
| `status` | One of `created`, `approved`, `rejected` (`created` → `approved` / `rejected`). |
| `submitted_by`, `reviewed_by`, `review_notes` | Audit. |

### Allowed values in the admin UI

Every field with a fixed set of values is a select (or checkbox list) in the
admin portal, not free text, and the API rejects anything else:

| Screen | Field | Control | Allowed values |
| --- | --- | --- | --- |
| Onboard / Rotate keys | Algorithm (per key) | Select | *Auto-detect*, `RS256`, `ES256`, `EdDSA` |
| Rotate keys | Partner ID | Select (when not opened from a partner) | Existing partners |
| Rotate keys | Revoke existing keys | Checkbox list | The partner's current (non-revoked) keys |
| Onboard / Rotate keys | Import from JWKS URL | Checkbox | Enabled only when a JWKS URL is set |
| Approvals | Status filter | Buttons | All, `created`, `approved`, `rejected` |
| Approvals | Type filter | Select | All, `onboarding`, `key_update`, `policy` |
| Partners | Status filter | Select | All, `created`, `active`, `disabled` |
| Onboard / Add policy | Policy for | Select | *Registry*, *Use case* |
| Onboard / Add policy | Registry | Select + *Other…* (when [catalogue sources](#catalogue-sources) are configured) | The configured registries |
| Onboard / Add policy | Use case | Select + *Other…* (when a use_cases source is configured) | The source's use cases |
| Onboard / Add / Edit policy | Allowed scopes | Checkbox list (when the registry's catalogue source is configured) | The source's scopes |
| Onboard / Add / Edit policy | Purposes / Subject ID types | Checkbox list (when the [Master Data list](#master-data-datasets) loaded) | The list's active codes |
| Onboard / Add / Edit policy | Signing algorithms | Checkbox list, new policies pre-filled from the partner's keys | The key algorithms the deployment allows |
| Onboard / Add / Edit policy | Fetch type | Select | `oneshot`, `periodic` |

The portal reads these lists from `GET /metadata` (see [API Reference](api-reference.md#get-metadata)),
which builds them from the same enums the API validates against. Partner ID,
name, organisation, description and key ID stay free text; Partner ID and key ID
show the character rule as a hint. Rows stored before this validation existed
still load and display as-is.

## Lifecycles

### Partner status

```
                 approve onboarding request
   created ─────────────────────────────────▶ active
      │                                        │  ▲
      │ reject                          disable│  │enable
      ▼                                        ▼  │
  (stays created,                           disabled
   never served)
```

* **created** — onboarded, awaiting approval. Keys are **not** served.
* **active** — approved. Active, currently-valid keys are served.
* **disabled** — turned off. Key fetch returns *not available*.

### Key status

* **active** — served while its partner is active and the current time is within
  `[not_before, not_after]`.
* **revoked** — never served; retained for audit.

### Key rotation (overlap)

1. Admin files a `key_update` request adding `key-new` and (optionally) revoking
   `key-old`.
2. On approval, `key-new` becomes active. If `key-old` is not in `revoke_kids`
   it stays active too, so both verify during the cutover.
3. A later `key_update` (or the same one) revokes `key-old`. Callers pick up the
   change within the fetch cache window.

## Key material

* **Accepted on input:** PEM (SPKI or X.509 certificate) or a JSON Web Key.
* **Stored:** canonical SPKI PEM.
* **Served:** PEM (raw fetch) and JWK (JWKS view).
* **Algorithms:** `RS256`, `ES256` (P-256), `EdDSA` (Ed25519) — the union of what
  g2p-bridge and consent-manager verify.
* **Validation:** private keys are rejected, RSA below 2048 bits is rejected, a
  declared algorithm must match the key, and disallowed algorithms are rejected.

## Well-known population

If a partner publishes a JWKS endpoint, the admin can supply `jwks_url` and tick
*import*. The service fetches it **once** and stores the resulting keys against
`partner_id` + `kid`.

### Keys from a JWKS URL

Instead, a partner can be onboarded with `keys_from_jwks_url`: no key is needed at
onboarding, and the fetch APIs read the partner's keys from `jwks_url` when asked.

* **Cached:** each answer is reused for `jwks_live_cache_ttl` (300 s); while the URL
  fails, the last good keys are served for up to `jwks_live_stale_ttl` (6 h), then
  only the partner's stored keys (fail-closed when none).
* **Checked as at onboarding:** a key that would be refused (private, weak RSA,
  disallowed algorithm or curve) is skipped and logged.
* **Combined:** stored active keys are served too; a stored key wins over one from
  the URL with the same `kid`. The partner must still be `active`.
* **Use:** the partner rotates its own keys and can be onboarded before its URL
  answers, e.g. a service generating its key at install. The URL must be trusted as
  the partner's: whoever controls it controls the partner's keys.

### Partners onboarded at install

`bootstrap_partners` (Helm `staffPortalApi.bootstrapPartners`) lists partners, each
a `partner_id` and a `jwks_url`, that the staff API onboards when it starts: with
`keys_from_jwks_url`, no policy, raised and approved by the actor `bootstrap`. A
partner that already exists is left as it is. Policies are added by the admins as
for any partner.

## Access policies

An **access policy** says what a partner may ask for. Partner Management is the
one place policies are kept and approved; the modules that enforce them (for
example the Consent Manager and an Exchange's Composite) read them from PM's
partner API — see [Integration](integration.md).

### Two kinds of policy

Each policy has exactly one **key**, `data_controller` or `use_case`:

| Kind | Key | Grants | Used by |
| --- | --- | --- | --- |
| **Scope policy** | `data_controller`: the registry's data controller ID (e.g. `farmer-registry`) | `allowed_data_scopes` — the registry's scopes the partner may receive (required, non-empty) | The Consent Manager of that registry, for every consent and query from the partner |
| **Use-case policy** | `use_case`: one published use case as `name@major` (e.g. `loan-profile@1`) | That use case and its purpose; `allowed_data_scopes` and `allowed_purposes` must be empty | An Exchange's Composite, which passes the limits to its Consent Manager |

A partner of an Exchange has one use-case policy per use case, so subject ID
types, algorithms and limits are set per use case. A use-case policy has no
purposes: granting a use case grants its purpose. A request that gives purposes
for a use-case policy is refused (`400`, `G2P-REQ-102`); an empty list is accepted
and stored as `[]`, and `GET /policies` serves `"allowed_purposes": []` for every
use-case policy.

### Fields

| Field | Meaning |
| --- | --- |
| `allowed_purposes` | Scope policies only: purposes the partner may ask consent for. Empty = any. Codes of `CONSENT_PURPOSE` when its [Master Data list](#master-data-datasets) is configured. Always empty for a use-case policy. |
| `allowed_subject_id_types` | ID types the partner may identify a person by. Empty = any. Codes of `SUBJECT_ID_TYPE` when configured. |
| `allowed_signing_algs` | Algorithms the partner may sign with. At least one, from PM's key algorithms (`EdDSA`, `ES256`, `RS256`) as narrowed by `crypto_allowed_algorithms`. Default `EdDSA`, `ES256`. One that matches none of the partner's active (or, on onboarding, proposed) keys is accepted with a warning. |
| `max_validity_duration` | Longest consent the partner may ask for (ISO-8601, e.g. `P1Y`). Empty = no limit. |
| `fetch_type` | `oneshot` (default) or `periodic`. |
| `max_fetch_frequency` | How often a periodic partner may fetch (ISO-8601). Optional. |
| `data_life` | How long the partner may keep the data (ISO-8601, e.g. `P30D`). Optional. |
| `allow_assisted_confirmation` | `true` = the partner's staff may take consents by assisted confirmation in the Consent Manager's Partner Consent Portal (national-ID login, one "I agree" and the signed form uploaded; no approver checks it). On a scope policy, every registry of the request must allow it; at the Exchange, on the use-case policy (the Composite passes it in the consent template). Default `true` for a new policy. |
| `allow_partner_consents` | `true` = the partner may present consents it collected and signed itself; the Consent Manager accepts them (it can verify only the partner's signature, not that the person agreed). Default `false`: such consents are refused. |

Lists are trimmed and blanks and duplicates dropped; durations must be longer
than zero. Each stored version also records the request that proposed it,
`created_by`, `approved_by`, `created_at` and `effective_from` (the approval time).

### Versions and statuses

A partner has at most one policy per key (one per registry, one per use case).
Each change creates a new **version** (1, 2, …) of that key, with its own `id`:

| Status | Meaning |
| --- | --- |
| `pending` | Proposed by an open request. Not served. |
| `active` | Approved and served. At most one per (partner, key). |
| `superseded` | Replaced by a newer approved version. |
| `rejected` | Its request was rejected. |
| `revoked` | Withdrawn by an approved policy request; nothing replaces it. |

There is **at most one pending change** per (partner, key); other keys can change
meanwhile. Versions are never deleted.

### Changing policies

Policies change only through requests, approved like any other request (role
`partner_manager`; the same person may raise and approve):

* **Onboarding request** — may carry initial policies, any mix of registries and
  use cases (at most one per key). On approval the partner, its keys and each policy (version 1)
  become active.
* **Policy request** (`policy`) — for an approved (`active`) partner. Proposes
  new versions and/or revokes policies by key. Rules:
  * a partner still in `created` gets its policies through its onboarding
    request; a `disabled` partner must be enabled first;
  * propose or revoke at least one policy;
  * the same key cannot be both changed and revoked;
  * a key with a change already pending is refused
    (`PM-POLICY-409`: approve or reject that request first);
  * only an active policy can be revoked.

On approval each proposed version becomes `active` (the previous one
`superseded`) and each revoked policy `revoked`; on rejection the proposed
versions become `rejected`. Every step is audited (`policy.requested`,
`policy.approved`, `policy.rejected`, `policy.revoked`). API details:
[API Reference](api-reference.md).

### Catalogue sources

Optionally, PM is told where the choices for a policy come from
(`catalogue_sources`, see [Deployment](deployment.md#catalogue-sources)):

* a **scopes** source per registry: its data controller and its data scope
  catalogue (`GET /partner/data_scopes` on the registry's partner API);
* a **use_cases** source per exchange: its published use cases
  (`GET /composite/v1/use-cases` on the Composite).

PM reads each source server to server (an unsigned GET, which registries allow by default; PM has no signing key),
caches it (`catalogue_cache_ttl`, default 300 s) and serves them to the staff
portal (`GET /catalogue`). Retired scopes are not offered.

With sources configured:

* **The portal** offers the configured registries as the data controller (plus
  *Other…* for one without a source) and its scopes as a checkbox list, and the
  source's use cases as a select, with their labels and descriptions (a use case
  also with its purpose, shown for information). A source that cannot be read shows its
  error and the field falls back to free text.
* **Requests are checked** (onboarding and policy): every scope of a scope policy
  whose data controller has a source, and the use case of a use-case policy
  when a use_cases source exists, must be in the catalogue, else `400
  PM-POLICY-400` naming the unknown ones. A data controller with no source is not
  checked.
* **An unreachable source does not block a request.** Approval is a human check,
  so the request is accepted and carries a `warnings` entry naming what could not
  be checked; the request page shows it to the approver.

With no sources (the default), scopes and use cases are free text and not
checked.

### Master Data datasets

Purposes and subject ID types come from the country's datasets in the Master
Data Service (MDS): `CONSENT_PURPOSE` and `SUBJECT_ID_TYPE` by default
(`mds_purpose_list_code`, `mds_subject_id_type_list_code`; see
[Deployment](deployment.md#master-data-datasets)). PM reads the latest version
of each (`POST /catalogue/get_list_values`) with a client-credentials token of its
own Keycloak client: a service account, not the staff user's token, so a user's
data policies cannot narrow the shared cache (`mds_cache_ttl`, default 300 s).
They appear in `GET /catalogue` as `purposes` and `subject_id_types` sources.

* **List loaded**: the portal shows a checklist; requests naming other codes
  (retired ones included) get `400 PM-POLICY-400`.
* **MDS unreachable**: free text; the request is accepted with a `warnings` entry.
* **List not in the country's pack** (`G2P-CAT-404`): free text, not checked, a
  short note in the portal.

Nothing at run time depends on MDS: key and policy fetch never call it.

### Partner ID convention

Modules identify the calling partner by its audience / DCI `sender_id` and map
it to the PM partner by convention: upper-case, `-` → `_`, prefix `PARTNER_`
(`bank-a` → `PARTNER_BANK_A`). Onboard partners in PM under that ID. There is no
per-partner override.

### In the staff portal

Step by step: [Creating and Changing Policies](creating-and-changing-policies.md).

## Audit trail

Every material change is recorded twice (see Technical Architecture → Auditability):

* **Locally**, in an append-only `pm_audit_events` ledger written atomically with
  the change — actor, timestamp, action, entity, request id, before→after summary.
  Actions: `partner.created/approved/rejected/disabled/enabled`,
  `key.added/revoked`, `policy.requested/approved/rejected/revoked`,
  `request.submitted/approved/rejected`. Surfaced as a
  per-partner **History** in the admin UI.
* **Centrally**, shipped to the platform Audit Manager (config-gated,
  non-blocking) for the long-term, cross-platform forensic trail.

## Fail-closed guarantees

* Unknown partner, non-active partner, and partner-with-no-valid-keys all return
  the **same** `404 not available`, so callers cannot enumerate partner state.
* Disabling a partner removes its keys from the fetch/JWKS views immediately
  (bounded by the caller-side cache TTL).
* The same rule applies to policies: an unknown or non-active partner, or one
  with no matching active policy, returns the same `404` (`PM-POLICY-404`), and
  callers deny.
