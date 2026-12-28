---
description: >-
  The names that must match across files the platform never type-checks — and
  exactly what breaks when they do not.
---

# Contracts that fail silently

Most of what a registry does at runtime is driven by **names matching across
files that never import one another**: an ORM column, a JSON string in seed SQL,
a Jinja key, a Helm value. Nothing type-checks them.

When they match, everything works. When they do not, **nothing raises**. A field
renders blank. A dropdown has no options. A shared record comes back `{}`. An
ingested record arrives with its tables empty. No exception, no 5xx, no failed
deploy.

This page is the complete list, the symptom of each, and the check that catches
it before you ship.

{% hint style="info" %}
**Working this way.** Every rule below is stated as *contract → symptom when
broken → automated check*. The checks need no cluster and no database: they read
the repository. Add them in Phase 1 step 3, before you write the metadata, and
they will catch these mistakes on the first `pytest` rather than in a sandbox
three days later.
{% endhint %}

## 1. A field name is a four-way contract

One column is named in four places, and all four must agree:

| Where | Named as |
|---|---|
| `register_domain/models/<x>.py` | the SQLAlchemy column |
| `meta_data/register-metadata/g2p_register_sections.sql` | `widget-data-path` (last segment) or `column-key` |
| `templates/*.json.j2` | the key read from or written to the record |
| `docker/db-seed/reporting_views.sql` | the column selected |

**Symptom:** a widget bound to a column that does not exist is a permanently
blank field which accepts no input. A template reading a missing key emits `""`.
A reporting view referencing one fails at refresh — inside a CronJob nobody is
watching.

**Check:** parse the section JSON out of the seed SQL, parse the column names out
of the model files with `ast` (do **not** import them — that needs the whole
platform installed), and assert every `widget-data-path` leaf and every
`column-key` resolves to a real column.

## 2. Child registers arrive under `snake_case(mnemonic)`

An outbound template receives the master record with each child register's rows
attached. The key is the snake_case of the **register mnemonic**, produced by
`_to_snake_case()` in `g2p_register_hierarchical_service.py`:

| Register mnemonic | Key in the template |
|---|---|
| `IndividualDisability` | `individual_disability` |
| `AssistiveTechnology` | `assistive_technology` |
| `HouseholdHousingAndServices` | `household_housing_and_services` |

It does **not** singularise or pluralise — it only splits CamelCase and lowers.

**Symptom:** `{%- for row in expanded.get('assistive_technologies') -%}` iterates
nothing. The record renders with empty arrays and a `200` response.

## 3. Inbound template keys are **section mnemonics**

The least obvious rule in the platform, and the most expensive to debug.

An inbound template emits a JSON document that the ingestion pipeline applies to
the registry. Its keys are:

* for the **master register** — bare column names (`first_name`, `gender`);
* for **everything else** — the `section_mnemonic` from `g2p_register_sections`
  of the section that owns those fields. **Not** the table name, **not** the
  register mnemonic, **not** the field group.

```jsonc
{
  "first_name": "Amina",           // master register column
  "gender": "FEMALE",
  "individual_identifier": [ … ],  // section_mnemonic, even for a 0..1 group
  "individual_disabilities": [ … ] // section_mnemonic of the list section
}
```

**Symptom:** a key matching no section mnemonic is **dropped**. This is the usual
reason an ingested record lands with correct demographics and every detail table
empty.

## 4. Consent scopes are catalogue scope IDs

A consent scope is a [data scope](../../design/data-scopes.md): a named group of
your registry's fields, `<controller>.<name>`, by default one per register section,
plus any your extension ships in `meta_data/data-scopes/`. The registry filters
each record to the consented fields **before** the outbound template renders it, so
the template's keys are not the scope vocabulary.

**Symptom:** a scope ID that is not in the catalogue (a typo, another controller's
prefix, an old DCI key) grants nothing: every field of the record renders as null
or empty — the partner receives HTTP `200` and no error appears anywhere in the
chain. Renaming a section retires its default scope.

**Check:** `POST /partner/data_scopes` (signed) lists every scope ID; every scope named in a
partner's Partner Management policy must be there.
Ship named scopes in the catalogue if partners need IDs that survive UI changes.

## 5. Raw SQL does not get `search_text`

`G2PRegister.__declare_last__` registers `before_insert` / `before_update`
listeners that rebuild `search_text` and `record_name` from your domain service.

**They fire for ORM writes only.** Anything writing raw SQL — your
`load_sample_data.py`, a bulk import — must build
`search_text` itself.

**Symptom:** the records exist and are unfindable. The DCI search is
`search_text ILIKE '%…%'`, so the partner API answers `200` with nothing in it,
and the staff-portal search returns nothing.

The same applies to `G2PGeo.geo_lowest_level_value_id`, whose `@validates` hook
builds `geo_code_hierarchy_json` — see §7.

## 6. Seed SQL runs with `ON_ERROR_STOP=0`

The db-seed entrypoint runs each file as:

```sh
psql -v ON_ERROR_STOP=0 -f "$f"
```

so a failed statement is skipped, the rest of the file still runs, and the **Job exits `0`**.

**Symptom:** on an upgrade, an `INSERT` with no `ON CONFLICT` hits rows that are
already there and fails as a whole. Nothing in that statement is applied, neither
your changes to existing rows nor the new rows added beside them, and the upgrade
is still reported as successful.

**Fix:** use `ON CONFLICT … DO UPDATE` for rows you maintain, so changes reach
installed registries. Use `DO NOTHING` for rows a country edits itself, such as the
registry's name and logo, so an upgrade does not overwrite them.

**Check:** grep every `.sql` under `meta_data/` for an `INSERT INTO` with no
`ON CONFLICT`.

`awe_meta_data/` needs a different clause — untargeted `ON CONFLICT DO NOTHING`
plus a `WHERE EXISTS` filter on the parent row, because AWE's database is shared
across registries. See [Concepts → Database scripts](concepts/README.md#database-scripts).

## 7. Geography must be resolved, not computed

A sample person from Master Data carries geography as its unit's **P-code**
(`geo_pcode`). The registry stores an id, plus the resolved hierarchy in
`geo_code_hierarchy_json`, and the reporting views unpack that JSONB
**positionally** into `geo_1..geo_5`, which is what every map and every
geo-grouped chart groups by.

Two traps, both silent:

* the `@validates` hook that normally builds the hierarchy is **ORM-only** and
  does not fire for raw SQL;
* an id computed from unit names (a slug path) matches nothing: Master Data's ids
  are **P-codes**.

**Symptom:** the names still read correctly on the record, so the data looks
fine. The only symptom is that every map and every geo chart is empty.

**Fix:** take the P-code from the sample, walk its parent links through the MDS
API (never its database), and write both `geo_lowest_level_value_id` and
`geo_code_hierarchy_json` explicitly. A P-code Master Data does not know is an
error: stop with the reason rather than write a record that points nowhere.

## 8. Datasets and enums must agree

A coded field's dropdown reads its options **live from Master Data** — the list
named by its `attribute_id`, which MDS loaded from the country pack. The registry
keeps no copy and your extension ships no dataset SQL. But the codes still have
to agree with several things you *do* own:

| Divergence | Symptom |
|---|---|
| the `attribute_id` is not in MDS (not in the pack, or a domain list whose domain is not in `geoSeed.domains`) | an **empty dropdown**; the field cannot be filled |
| a code in MDS, not in the schema's enum (`models/enums.py`) | the field **refuses to save** |
| a code in the enum, not in MDS | the value is **unreachable from the UI** |
| a code your sample/bulk loader, inbound DCI template or fixture writes, not in MDS | the dropdown shows nothing for that record; with `registry_core_validate_attribute_values` on, the section **cannot be saved** until the field is re-picked |

None of these logs anything. The last one is the easiest to miss, because the data
loads fine — it only shows the first time someone edits the record.

**Fix:** treat the **country pack as the source of codes**. Keep your enums, loader
constants and templates on the pack's codes, and check them in CI against the pack
in [openg2p-data](https://github.com/openg2p/openg2p-data)
(`packs/<country>/codelists/`, and `packs/<country>/domains/<domain>/` for domain
lists). Watch for near-misses that read as equal — a pack's `OTHER` is not
`OTHERS`, and a pack may prefix its codes (`SOI_CROP_PRODUCTION`).

The same argument applies to **translations**: every `widget-label` and
`section-title` in your section JSON is a translation key, and a key with no
entry renders as the raw key — `assistive_technology_type` instead of "Assistive
Technology Type". Nothing errors; the screen just looks unfinished.

{% hint style="warning" %}
**`translation/domain.json` is read by nothing.** The reference registries carry
this file, but no script, CI job, Dockerfile or chart template references it. The
values reach the database only as `registry_languages.domain_translation`, a JSON
literal inside `meta_data/registry-configurations/registry_languages.sql`,
and keeping the two identical is manual. Editing `domain.json` alone changes
nothing.
{% endhint %}

## 9. The AWE policy key is a string join across two databases

Your registry binds a register to a policy by `policy_key` in
`meta_data/awe-integration/`; AWE creates the policy under that key in
`awe_meta_data/10_approval_policy.sql`. They are matched as **strings**, in
different databases.

**Symptom:** change requests are raised and never routed for approval. They sit
pending forever, with nothing to explain why.

**Check:** extract the keys from both files and assert the bound set is a subset
of the created set.

## 10. Platform table shapes

When your loader or fixture writes to a platform table, these are the details
that are not guessable:

| Table | The trap |
|---|---|
| `g2p_completion_score_computation_queue` | Keyed per **(record, section)**, not per record. `compute_status` and `compute_number_of_attempts` are `NOT NULL`. One row per record leaves every section but one uncomputed |
| `g2p_register_scores` | `triggered_by_cr_id` is **`NOT NULL`** — and not a foreign key, so a marker such as `'seed'` is fine. The unique index is on `(link_internal_record_id, score_type)`, so that is the `ON CONFLICT` target, not the primary key |
| register tables | The image column is `record_image_document_id`. Some older seeded UI JSON says `record_image_storage_id`, which binds to nothing |
| `g2p_register_definitions` | `register_purpose` is `REGISTER`, `PROGRAM_REGISTER`, `TABLE`, `CORE_TABLE` or `ACTIVITY` — see [G2PRegisterDefinition](concepts/registry-and-register-metadata/g2pregisterdefinition.md) |

Two habits that make this class of problem self-limiting:

* **Read the target table's columns from `information_schema` at run time**
  rather than hard-coding a list. A column renamed upstream then degrades to a
  clear error instead of a silently skipped insert.
* **Wrap optional inserts in a `SAVEPOINT`.** Without one, a failed statement
  poisons the surrounding transaction and the final `COMMIT` rolls back
  everything the loader did.

## 11. A register tab's label is a translation key

`g2p_register_ui_tabs.tab_label` must be lowercase letters, digits and
underscores (e.g. `agent_profile_tab`, usually the tab's own `tab_id`), and the
text the staff portal shows comes from the registry's English (and other)
`domain_translation`, keyed by that label. Intake form tabs have no such rule.

**Symptom:** a label like `Profile` seeds without complaint and even renders the
first time. The platform caches tab metadata, and when it reads a tab back from
the cache it checks the label: from then on, opening a record shows
`SYS-ERR-001 - UNEXPECTED_ERROR`, and the staff API logs "tab_label must be
lowercase with underscores only". A key with no translation shows the key itself
as the tab's name.

**Check:** assert every `tab_label` in the seed SQL matches `^[a-z][a-z0-9_]*$`
and has an entry in the registry's `domain_translation`. Note that
`registry_languages` seed files replace the whole translation set: add the tab
texts in the same file, or in one that sorts after it.

## The check suite

None of these need a cluster, a database or credentials — they read the
repository (and, for the §8 code checks, a checkout of the country pack in
openg2p-data), and they run in well under a second. Add them as
`test/test_metadata_consistency.py` alongside the inherited pin guard, and wire
them into CI on every push.

**Start from the [Disability Registry's file](https://github.com/OpenG2P/disability-registry/blob/develop/test/test_metadata_consistency.py)**
and change:

* the paths and register names, to yours;
* the dropdown and enum checks, which read code lists kept in that repository:
  compare with the country pack instead (§8);
* the test that consent scopes are keys of the outbound template: remove it, since
  scopes no longer come from the template (§4). The Farmer Registry's
  [`test_data_scopes.py`](https://github.com/OpenG2P/farmer-registry/blob/develop/test/test_data_scopes.py) checks a scope catalogue.

What the suite should cover:

| Check | Catches |
|---|---|
| every `widget-data-path` names a real column | §1 |
| every table `column-key` names a real column | §1 |
| every dropdown `attribute_id` exists in the country pack | §8 |
| enum values and loader/template codes exist in the pack | §8 |
| generated translations cover every UI key | §8 |
| every section is reachable from a tab | invisible sections |
| tab-sections reference existing tabs and sections | dangling references |
| register ids are consistent across metadata files | typo'd frozen UUIDs |
| data scopes your extension ships name real sections and fields | §4 |
| AWE policy keys match between registry and AWE seeds | §9 |
| every register `tab_label` is a lowercase key with a translation | §11 |
| every seed `INSERT` has `ON CONFLICT` | §6 |
| templates referenced by metadata exist on disk | missing template |
| the `RP_VERSION` pin is identical everywhere | image/chart drift |
| every Dockerfile declares a pin | a floating base image |

{% hint style="success" %}
The sanity suite proves a **deployed** registry is serving. These prove the
**repository** is coherent,
and they do it before anything is published. You want both.
{% endhint %}
