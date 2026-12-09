---
description: >-
  How a registry is installed: the single Helm chart and a domain registry's
  chart, the images, the hostnames, and the Kubernetes Jobs an install runs.
---

# Deployment

{% hint style="info" %}
**Source:** [github.com/OpenG2P/registry-platform](https://github.com/OpenG2P/registry-platform) (`helm/openg2p-registry`)
{% endhint %}

This section explains how a registry is deployed: the chart you install, the images it runs, its hostnames, and the Jobs that set it up. How the platform is extended into a domain registry is in [Extension](../extension/README.md).

## The single Helm chart

There is **one** chart, `openg2p-registry` (`registry-platform/helm/openg2p-registry`), published to the OpenG2P Helm repository — [`openg2p.github.io/openg2p-helm`](https://openg2p.github.io/openg2p-helm). It deploys **any** registry:

* installed with **no overlay**, it runs the **reference registry**;
* a domain registry wraps it in a thin chart of its own (see [Domain registry charts](#domain-registry-charts)).

There is no per-registry chart copy — the templates live once, here.

## Domain registry charts

A domain registry (for example the [Farmer Registry](../../farmer-registry/) or the [Crop Sown Registry](../../crop-sown-registry/)) ships a thin chart of its own. Developers read the chart itself; these are the points that are not obvious from it.

* **A wrapper, not a copy.** The chart declares `openg2p-registry` as a pinned dependency with the alias `registry`, and supplies a values overlay: the registry variant, its own images, and its defaults. It adds templates only for things the platform has no concept of (for example a registry's own dashboards). The wrapper exists so the registry has its own catalogue entry, name and version line in Rancher.
* **Two kinds of value.** In a values file, platform settings sit under `registry.*` (the subchart's values). Shared settings sit under `global.*`, which Helm passes to the subchart unchanged. So `dbSeed.loadSampleData` on the platform chart is `registry.dbSeed.loadSampleData` on a domain chart.
*   **The Rancher form is inherited.** Rancher reads `questions.yaml` only from the root chart, never from a subchart. So the wrapper keeps no `questions.yaml` in git. At packaging time CI generates it from the pinned platform chart (the `chart-inherit-questions` input of the build workflow, which runs `inherit-questions.sh` in `openg2p-packaging`):

    * every platform question is prefixed with `registry.`; `global.*` questions keep their names;
    * each default is taken from the wrapper's own values first, then the platform's, so the form shows the registry's images and switches (a blank boolean would submit as false);
    * questions for keys only the wrapper has go in its `questions.own.yaml`, which CI appends unchanged.

    The form therefore always matches the pinned platform version. A wrapper can change a platform question's default (in its values) and add questions, but cannot drop one: every platform question is on its form, including those for features the registry does not use.
* **One platform version, in two places.** The platform version is pinned as `RP_VERSION` in each Dockerfile (the base image tag) and as the `openg2p-registry` dependency version in `Chart.yaml`. The two always move together, with the registry's `scripts/bump-rp-version.sh`: `-n` shows the newest version published as both chart and images, `<version>` pins that version in both places. A CI check (`test/test_rp_pin_lockstep.py`) fails the build if the two drift.
* **Two version lines.** The registry's own chart and images share one version, stamped by CI on every commit. The platform version moves only when it is bumped as above.
* **Several registries in one namespace.** Names that would collide (the Keycloak staff client, the keymanager app-id, the AWE callback secret) derive from the release name, so two registries can share a namespace.

## The images

All images are published to Docker Hub under `openg2p/`, built and versioned together (see [Versioning & CI](../extension/packaging-and-reference-registry.md#versioning-and-ci)).

| Image                           | Contents                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| `openg2p-registry-staff-api`    | core + staff portal API + reference extension                                        |
| `openg2p-registry-partner-api`  | core + partner API + reference extension                                             |
| `openg2p-registry-bene-api`     | core + beneficiary portal API + reference extension                                  |
| `openg2p-registry-celery`       | core + celery worker & beat + reference extension (role via `CELERY_APP`)            |
| `openg2p-registry-db-seed`      | postgres-client + seeding machinery + `openg2p-data` + the reference registry's seed |
| `openg2p-registry-staff-ui`     | Next.js Staff Portal UI                                                              |
| `openg2p-registry-agent-portal-api` | core + Agent Portal API + reference extension                                    |
| `openg2p-registry-agent-ui`     | Next.js Agent Portal UI                                                              |
| `openg2p-registry-sanity-tests` | the sanity/e2e suite (see [Testing](testing-and-sanity-suite.md))                    |

Dockerfiles are in `registry-platform/docker/*` (and `ui/staff-ui/Dockerfile`, `ui/agent-ui/Dockerfile`). The two UI images serve the reference registry: each domain registry builds its own Staff Portal and Agent Portal UI images from this source plus its overrides (see [UI Extendability](../design/ui-engineering-design/ui-extendability.md)).

The API/celery images install the platform packages from **this repo's own working tree** — this repo _is_ the platform — so there is no `REGISTRY_PLATFORM_REF`; only the external `openg2p-fastapi-common` / `iam-service` libraries are pulled by git ref.

## Hostnames

A hostname a person opens has a plain name; a hostname a program calls ends in `-api`. The staff portal is the release's own hostname (**Registry Hostname**, `global.registryHostname`, default `<release>.<Base Domain>`). Each API's hostname is the registry hostname with `-<api>-api` after its first label, so it stays one DNS label and a `*.<Base Domain>` wildcard certificate covers it. With the release `fr` and Base Domain `trial.openg2p.org`:

| Hostname | Serves | Called by |
| --- | --- | --- |
| `fr.trial.openg2p.org` | The staff portal | Staff, in the browser |
| `fr-staff-api.trial.openg2p.org` | The staff portal's API | AWE, posting approval decisions (`/awe/webhooks/decision`); IAM, reading register fields for data policies; the browser, sent back by eSignet after registrant authentication (`/registrant-auth/callback`) |
| `fr-partner-api.trial.openg2p.org` | The partner API | Partners and the Exchange's Composite (`/dci/registry/sync/search`), data sources (`/partner/ingest_data`) |
| `fr-idgenerator-api.trial.openg2p.org` | The ID generator | Administrators. The registry itself calls it inside the cluster |
| `fr-bene-api.trial.openg2p.org` | The beneficiary portal API | Only when installed |
| `fr-agent-api.trial.openg2p.org` | The Agent Portal API | Only with `agentPortalApi.enabled` |
| `fr-agent.trial.openg2p.org` | The Agent Portal | Field agents, in the browser. Only with `agentPortalUi.enabled` |

* The staff portal does not call `fr-staff-api` from the browser: its server calls the staff API inside the cluster (`http://<release>-staff-portal-api`).
* The Agent Portal's hostname (**Agent Portal Hostname**) is a plain `<release>-agent.<Base Domain>`: field agents type it. The redirect URIs of the Keycloak `agent-portal` client are set by Commons Services, from its own **Agent Portal Hostname** (`global.agentPortalHostname`).
* Changing **Registry Hostname** moves every API with it: `farmers.moa.gov.et` gives `farmers-staff-api.moa.gov.et`, `farmers-partner-api.moa.gov.et` and so on.
* An API hostname opened in a browser answers `{"errors":[{"code":"G2P-REQ-404","message":"Not Found"}]}`. That is expected, not an IAM or login fault: the API has nothing at `/`. `/ping` answers, and `/docs` lists its endpoints.

### Upgrading from the old names

Registry Platform versions before this convention named the APIs with a prefix: `staff-fr…`, `partner-fr…`, `idgenerator-fr…`, `bene-fr…`, `agent-fr…`. A registry keeps the old names until its platform pin moves past them. On that upgrade:

* **Updated by the install:** the AWE callback (db-seed), the IAM application's API URL (iam-register), and, with VC issuance on, the eSignet client's redirect URI and the stored callback (the registrant-auth bootstrap Job).
* **Updated by hand, at the same time:** whatever calls the partner API from outside the release. In the Agri Stack, that is the Composite's **Farmer Registry Search URL** and **Crop Sown Registry Search URL** ([Exchange](../../../../open-agri-stack/deployment/exchange.md#composite)); also any partner or data source configured with the old partner URL.
* **Approvals in progress:** AWE stores each request's callback URL when the request is raised, so a request raised before the upgrade and decided after it calls back the old hostname, which no longer exists. Upgrade when no approvals are pending.

## Kubernetes Jobs

An install creates the registry's Deployments, StatefulSets and Services, and a set of Kubernetes **Jobs** that prepare everything around them: databases, logins, metadata, tests and reports. The Jobs differ by registry: the platform chart defines most of them and each registry's settings turn some on or off, and a registry's own chart can add Jobs of its own.

**How they run.**

* **At once:** regular Jobs, created with the rest of the release. The registry's pods wait for the databases they create.
* **Hooks:** Helm runs them after the release is applied, on every install and upgrade, one at a time in order of **weight**. It waits for each to finish and stops at the first that fails: the later Jobs are then never created. A missing Job therefore means an earlier one failed.
* **CronJob:** runs on a schedule.

A Job whose name ends in the release revision (`-<revision>`, and a short hash for `keycloak-init`) is a new Job on every upgrade. A hook Job is deleted and created again on every run; its finished pod is kept, so its log stays readable.

**The Jobs.** Columns: Farmer (FR), Crop Sown (CSR), Agents (AR), Livestock (LSR), National Social (NSR) and Disability (DR) Registries. ✓ on by default; **opt** only when its setting is on; — never. `<r>` is the release name. The National Social and Disability Registries pin an earlier platform version (`0.0.0-develop.625`); their differences are noted.

| Job | Runs | Purpose | FR | CSR | AR | LSR | NSR | DR |
| --- | --- | --- | :-: | :-: | :-: | :-: | :-: | :-: |
| `<r>-postgres-init-<r>` | At once | Creates the registry's database and its user, the password in a Secret | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-idgen-pg-init-<r>-idgenerator` | At once | Database of the ID generator, which issues the functional IDs (e.g. `FR-0007`) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-connector-postgres-init-<r>-connector` | At once | Database of the Registry Connector, which pushes records to subscribers | ✓ | ✓ | ✓ | ✓ | — | — |
| `<r>-keycloak-init-…` | At once | The registry's Keycloak clients, roles and demo users; the client secrets in Secrets | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-registry-iam-register-<revision>` | At once (NSR, DR: hook 5) | Registers the staff portal's tile, roles and permissions in IAM. A failure does not fail the release, but staff get no tile or permissions | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-db-seed` | Hook 10 | Registers, forms and other metadata, data scopes, approval policies in AWE, the sample data (**Load Sample Data**), and the registry's upgrade scripts. Waits for the database, the APIs and, when on, AWE | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-sanity-pm-seed` | Hook 11 | The sanity tests' partner, key and policy in Partner Management (`sanity.runE2e`). Best effort: never fails the release | — | — | — | — | opt | opt |
| `<r>-sanity-data-seed` | Hook 13 | The sanity tests' own record, Keycloak user and approver role (`sanity.runE2e`) | — | — | — | — | opt | opt |
| `<r>-registrant-auth-bootstrap` | Hook 15 | Registers the registry in eSignet for the registrant's national-ID login (credential issuance), its client key kept in a Secret | ✓ | opt | opt | opt | opt | opt |
| `<r>-agent-vc-register` | Hook 16 | The credential's configuration in Inji Certify, for credentials agents issue. Safe to re-run | ✓ | opt | opt | opt | opt | opt |
| `<r>-activity-samples` | Hook 20 | Sample activity records (e.g. crop seasons). **Fails the release** if any cannot be loaded, e.g. a code missing from a Master Data list | — | opt | opt | opt | — | — |
| `<r>-sanity` | Hook 25 | The sanity tests: the APIs answer and DCI search works (with `sanity.runE2e`, the signed round trip too). Fails the release when a test fails ([Testing](testing-and-sanity-suite.md)) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<r>-<r>-bulk-sample` | Hook 40 | Bulk invented records for load tests and dashboards. Never for production | — | — | — | — | ✓ | — |
| `<r>-<r>-reporting-views` | Hook 45 | Builds the reporting views the dashboards read | ✓ | — | — | — | ✓ | ✓ |
| `<r>-dashboards` | Hook 50 | Imports the Superset dashboards. Skipped when Superset is not installed (unless `dashboards.superset.required`). NSR and DR: `<r>-<r>-dashboards`, from their own chart | ✓ | — | — | ✓ | ✓ | ✓ |
| `<r>-<r>-reporting-views-refresh` | CronJob, hourly | Refreshes the reporting views | ✓ | — | — | — | ✓ | ✓ |

The order of the seeding steps inside `db-seed` is in [Country data & seeding](country-data-and-seeding.md#what-runs-in-what-order).

**When a Job fails.** Open **Workloads → Jobs** (or `kubectl get jobs -n <namespace>`) and read the failed Job's pod log. Most failures are a service it waits for: the commons database or Keycloak for the init Jobs, IAM for `iam-register`, AWE or Master Data for `db-seed`, eSignet for `registrant-auth-bootstrap`, Inji Certify for `agent-vc-register`. Fix the cause and upgrade the release again: every Job is safe to run again.

## A successful install

An install has succeeded when both hold:

1. Rancher shows the app **Deployed** (or `helm status` shows `deployed`);
2. every Job of the release shows **1/1** completions in **Workloads → Jobs**.

**Deployed** alone is not enough: Helm marks the release deployed once its resources are applied and the hooks have run within the timeout, and a regular Job (such as `iam-register`) can still be failing. A first install pulls every image and runs every hook, so give it time: in Rancher set **Timeout** to 1200 seconds (its default, 600, is often too short).

## In this section

* [Country data & seeding](country-data-and-seeding.md): what the registry reads from Master Data, the seeding switches, and what `db-seed` loads.
* [Testing & the sanity suite](testing-and-sanity-suite.md): the tests the `sanity` Job runs.
