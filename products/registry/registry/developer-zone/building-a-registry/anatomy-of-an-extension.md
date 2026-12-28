---
description: >-
  Every folder in a registry extension repository and what belongs in it —
  the reference to keep open while building.
---

# Anatomy of an extension

A registry is one repository. This page is the map: what each folder is for, and
what you must put in it. It is a **reference**, not a sequence — the order to do
things in is [Phase 1](build-your-registry.md).

Everything here is real. Keep the
[Farmer Registry, `develop` branch](https://github.com/OpenG2P/farmer-registry/tree/develop)
open alongside: it is the most current and complete example of this layout.

## The repository

```
<domain>-registry/
├── <domain>-extension/     ← the Python package: your domain (see below)
├── docker/                 ← thin Dockerfiles + the content your images carry
├── helm/openg2p-<domain>-registry/  ← your Helm chart (wraps the platform chart)
├── test/                   ← your repository checks, including the pin guard
├── scripts/                ← bump-rp-version.sh, uninstall-registry.sh
└── .github/workflows/          ← ~40 lines; all logic lives in openg2p/packaging
```

| Folder | You own | Notes |
|---|---|---|
| `<domain>-extension/` | **All of it** | The only place your domain logic lives |
| `docker/` | The `FROM` line and what you copy in | Each Dockerfile is ~10 lines. See [Phase 1 § images](build-your-registry.md#id-4.-build-thin-images) |
| `helm/openg2p-<domain>-registry/` | A values overlay, plus any templates for things the platform has no concept of (analytics jobs, dashboards, maps) | Everything else comes from the pinned platform subchart |
| `test/` | Your repository checks | They run in CI with no cluster. The sanity suite is inherited as it is. See [Testing & the sanity suite](../../deployment/testing-and-sanity-suite.md) |
| `scripts/bump-rp-version.sh` | Nothing — copy it | Moves the platform pin in the Dockerfiles and chart together |

## The extension package

```
<domain>-extension/
├── pyproject.toml
├── README.md                  ← REQUIRED — pyproject declares readme = "README.md"
├── LICENSE
└── src/openg2p_registry_<domain>_extension/
    ├── __init__.py            ← version string + __variant__
    ├── app.py                 ← wires the extension into the platform app
    ├── config.py              ← extension settings
    ├── register_domain/       ← the domain model  (REQUIRED)
    ├── meta_data/             ← seed SQL: registers, UI  (REQUIRED)
    ├── awe_meta_data/         ← approval-workflow seed SQL
    ├── templates/             ← DCI / message Jinja templates
    ├── score_compute/         ← optional: computed scores
    └── ingestion_pipeline/    ← optional: inbound enrichers
```

{% hint style="danger" %}
**`README.md` is not optional.** The `pyproject.toml` you copy declares
`readme = "README.md"`, and Hatchling validates it while generating metadata — so
a missing file fails the **Docker build**, not at runtime, with:

```
OSError: Readme file does not exist: README.md
error: metadata-generation-failed
```
{% endhint %}

{% hint style="warning" %}
The package installs under **its own import name** and is selected at runtime by
`REGISTRY_EXTENSION_MODULE`. Do **not** alias it onto `openg2p_registry_extensions`
in `pyproject.toml` — that was the previous mechanism and it prevents your
extension from coexisting with the platform's reference extension in one image.

See [Extensions Contract](concepts/registry-extensions/extensions-contract.md#the-module-alias).
{% endhint %}

### `register_domain/` — the domain model

The heart of the extension. One set of files per register.

| Subfolder | Contains | Farmer Registry has |
|---|---|---|
| `models/` | SQLAlchemy ORM models — one file per register, plus `enums.py`. Each declares three tables: the register, its `history`, and its `intake_form` | 9 files |
| `schemas/` | Pydantic mirrors of the models, used by the APIs | 10 files |
| `services/` | `G2PRegisterDomainService{Mnemonic}` — the per-register behaviour the platform calls into. `services/utils/` holds anything shared between them (validation helpers, recompute logic) | 13 files |
| `id_generator/` | Functional-ID generation, if your registers need it | 1 file |

{% hint style="info" %}
**Declare each register's columns once.** Put them on a plain mixin class and
compose the register, history and intake-form tables from it. A column added to
only the live table makes approval fail when it copies the record into history.
{% endhint %}

The class names are a contract the platform resolves by **register mnemonic** —
see [Extensions contract](concepts/registry-extensions/extensions-contract.md)
for the exact names and methods, and [Base models](concepts/base-models.md) for
what you inherit.

### `meta_data/` — the seed SQL

Applied to the registry database at install, in sorted path order. This is what
turns your ORM tables into a working registry: registers and screens.

| Subfolder | What it defines |
|---|---|
| `register-metadata/` | The core: `g2p_register_definitions`, `_schemas`, `_sections`, UI tabs and tab-sections, intake-form equivalents, score definitions, documents. **Start here** |
| `registry-configurations/` | Registry-wide settings: languages, themes, input mechanisms, VC configuration |
| `data-models/` | `data_models.sql` — the model definitions used by ingestion/outgestion |
| `registry-inbound-message-rules/` | Partner-ingest classification, applied with the other seed SQL. `incoming_model_key_paths.sql`, `incoming_model_semantic_patterns.sql` (intake form for ADD, section for UPDATE), `incoming_model_register_semantic_patterns.sql` (pass 1: register + `key_path_for_record_identifier`), `incoming_templates.sql` |
| `registry-outbound-messages-templates/` | Outgoing templates |
| `awe-integration/` | Binds registers to approval policies |
| `data-scopes/` | The catalogue of [data scopes](../../design/data-scopes.md) partners can be given |
| `vc-views/` | The database view a verifiable credential is filled from, if you issue credentials |
| `zz-upgrades/` | Corrections for installs that already hold older metadata. **Do not copy the Farmer Registry's**; start empty, and add to it once you are live ([Changing a live registry](go-to-production.md#changing-a-live-registry)) |
| `activity-config/` | Settings of an [activity register](../../design/activity-register.md), if you have one |

Each metadata table is documented under
[Concepts → Register Metadata](concepts/registry-and-register-metadata/README.md).

#### Partner-ingest classification

{% hint style="warning" %}
**Rows in `incoming_model_register_semantic_patterns` turn on two-pass classification** for that data model. Pass 1 matches `pattern_for_register` and reads the identifier from `key_path_for_record_identifier` (a JSONPath). The identifier is looked up as `functional_record_id`, then as `foundational_id` when the model has that column. A miss is **ADD**. A hit is **UPDATE**.

UPDATE still needs a row in `incoming_model_semantic_patterns` for that register, with `section_id` and `pattern_for_section`, or classification fails with `SECTION_PATTERN_NOT_MATCHED`. ADD matches `pattern_for_intake_form` on that table; no match fails with `INTAKE_FORM_PATTERN_NOT_MATCHED`.

With no register-pattern rows for the data model, classification is legacy and the action is always **ADD**, even when `incoming_model_semantic_patterns` exists. The payload still has to match an intake-form pattern, or classification fails with `INTAKE_FORM_PATTERN_NOT_MATCHED`. That is how an extension ships intake-only partner ingest. The Farmer Registry's folder is this shape: key paths, semantic patterns and templates, and no `incoming_model_register_semantic_patterns.sql`. For partner updates, follow the [National Social Registry](https://github.com/OpenG2P/national-social-registry), which has it.

`pattern_for_register`, `pattern_for_intake_form` and `pattern_for_section` are `jsonpath=>regex`, and the regex must full-match. Example only: `$.body.message.reg_type=>^Individual$`.

A matching register pattern with an empty identifier fails with `RECORD_IDENTIFIER_EMPTY`. It does not fall through to ADD. Once any register-pattern row exists for a data model, every payload for that model must match one of them, or classification raises `REGISTER_PATTERN_NOT_MATCHED`.
{% endhint %}

Pipeline stages: [Ingestion pipeline](../../design/ingestion-pipeline.md).

{% hint style="info" %}
**There is no dataset folder.** Datasets are country data: they live in the
country pack, Master Data loads them, and your dropdowns read them from Master Data
live. Your extension only names which list each coded field uses — its
`attribute_id` in the section metadata. See
[Country data & seeding → Datasets](../../deployment/country-data-and-seeding.md#datasets).
{% endhint %}

### `awe_meta_data/` — approval workflow

Numbered so they apply in dependency order, and written to the **AWE** database
rather than the registry's:

```
10_approval_policy.sql      the policy
20_approval_stage.sql       its stages
30_approver_rule.sql        who approves each stage
40_callback_secret.sql.tpl  per-release HMAC secret (templated at seed time)
```

The callback secret is applied on every install. The policy, stages and approver
rules are **sample data**: db-seed applies them only with **Load Sample Data**,
and they name the platform's demo staff users. In production the country sets its
policies up in AWE, under the policy keys your `meta_data/` binds the forms and
change requests to
([Approval policies and demo staff](../../deployment/country-data-and-seeding.md#approval-policies-and-demo-staff)).

Background: [AWE integration](../../design/awe-integration.md).

### `templates/` — message rendering

Flat Jinja files, uploaded to the S3 object store by db-seed. Typically one per direction:

```
<domain>_to_dci.json.j2      outbound: your record → DCI
dci_to_<domain>.json.j2      inbound: DCI → your record
dci_commons_response.json.j2 shared response envelope
```

The records reach the outbound template already filtered to the partner's consented
[data scopes](../../design/data-scopes.md) (fields outside them are null; child
records outside them are an empty list), so write the template to tolerate missing
values. Scopes are defined by the catalogue in `meta_data/data-scopes/`, not by the
template's keys. See [Partner APIs](../../design/partner-apis.md).

Two key contracts you cannot infer from the templates themselves:

* **Outbound** — child registers arrive under the *snake_case of the register
  mnemonic* (`AssistiveTechnology` → `assistive_technology`).
* **Inbound** — the keys you emit are registry field names for the **master
  register only**. Everything else is keyed by the **`section_mnemonic`** of the
  section that owns those fields. A key matching no section mnemonic is dropped
  silently.

Both are spelled out in
[Contracts that fail silently](contracts-that-fail-silently.md).

### `score_compute/` and `ingestion_pipeline/` — optional

* `score_compute/services/` — implementations of `G2PScoreComputeInterface`, bound
  to a register by seed metadata rather than code. See
  [Score computation framework](../../design/score-computation-framework.md).
* `ingestion_pipeline/enricher_services/` — enrichers that fill derived fields on
  inbound records. See [Ingestion pipeline](../../design/ingestion-pipeline.md).

Omit either folder entirely if you do not need it.

## What is *not* in the extension

A frequent source of confusion — these live in the repo but outside the package:

| Thing | Where it actually lives |
|---|---|
| Sample data (demo records) | `docker/db-seed/seed-data/*.json` |
| Sample-data loader, image uploader | `docker/db-seed/*.py` — **always yours.** The platform has none, because sample data writes your registry's own tables; the entrypoint hard-fails if `LOAD_SAMPLE_DATA=true` and no variant loader is present |
| Reporting views, `reporting.yaml` | `docker/db-seed/` |
| Dashboards (the **builder**), maps | `docker/dashboards/`, `helm/openg2p-<domain>-registry/files/` |
| Analytics jobs, maps ConfigMap, reporting-refresh CronJob | `helm/openg2p-<domain>-registry/templates/` — the umbrella chart owns no *service* templates, but it does own the analytics layer |
| Repository guards (metadata consistency, pin lockstep) | `test/` — see [Contracts that fail silently](contracts-that-fail-silently.md) |
| Domain translations | `translation/domain.json` — **advisory copy only.** Nothing reads it; the values reach the database via `registry_languages.domain_translation` in `meta_data/registry-configurations/registry_languages.sql` |
