---
description: >-
  Phase 1 — from an empty repository to published images and a Helm chart for
  your own registry.
---

# Phase 1 — Build your registry

Eight steps, in order. No cluster is needed until step 8.

Keep [Anatomy of an extension](anatomy-of-an-extension.md) open alongside this — it says what goes in each folder; this says what to do.

{% hint style="info" %}
**Copy, don't invent.** Use the [Farmer Registry, `develop` branch](https://github.com/OpenG2P/farmer-registry/tree/develop) as your reference. It is kept up to date with the platform and uses most of its features, so nearly every step below has a working example there. Look at another registry only for what Farmer does not show:

* **Activities rather than records** (visits, sowing, training): [Crop Sown Registry](https://github.com/OpenG2P/crop-sown-registry).
* **One register, no household:** [Disability Registry](https://github.com/OpenG2P/disability-registry).
* **Partners updating existing records:** [National Social Registry](https://github.com/OpenG2P/national-social-registry) (`incoming_model_register_semantic_patterns.sql`).
{% endhint %}

{% hint style="success" %}
**Every step ends with a `Done when` block.** It is a short list of commands that exit non-zero on failure and touch nothing. Run them before moving on.

They exist so this page works two ways: a person reads the prose and uses the block as a checklist; an automated agent can execute the blocks directly and treat a non-zero exit as "this step is not finished". Substitute your slug for `<domain>` throughout — it is the only variable in the page.
{% endhint %}

## 1. Decide your registers

Write this down before touching code — it drives everything after it.

1. **List your registers.** A register is a top-level entity a staff user searches for and raises change requests against (Farmer, Individual, Household). Things that only ever hang off a register — a land parcel, a crop — are **sub-registers**, not registers.
2. **Give each a mnemonic** — one CamelCase word (`Farmer`, `IndividualLand`). It becomes the class-name suffix and the DCI `reg_type`. Changing it later means touching code, SQL and templates.
3. **Freeze a UUID per register** now. Metadata rows reference each other by these.
4. **List the fields per register**, marking which are datasets (dropdowns) and which are free text. For each dataset, note the **Master Data list** it uses (its `attribute_id` in the country pack) — if the pack does not carry it, it is added to the pack, not to your extension.
5. **Decide which registers mint functional IDs.** Only those get `functional_id_generation_required = TRUE`, an ID pool in the chart (`registry.idgenerator.idGenerator.appConfig.idTypes.<mnemonic-lowercase>`) and a branch in `id_generator/`. Sub-registers reached through a parent normally need none of the three.

Recording things that *happen*, such as visits or sowings, rather than facts about a person? That is an [activity register](../../features/activity-register.md). It is built differently: [Activity Register Design](../../design/activity-register.md).

A single-register registry is a perfectly good shape — do not add a household register because the worked examples have one. Unsure whether something is a register: [Registry vs Register](concepts/registry-vs-register.md).

**Done when** you can fill in this table for your domain, because every later step reads from it:

| Mnemonic | `register_purpose` | `master_register_id` | Mints functional IDs | Frozen UUID       |
| -------- | ------------------ | -------------------- | -------------------- | ----------------- |
| `Farmer` | `REGISTER`         | `NULL`               | yes                  | `a0000000-…-0001` |
| `Land`   | `TABLE`            | the Farmer UUID      | no                   | `b0000000-…-0010` |
| `Score`  | `CORE_TABLE`       | the master UUID      | no                   | `c0000000-…-0001` |

## 2. Create the repository

```
<domain>-registry/
├── <domain>-extension/
├── docker/
├── helm/openg2p-<domain>-registry/
├── test/
├── scripts/
└── .github/workflows/
```

Copy the Farmer Registry's extension, from its `develop` branch, as your starting point:

```bash
git clone -b develop https://github.com/OpenG2P/farmer-registry
mkdir -p <domain>-registry
cp -r farmer-registry/farmer-extension <domain>-registry/<domain>-extension
cd <domain>-registry
mv <domain>-extension/src/openg2p_registry_farmer_extension \
   <domain>-extension/src/openg2p_registry_<domain>_extension
```

Then make it yours:

* **Rename the package** in `pyproject.toml` (`name` and the `[tool.hatch.version]` path), and set `__variant__` in `__init__.py`.
* **Delete what only the Farmer Registry needs:** `tests/`, and `meta_data/zz-upgrades/`, which corrects older Farmer installs. In `app.py`, remove `convert_land_size_to_numeric` and its calls. Keep `add_missing_columns`: you will need it once your registry is live ([Changing a live registry](go-to-production.md#changing-a-live-registry)).
* **Replace the farmer domain** (models, schemas, services, metadata, templates) with your own in step 3. Use the farmer files as the pattern, and remove each one as yours takes its place.

{% hint style="info" %}
The platform repository also has a `reference-extension`. It is there so the platform's own images can run; do not start from it. It has fewer features and is not kept as current as the Farmer Registry.
{% endhint %}

{% hint style="danger" %}
Do **not** add a `[tool.hatch.build.targets.wheel.sources]` alias onto `openg2p_registry_extensions`. The package must install under its own name; the platform finds it through `REGISTRY_EXTENSION_MODULE`. See [Extensions Contract](concepts/registry-extensions/extensions-contract.md#the-module-alias).
{% endhint %}

{% hint style="warning" %}
Write `<domain>-extension/README.md` now. `pyproject.toml` declares `readme = "README.md"`, and a missing file fails the **Docker build** in step 4 with `OSError: Readme file does not exist` — a long way from the cause.
{% endhint %}

**Everything derives from one slug.** `<domain>` is the repo name, the Python package, the image names, the chart, and the registry variant — pick it once and use it everywhere: repository `<domain>-registry`, chart `openg2p-<domain>-registry`, images `openg2p-<domain>-registry-<name>`. This is the OpenG2P naming convention for any service; see [Creating a New Platform Service](../../../../../platform/platform-services/creating-a-new-service.md) for the full set of conventions a registry inherits.

**Done when:**

```bash
test -f <domain>-extension/pyproject.toml
test -f <domain>-extension/README.md          # required by pyproject
test -d <domain>-extension/src/openg2p_registry_<domain>_extension
! grep -q "wheel.sources" <domain>-extension/pyproject.toml   # no alias
! grep -rq "openg2p_registry_farmer_extension" <domain>-extension   # rename complete
```

## 3. Write the domain

In `src/openg2p_registry_<domain>_extension/`:

1. **`register_domain/models/`** — one file per register. Each declares the register table, its `history` twin and its `intake_form` twin, inheriting the platform base classes. Put enums in `enums.py`.
2. **`register_domain/schemas/`** — a Pydantic mirror per model.
3. **`register_domain/services/`** — `G2PRegisterDomainService{Mnemonic}` per register.
4. **`register_domain/id_generator/`** — returns the prefix/suffix for each register that mints functional IDs. It branches on the **lowercased mnemonic**, and those branches must match the ID pools you declare in the chart — see [Functional-ID pools](build-your-registry.md#functional-id-pools) in step 5.
5. **`meta_data/register-metadata/`** — the seed SQL, in this order: register definitions → sections → schemas → UI tabs → tab-sections → intake equivalents.
6. **`meta_data/registry-inbound-message-rules/`** — partner-ingest seed, applied with the other `meta_data/` SQL: `incoming_model_key_paths`, `incoming_model_semantic_patterns` (intake form for ADD, section for UPDATE), `incoming_model_register_semantic_patterns` (pass 1: register + `key_path_for_record_identifier`), `incoming_templates`. Forgetting the register-pattern rows means every partner ingest for that data model is an ADD. See [Partner-ingest classification](anatomy-of-an-extension.md#partner-ingest-classification) and [Ingestion pipeline](../../design/ingestion-pipeline.md).
7. **Dropdowns** — bind each coded field to its Master Data list in the section JSON (`widget-data-source` with an `attribute_id`). The extension ships **no dataset SQL**; the options come from Master Data live. See [Contracts that fail silently §8](contracts-that-fail-silently.md#id-8.-datasets-and-enums-must-agree).
8. **Section screens** — each section's `section_ui_schema` JSON lists its panels and fields. This is most of the metadata work. Copy a similar section from the [Farmer Registry](https://github.com/OpenG2P/farmer-registry/blob/develop/farmer-extension/src/openg2p_registry_farmer_extension/meta_data/register-metadata/g2p_register_sections.sql), and look up each field type in the [Widget Reference](../../design/ui-engineering-design/widget-reference.md).
9. **`templates/`** — your DCI templates.
10. **`awe_meta_data/`** — your sample approval policy, stages and approvers. Sample data: db-seed applies it only with **Load Sample Data**; in production the country sets its policies up in AWE ([Approval policies and demo staff](../../deployment/country-data-and-seeding.md#approval-policies-and-demo-staff)).

Reference: [Extensions contract](concepts/registry-extensions/extensions-contract.md) for class names, [Base models](concepts/base-models.md) for inherited fields, [Register metadata](concepts/registry-and-register-metadata/) for each metadata table.

{% hint style="danger" %}
**This is where the platform's one real hazard lives.** Almost everything in this step is names matching across files that never import one another, and when they do not match **nothing raises**:

Read [Contracts that fail silently](contracts-that-fail-silently.md) **before** writing the metadata, and add its check suite as `test/test_metadata_consistency.py` while you go. Start from the [Disability Registry's](https://github.com/OpenG2P/disability-registry/blob/develop/test/test_metadata_consistency.py) and adapt it ([what to change](contracts-that-fail-silently.md#the-check-suite)); the Farmer Registry does not have one. It needs no cluster and no database, so it runs on every push and catches the first six rows on the first `pytest`. The last row is not one of those checks: classification still completes, and every partner ingest is an ADD.
{% endhint %}

| Mismatch                                | What you see                                           |
| --------------------------------------- | ------------------------------------------------------ |
| widget path ↔ ORM column                | a permanently blank field that accepts no input        |
| dropdown `attribute_id` ↔ Master Data list | an empty dropdown; the field cannot be filled       |
| enum / written code ↔ Master Data code  | the field refuses to save, or the value is unreachable |
| inbound template key ↔ section mnemonic | ingested records arrive with empty tables              |
| consent scope ↔ data scope catalogue    | every shared record renders empty                      |
| seed `INSERT` with no `ON CONFLICT`     | your later changes never reach an installed registry, and the Job still exits `0` |
| no register semantic patterns for the data model | every partner ingest is an ADD                  |

Two habits that remove whole categories of this:

* **Treat the country pack as the source of codes.** Check your enums, and every code your loaders and inbound templates write, against the pack in openg2p-data, and fail CI on a code the pack does not carry.
* **Generate the translation keys from the section metadata** — every `widget-label` is a translation key, and a missing one renders as the raw key.

**Done when:**

```bash
# every register named in the metadata has its three ORM classes and a service
pytest test/test_metadata_consistency.py -q
python -m compileall -q <domain>-extension/src
```

## 4. Build thin images

Four Dockerfiles under `docker/`, each `FROM` the matching platform image. They are \~10 lines; the platform image already carries the runtime, the entrypoint and the CMD.

```dockerfile
# Start with the version the Farmer Registry pins on develop
ARG RP_VERSION=<platform-version>
FROM openg2p/openg2p-registry-staff-api:${RP_VERSION}

ENV REGISTRY_EXTENSION_MODULE=openg2p_registry_<domain>_extension

COPY <domain>-extension/ /app/<domain>-extension/
RUN pip install --no-cache-dir /app/<domain>-extension
```

Repeat for `partner-api` and `celery` (identical but for the base image).

**`db-seed`** is different — it clears the reference registry's seed content and copies yours:

```dockerfile
FROM openg2p/openg2p-registry-db-seed:${RP_VERSION}
RUN rm -rf /seed/meta_data/* /seed/awe_meta_data/* /seed/templates/* /seed/seed-data/*
COPY <domain>-extension/src/openg2p_registry_<domain>_extension/meta_data/     /seed/meta_data/
COPY <domain>-extension/src/openg2p_registry_<domain>_extension/awe_meta_data/ /seed/awe_meta_data/
COPY <domain>-extension/src/openg2p_registry_<domain>_extension/templates/     /seed/templates/
COPY docker/db-seed/seed-data/                                                 /seed/seed-data/
```

No sanity image of your own: the platform's `openg2p-registry-sanity-tests` (smoke checks) runs as it is.

`staff-ui` and `bene-api` carry no domain code: use the platform images as-is.

The Farmer Registry's `docker/` has three more images. Add them only when you need them:

* **`agent-portal-api`**: `FROM` the platform's agent-portal-api image, like the others. Required if you turn on the Agent Portal. It creates register tables at startup, so the platform's own image would create them in the wrong shape.
* **`staff-ui`** and **`agent-ui`**: only if you change the screens ([UI Extendability](../../design/ui-engineering-design/ui-extendability.md)).

Add each one to CI as well (step 7).

{% hint style="warning" %}
**The build context is the repository root**, not the Dockerfile's directory — every image copies `<domain>-extension/` from it:

```bash
docker build -f docker/staff-api/Dockerfile -t <domain>/staff-api:dev .
```
{% endhint %}

**db-seed also needs your own loaders.** The base image has no sample loader and no image uploader: sample data writes your registry's own tables. With `LOAD_SAMPLE_DATA=true` and no `/seed/load_sample_data.py`, the entrypoint fails; with `LOAD_IMAGES=true` and no `/seed/upload_images.py`, it skips the photos with a warning.

```dockerfile
COPY docker/db-seed/load_sample_data.py /seed/load_sample_data.py
COPY docker/db-seed/upload_images.py    /seed/upload_images.py
```

Inherited unchanged because they are genuinely domain-agnostic: `entrypoint.sh`, `upload_templates.py`, `mds_client.py`. There is no dataset or geo loader — the registry reads datasets and geo levels from Master Data live, and a register's geo dropdowns are built from MDS's levels when the form loads. Your loaders read Master Data through `mds_client.py` (the MDS API), never its database; seeding writes only your registry's own DB.

#### Where sample people come from

Master Data's sample people: read them through the MDS `/samples` API (with `mds_client.py`). Master Data is where the country is declared, so its people match the pack's geography, names and datasets. Your loader's job is to add _your_ fields to the country's people, not to invent a second population.

{% hint style="danger" %}
**No fallback.** If Master Data is not reachable, or holds no geography or no sample people, stop with the reason (a clear message, non-zero exit) rather than load other people. People from another country's files sit in administrative units that do not exist here, and nothing errors, so nobody notices. The Farmer, Crop Sown and Agents Registries' loaders do this; the operator then loads the samples or turns **Load Sample Data** off.
{% endhint %}

Two things Master Data's samples give you for free:

* **Geography by p-code.** A sample row carries `geo_pcode` — the unit's own id. Walk its ancestry through `parent_level_value_id` and write the chain directly. No name matching. A sample whose P-code Master Data does not know is an error, not a record to skip silently. Read the **depth and the level names** from MDS (`/catalogue/get_geo_levels`, or `mds_client.py levels`) rather than assuming five: Ethiopia has four and calls the middle ones zone and woreda.
* **The country's own attributes.** `disability_status`, `employment_status`, `relationship_to_head` and friends are on the sample row. If a pack marks who it considers disabled, or employed, prefer that over any selection rule of your own — the country has already decided.

{% hint style="warning" %}
**Sizing.** A pack's sample set is a curated fixture — tens of people, not thousands. Applying a prevalence rate to it ("register 16% of them") yields two or three records and a demo with nothing in it. Take a pack's samples whole, or select them on an attribute the pack actually carries.
{% endhint %}

{% hint style="info" %}
**Dates.** Older packs carry only `birth_year`, not `birth_date`. Falling back to 1 January puts every sample person on the same birthday, so any chart binned by month shows one enormous January spike. Age bands are unaffected. Use `birth_date` when the pack has it, and know which you got.
{% endhint %}

#### The four obligations

A variant loader has to do four things the ORM would otherwise do for it:

1. **Write `search_text` explicitly** — the SQLAlchemy listeners do not fire for raw SQL, and a record without it cannot be found by search or by DCI.
2. **Resolve and write geography explicitly** — `geo_lowest_level_value_id` _and_ `geo_code_hierarchy_json`. The `@validates` hook that normally builds the second is ORM-only.
3. **Read the target table's columns from `information_schema`** rather than hard-coding them, so a renamed column degrades to a clear error instead of a silently skipped insert.
4. **Wrap optional inserts in a `SAVEPOINT`** — without one, a failed statement poisons the transaction and the final `COMMIT` rolls back everything.

See [Contracts that fail silently](contracts-that-fail-silently.md).

**Done when** all your images build from a clean checkout **and the three Python images actually boot**:

```bash
for i in staff-api partner-api celery db-seed; do
  docker build -f "docker/${i}/Dockerfile" -t "<domain>/${i}:dev" . || exit 1
done

# Building only proves pip succeeded. Import each image's OWN app module the
# way its entrypoint does — this is what catches a missing dependency.
boot() {
  docker run --rm --entrypoint python3 "<domain>/$1:dev" -c "
import os, sys, importlib
sys.modules['openg2p_registry_extensions'] = importlib.import_module(
    os.environ['REGISTRY_EXTENSION_MODULE'])
importlib.import_module('$2')
print('$1 boots')
" || { echo "$1 DOES NOT BOOT"; exit 1; }
}
boot staff-api   openg2p_registry_staff_api.app
boot partner-api openg2p_registry_partner_api.app
boot celery      openg2p_registry_celery_worker.main
boot celery      openg2p_registry_celery_beat.main
```

{% hint style="info" %}
The celery image carries **both** codebases — `openg2p_registry_celery_worker` and `openg2p_registry_celery_beat` (singular, both of them). Which one runs is chosen at deploy time by `CELERY_APP`, so both are worth importing here.
{% endhint %}

{% hint style="danger" %}
**"It builds" is not "it runs", and the two fail in different images.** Every image `pip install`s the same extension, so a build succeeds everywhere — but the platform packages differ per image, and only `staff-api` carries `openg2p_registry_staff_api`. An import that reaches across packages therefore breaks `partner-api` and `celery` while `staff-api` stays green, and you find out in a `CrashLoopBackOff` two steps later.

Import each image's own app module — `openg2p_registry_staff_api.app`, `openg2p_registry_partner_api.app`, `openg2p_registry_celery_worker.main` — after aliasing the extension, exactly as the entrypoint does.

This also smoke-tests the **base image you pinned**, so a broken platform build is caught here rather than in a cluster.
{% endhint %}

To check a change without a cluster, run this boot check and the guards in step 6. To run a single API from source, see [Developer Install](../developer-install/README.md); install your own extension and set `REGISTRY_EXTENSION_MODULE` to it.

## 5. Write the chart

`helm/openg2p-<domain>-registry/Chart.yaml` declares the platform chart as a **pinned dependency**, aliased so your overlay nests under one key:

```yaml
dependencies:
  - name: openg2p-registry
    alias: registry
    version: <platform-version>      # same value as RP_VERSION above
    repository: https://openg2p.github.io/openg2p-helm
```

`values.yaml` then carries only what is yours:

```yaml
global:
  registryVariant: <domain>-registry     # also the prefix of your consent scope names
  registryHostname: '{{ .Release.Name }}.{{ .Release.Namespace }}.openg2p.org'

registry:                    # values for the platform subchart
  staffApi:
    image: { repository: openg2p/openg2p-<domain>-registry-staff-api, tag: develop }   # CI sets the published version
  dbSeed:
    loadSampleData: true
  idgenerator:
    idGenerator: { appConfig: { idTypes: { <domain>: { idLength: 12 } } } }
  sanity:
    enabled: true
```

{% hint style="warning" %}
**`global.*` vs `registry.*`.** Helm propagates `global` into subcharts automatically, so shared settings stay at the top level. Everything else is the _subchart's_ value and must nest under `registry.` — a platform setting written as `dbSeed.loadSampleData` becomes `registry.dbSeed.loadSampleData` here.
{% endhint %}

### Functional-ID pools

The platform runs a MOSIP ID generator as a subchart, and it allocates from a **pool per register**. You declare one pool for each register that mints functional IDs — the registers you marked in step 1, and no others. A single-register registry needs exactly one.

```yaml
registry:
  idgenerator:
    idGenerator:
      appConfig:
        idTypes:
          <mnemonic-lowercase>:
            idLength: 12
```

Three rules, and each of them is a silent failure if you get it wrong:

* **The pool key is the register mnemonic, lowercased.** It must match what your `G2PIdGeneratorService.generate_prefix_suffix()` branches on — that method receives the mnemonic and returns the prefix/suffix. A key that matches nothing means records are created with no functional ID.
* **Declare your pools explicitly.** Defaults exist at two levels below you and neither is yours.
* **You cannot remove an inherited pool.** Helm **merges** maps, and a `null` in a parent's `values.yaml` does not delete a subchart default.

That second rule has a consequence worth seeing before it surprises you. Pools accumulate from three layers:

| Layer                                    | Pools it contributes                |
| ---------------------------------------- | ----------------------------------- |
| `openg2p-id-generator` subchart defaults | `farmer` (12), `household` (10)     |
| `openg2p-registry` chart defaults        | `individual` (12), `household` (10) |
| **your overlay**                         | whatever you declare                |

So a single-register registry that declares one pool still renders **four**:

```
farmer                {'id_length': 12}
household             {'id_length': 10}
individual            {'id_length': 12}
personwithdisability  {'id_length': 12}      ← the only one it uses
```

Each unused pool is an empty table and nothing more — it costs nothing at runtime and allocates no IDs, because nothing ever asks it for one. But it is alarming when you first see it, so expect it rather than debugging it.

{% hint style="info" %}
**The pools are not in the Rancher form.** Switch to _Edit YAML_ to see and change the real `idgenerator.idGenerator.appConfig.idTypes` block.
{% endhint %}

Verify what actually rendered, rather than what you wrote:

```bash
helm template test ./helm/openg2p-<domain>-registry \
  | python -c "
import sys, yaml
for d in yaml.safe_load_all(sys.stdin):
    if d and d.get('kind') == 'ConfigMap' and 'id-generator-config' in d['metadata']['name']:
        cfg = yaml.safe_load(d['data']['config.yaml'])['id_generator']
        print(cfg.get('id_types') or cfg.get('idTypes'))
"
```

Confirm your own pool is present and its name matches your `G2PIdGeneratorService` branch. Ignore the inherited ones.

You do **not** write a `questions.yaml`. CI generates it from the pinned platform chart so your Rancher form matches the platform's. If your chart owns keys the platform has no concept of, put questions for those in `questions.own.yaml` and CI appends them. Gitignore the generated `questions.yaml` — it rots against the pin.

**The chart owns no&#x20;**_**service**_**&#x20;templates — but it does own analytics.** The reporting views and dashboards are written against _your_ schema, so they cannot come from the subchart. Expect to copy these templates from the Farmer Registry and rename them:

| Template                                            | Purpose                                        |
| --------------------------------------------------- | ---------------------------------------------- |
| `analytics-jobs.yaml`                               | reporting-views hook Jobs                      |
| `reporting-views-refresh.yaml`                      | CronJob refreshing the materialized views      |
| `dashboard-bundle-configmap.yaml`                   | hands the Superset bundle to the platform's dashboards Job |
| `maps-content-configmap.yaml` + `_maps-content.tpl` | maps content for G2P Insights                  |

A registry that ships none of these installs cleanly and has **no reporting at all**, with nothing to indicate anything is missing. Hook weights matter: the analytics chain sits above the sanity suite (25) so that rebuilding the views cannot change what the sanity tests asserted against.

{% hint style="info" %}
The Superset bundle is produced by `docker/dashboards/build_bundle.py`, which reads the reporting views' real column list — so the views must exist when you build it. Commit the ZIP: CI has no database to build it from. Rebuild it whenever the views change, rather than editing it by hand.

The platform chart imports it: its `<release>-dashboards` Job (weight 50) mounts the ConfigMap `<release>-dashboard-bundle`, key `dashboards.zip`, and imports the bundle under the release's names, so several installs can share one Superset ([Several installs in one Superset](../../../../../platform/platform-services/reporting-and-analytics/dashboards.md#several-installs-in-one-superset)). Your ConfigMap must be a hook with a lower weight (49), and you turn the Job on with `registry.dashboards.enabled: true`. It is off in the platform, so a registry that ships no bundle needs nothing.
{% endhint %}

**Done when:**

```bash
helm dependency update ./helm/openg2p-<domain>-registry
helm lint ./helm/openg2p-<domain>-registry
helm template test ./helm/openg2p-<domain>-registry > /tmp/render.yaml
# the overlay actually took effect — not the subchart's defaults
grep -q "openg2p/openg2p-<domain>-registry-staff-api" /tmp/render.yaml
```

## 6. Write the repository guards

The platform's sanity suite proves a _deployed_ registry is serving, and needs nothing from you: its smoke checks do not depend on your fields. A much cheaper set of your own proves the _repository_ is coherent — field names resolving, datasets existing, scopes matching the template, seed SQL re-runnable — and runs in CI on every push. Those are the checks that catch the silent failures listed in step 3.

**Done when:**

```bash
pytest test/test_rp_pin_lockstep.py test/test_metadata_consistency.py -q
```

Full model: [Testing & the sanity suite](../../deployment/testing-and-sanity-suite.md).

## 7. Wire up CI

CI runs on GitHub Actions. All build, version and publish logic is central, in [`openg2p-packaging`](https://github.com/OpenG2P/openg2p-packaging); your repository only declares what it has.

Copy [`build-publish.yml`](https://github.com/OpenG2P/farmer-registry/blob/develop/.github/workflows/build-publish.yml) from the Farmer Registry's `.github/workflows/` and change only these inputs. Leave the rest as it is, including the `uses:` line and the secrets.

```yaml
      images: |
        [
          {"name": "staff-api",   "repo": "openg2p/openg2p-<domain>-registry-staff-api",   "dockerfile": "docker/staff-api/Dockerfile"},
          {"name": "partner-api", "repo": "openg2p/openg2p-<domain>-registry-partner-api", "dockerfile": "docker/partner-api/Dockerfile"},
          {"name": "celery",      "repo": "openg2p/openg2p-<domain>-registry-celery",      "dockerfile": "docker/celery/Dockerfile"},
          {"name": "db-seed",     "repo": "openg2p/openg2p-<domain>-registry-db-seed",     "dockerfile": "docker/db-seed/Dockerfile"}
        ]

      chart-path: helm/openg2p-<domain>-registry

      chart-image-paths: |
        [".registry.staffApi.image.tag", ".registry.partnerApi.image.tag", ".registry.celeryWorker.image.tag", ".registry.celeryBeat.image.tag", ".registry.dbSeed.image.tag"]
```

* **Give every image its full `repo`.** Without it, the image is published as `openg2p/<name>` (for example `openg2p/staff-api`), which is not the name your chart uses.
* **List only the images you build.** The Farmer Registry's file also has `agent-portal-api`, `staff-ui` and `agent-ui`. If you build one of these, keep both its `images` entry and its path in `chart-image-paths` (`.registry.agentPortalApi.image.tag`, `.registry.staffUi.image.tag`, `.registry.agentPortalUi.image.tag`), and set its image in your `values.yaml`. If you do not, remove both.

**What the workflow does.** Four steps — version, images, chart, changelog. It derives **one version from git** for the whole commit, builds every image in `images`, rewrites each `chart-image-paths` entry to that version so the chart can never reference a tag it did not ship with, generates `questions.yaml` from the pinned platform chart, packages, and publishes. On a feature branch it builds the images only: no chart or changelog is published, so you can try your setup there first.

**Where the artifacts land:**

| Artifact   | Destination                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| Images     | Docker Hub — the `repo` of each image, `openg2p/openg2p-<domain>-registry-<name>`                              |
| Helm chart | The shared OpenG2P Helm repository, `https://openg2p.github.io/openg2p-helm`                             |
| Changelog  | Published per component and indexed at [openg2p.github.io/versions](https://openg2p.github.io/versions/) |

**The secrets it needs:**

| Secret                                 | Used for                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------- |
| `docker_hub_actor`, `docker_hub_token` | Pushing the images to Docker Hub                                                |
| `OPENG2P_BOT_GITHUB_PAT`               | Pushing the chart and the changelog to their repositories                       |
| `OPENROUTER_API_KEY`                   | The AI summary in the changelog. Optional: without it, the summary is left out  |

{% hint style="info" %}
**Building outside the OpenG2P organisation?** You cannot publish to OpenG2P's Docker Hub account, Helm repository or changelog. Use your own: set `repo` on each image, and the `helm-repo`, `helm-repo-url` and `changelog-repo` inputs, with secrets that can write to them.
{% endhint %}

### Run the repository guards

The guards from step 6 go in a second workflow. Copy the Farmer Registry's [`checks.yml`](https://github.com/OpenG2P/farmer-registry/blob/develop/.github/workflows/checks.yml), then:

* install `pytest` and `pyyaml`, and run `python -m pytest test/ -q`;
* keep the `openg2p-data` checkout, with your own country pack, if your checks compare codes with the pack. Otherwise remove it, and the sample herds step.

{% hint style="warning" %}
**A failed check does not stop the build.** The two workflows run side by side, so images and a chart can be published from a commit whose checks failed. Look at both before you deploy a version.

To make the checks block publishing, put the `guard` job in `build-publish.yml` instead, and add `needs: guard` to the `build-publish` job.
{% endhint %}

Validate both files before you push, with [`actionlint`](https://github.com/rhysd/actionlint):

```bash
actionlint .github/workflows/*.yml
```

**Also copy three files** from the [Farmer Registry](https://github.com/OpenG2P/farmer-registry/tree/develop) (`develop`). In the first two, change the chart path to yours:

* `scripts/bump-rp-version.sh` — moves the platform pin in the Dockerfiles **and** the chart dependency together (`-n` previews, `<version>` pins explicitly).
* `test/test_rp_pin_lockstep.py` — fails the checks if those two ever drift. This has caught real breakage: a chart on one platform version with images built against another produces an overlay landing on a harness it does not match.
* `scripts/uninstall-registry.sh` — a **clean** teardown. `helm uninstall` leaves the PVCs, the database, the S3 buckets and the Keycloak clients behind, so a reinstall into the same namespace inherits stale state. Every OpenG2P service is expected to ship one.

**Done when:**

```bash
test -f .github/workflows/build-publish.yml
test -f .github/workflows/checks.yml
test -x scripts/bump-rp-version.sh
test -x scripts/uninstall-registry.sh
test -f test/test_rp_pin_lockstep.py
pytest test/test_rp_pin_lockstep.py -q      # chart pin == every Dockerfile pin
actionlint .github/workflows/*.yml
```

{% hint style="warning" %}
A run that fails at once with **no jobs** (`startup_failure`) is almost always a rejected workflow file, not a broken runner: a YAML mistake, or an input that the central workflow does not have. To see the reason, open the run:

```bash
gh run list --workflow build-publish.yml --limit 5
gh run view <run-id> --web
```
{% endhint %}

Setting up a repository, step by step: [Onboarding a repo](../../../../../releases/helm-docker-versioning-and-ci/onboarding-a-new-repo.md).

Versioning rules: [Helm & Docker versioning and CI](../../../../../releases/helm-docker-versioning-and-ci/README.md).

## 8. Publish and check

Push. CI builds every image and the chart at **one version**, and publishes them.

Confirm before moving on:

* [ ] All your images published at the same version
* [ ] The chart published at that same version
* [ ] `./scripts/bump-rp-version.sh -n` reports no pin drift
* [ ] The repository guards pass
* [ ] Any generated files are current (translations)
* [ ] `helm template` renders your chart **and carries your overrides**

**Done when** this exits zero from a clean checkout:

```bash
pytest test/ -q                                    # pin lockstep + metadata guards
./scripts/bump-rp-version.sh -n                    # no drift
helm dependency update ./helm/openg2p-<domain>-registry
helm lint  ./helm/openg2p-<domain>-registry
helm template test ./helm/openg2p-<domain>-registry > /dev/null && echo OK
```

{% hint style="info" %}
Use `helm dependency **update**`, not `build`, after changing the pin — `build` honours a stale `Chart.lock` and will silently resolve the old platform version.
{% endhint %}

***

**Next:** [Phase 2 — Run it in a sandbox](run-in-a-sandbox.md)
