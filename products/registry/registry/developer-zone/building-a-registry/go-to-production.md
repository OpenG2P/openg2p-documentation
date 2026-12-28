---
description: >-
  Phase 3 — install your registry empty, with the real country pack and every
  demo switch off.
---

# Phase 3 — Go to production

A production registry is **the same artifacts as your sandbox, installed empty**.
You do not build anything different. You install with every demo switch off, a
real country pack, and pinned versions.

{% hint style="danger" %}
**Never promote a sandbox namespace to production.** Demo records cannot be
cleanly separated from real registrants afterwards. Install fresh.
{% endhint %}

## 1. Pin a frozen version

Sandboxes may use development builds. Production must not: they are not releases.

Use a **released version** (three numbers, with no `-develop` or `-rc` suffix) for your registry chart, and pin the
platform deliberately:

```bash
./scripts/bump-rp-version.sh -n            # preview the latest safe platform version
./scripts/bump-rp-version.sh <version>     # pin it in Dockerfiles + chart together
```

Then release your own registry version, and record both. Which platform version
you shipped on is the first question any later investigation asks.

Rules: [Helm & Docker versioning and CI](../../../../../releases/helm-docker-versioning-and-ci/README.md)

## 2. Load the real country pack

Same mechanism as the sandbox, different content — the real administrative
hierarchy and datasets, and **no sample people**:

```yaml
geoSeed:
  countryPack: <real pack>
  load:
    geo: true            # the real hierarchy
    codelists: true      # KEEP: configuration, not demo data — dropdowns read these
    samples: false       # no demo people in production
  domains: []            # the domain lists your registries need, e.g. [agriculture]
```

{% hint style="warning" %}
Load the hierarchy and datasets **before** the registry. Records reference
administrative units and codes; if either arrives later, existing records point at
nothing — maps stay empty and coded fields show no value.
{% endhint %}

## 3. Turn every demo switch off

The single most important step on this page.

```yaml
registry:
  dbSeed:
    enabled: true            # KEEP: metadata seeding is required
    loadSampleData: false    # no demo records
    loadImages: false        # no demo photos
  sanity:
    enabled: true            # smoke checks; create nothing
  dashboards:
    enabled: true            # if your chart ships dashboards
analytics:
  bulkSample:
    enabled: false           # no invented records (only if your chart has a generator)
  reportingViews:
    enabled: true            # KEEP: dashboards read these
```

{% hint style="danger" %}
These are load-bearing and must stay **on**:

* **`dbSeed.enabled`** — without the metadata SQL you have tables but no
  registers or screens. It creates no registrant data. (Datasets are not part of
  it — they come from Master Data; see step 2.)
* **`dbSeed.enabled`** also uploads the DCI templates to the object store (there
  is no separate switch). Without them every record fails to render, and a DCI
  search returns an empty `200` rather than an error.
{% endhint %}

## 4. Keep the enforcement gates on

They default to on. Turning either off silently opens real PII egress — the only
outward signal is a field in the DCI response header.

| Setting | Keep | What off means |
|---|---|---|
| `global.partnerSignatureValidationEnabled` | `true` | The `signature` field is required but never inspected — any string passes |
| `global.consentEnforcementEnabled` | `true` | Consent Manager is never called; records return **unclamped**, every field to any caller |

Detail: [Partner APIs](../../design/partner-apis.md)

One more to know: anyone who can reach the partner API can read the registry's data scope list (field names, never records), because Partner Management reads it without a signature ([who can read the scope list](../../design/data-scopes.md#who-can-read-the-scope-list)).

## 5. Point at the production commons

The registry reaches every shared service by URL. Set these to your production
instances — not the sandbox's:

```yaml
global:
  registryHostname: <your production host>
  postgresqlHost: ...
  keycloakBaseUrl: ...
  partnerManagementApiUrl: ...
  consentManagerUrl: ...
  aweBaseUrl: ...
  auditManagerUrl: ...
  # S3 object store at its public host: browsers open the document
  # links signed for it. Defaults match commons-base's garage.<baseDomain>.
  s3ServiceName: 'garage.{{ tpl .Values.global.baseDomain $ }}'
  s3Port: "443"
  s3Secure: true
  s3Secret: commons-s3
```

{% hint style="warning" %}
Confirm the commons release is at a version compatible with your platform pin.
A registry that references a secret key its commons has not yet created fails
with `CreateContainerConfigError` at pod start — upgrade commons first.
{% endhint %}

## 6. Install and verify

```bash
helm repo add openg2p https://openg2p.github.io/openg2p-helm
helm repo update
helm install <release> openg2p/openg2p-<domain>-registry \
  --namespace <namespace> --create-namespace \
  --version <released-version> \
  -f production-values.yaml
```

Install the **published** chart. Installing from the folder in your repository ignores
`--version` and does not use your released images.

Then verify **emptiness as well as function**:

| Check | Expected |
|---|---|
| Registers, tabs and sections render | Metadata seeded |
| Record search returns **nothing** | No demo data — this is the point |
| Staff sign-in works; `admin`'s password changed; no demo staff users (`alex.carter`…) | Keycloak. Demo users come only with sample data |
| Dashboards render (empty until real data) | Reporting views exist |
| A DCI search without consent (and none held by the Consent Manager) is **rejected** | Enforcement gates on |

## 7. Before you hand over

* [ ] **Rotate every default credential** — the staff user `admin` (created by
      commons-base with password `admin`), the Superset service account, any
      generated secret you did not supply.
* [ ] **Change or disable the demo field agent.** The chart creates a user `agent` in
      the Keycloak `agent` realm, with the password in `global.agentUserPassword`. Set
      it before the first install: changing the setting later does not change an
      existing user's password. If demo staff users were ever loaded, remove them too
      (`global.aweApproverUserPassword`).
* [ ] **Set up the approval policies in AWE** under your registry's policy keys,
      with the country's approvers: production loads none
      ([Approval policies and demo staff](../../deployment/country-data-and-seeding.md#approval-policies-and-demo-staff)).
* [ ] **Back-ups configured and a restore rehearsed** —
      [Backups](../../../../../operations/deployment/backups/README.md).
      An untested restore is not a back-up.
* [ ] **Record the version pair** — your registry version *and* the platform
      version it was built on.
* [ ] **Know how you will upgrade.** Seeding is re-runnable, so a chart upgrade
      re-applies metadata; `loadSampleData` must stay off. See
      [Changing a live registry](#changing-a-live-registry).
* [ ] **Decide who owns the country pack.** Administrative hierarchies change;
      someone must own updating MDS.

## Changing a live registry

Once real records exist, a new version of your registry has to bring the installed
database along. Some of that is automatic, and some is not:

| Change | What you need to do |
|---|---|
| **New register** | Nothing extra. Its tables are created when the API starts |
| **New field** | Add the column to the model (its mixin, so history and intake get it too), the schema and the section, with its translation. **An existing table does not get the column by itself**: add it at startup, as `add_missing_columns` does in the Farmer Registry's [`app.py`](https://github.com/OpenG2P/farmer-registry/blob/develop/farmer-extension/src/openg2p_registry_farmer_extension/app.py) |
| **Changed column type** | Convert the existing values yourself at startup. `convert_land_size_to_numeric` in the same file is an example |
| **Changed screens, labels or settings** | Seed SQL with `ON CONFLICT … DO UPDATE`. It also overwrites changes made to those rows in the Staff Portal |
| **Removed or corrected metadata** | A file in `meta_data/zz-upgrades/`, which runs after all other metadata. It must be safe to run again. See the [Farmer Registry's](https://github.com/OpenG2P/farmer-registry/tree/develop/farmer-extension/src/openg2p_registry_farmer_extension/meta_data/zz-upgrades) |

Before upgrading production, take a back-up and try the upgrade on a copy that has data
in it. A fresh install does not show these problems. Afterwards, read the db-seed log:
the Job succeeds even when a statement fails
([why](contracts-that-fail-silently.md#id-6.-seed-sql-runs-with-on_error_stop-0)).

## Sandbox and production, side by side

| | Sandbox | Production |
|---|---|---|
| Version | Development build | Released version |
| Country pack | Sample pack, samples on | Real hierarchy, samples off |
| Sample data | On | **Off** |
| Bulk data, if your registry has it | On | **Off** |
| Metadata seeding | On | **On** |
| DCI templates | On | **On** |
| Enforcement gates | On | **On** |
| Credentials | Defaults fine | **All rotated** |
| Back-ups | Not needed | **Required and rehearsed** |
