---
description: >-
  Everything a domain extension must (and may) implement for the platform to
  load it correctly
---

# Extensions Contract

For each `REGISTER`, `TABLE`, or `PROGRAM_REGISTER` in `g2p_register_definitions`:

<table><thead><tr><th width="216">Artefact</th><th>Class name</th></tr></thead><tbody><tr><td>Live ORM</td><td><code>G2PRegister{Mnemonic}</code></td></tr><tr><td>History ORM</td><td><code>G2PRegisterHistory{Mnemonic}</code></td></tr><tr><td>Intake ORM</td><td><code>G2PIntakeForm{Mnemonic}</code></td></tr><tr><td>Live schema</td><td><code>G2PRegisterSchema{Mnemonic}</code></td></tr><tr><td>History schema</td><td><code>G2PRegisterHistorySchema{Mnemonic}</code></td></tr><tr><td>Intake schema</td><td><code>G2PIntakeFormSchema{Mnemonic}</code></td></tr><tr><td>Domain service</td><td><code>G2PRegisterDomainService{Mnemonic}</code></td></tr></tbody></table>

An `ACTIVITY` register follows a different contract (`G2PActivity{Mnemonic}` and its companions): see [Activity Register Design](../../../../design/activity-register.md).

Export all classes from package `__init__.py` files. `CORE_TABLE` registers (e.g. `Score`) use core ORM - seed metadata only; optional `G2PScoreComputeService{Type}`.

***

#### Domain service methods

| Method                         | Required             | Purpose                                                                                               |
| ------------------------------ | -------------------- | ----------------------------------------------------------------------------------------------------- |
| `validate_domain_attributes`   | **Yes**              | Business rules before intake save / change-request create                                             |
| `construct_record_name`        | **Yes**              | Display name for live register rows and change requests                                               |
| `construct_search_text`        | **Yes**              | Full-text search string                                                                               |
| `construct_intake_record_name` | Recommended override | Display name for intake-form rows; default appends `application_reference` to `construct_record_name` |
| `pre_approve`                  | Optional             | Before approval commits (session available)                                                           |
| `post_approve`                 | Optional             | After approval commits (session available)                                                            |
| `post_ingest`                  | Optional             | After intake → register insert (session available)                                                    |
| `validate_intake_parent_link`  | Optional             | Enforce rules on resolved intake parent links                                                         |
| `validate_intake_submission` | Optional | Check a whole intake submission before it is approved |
| `resolve_contact` | Optional | Where to find the phone or email for notifications; default reads them from the record |

{% hint style="info" %}
Dedup logic is **inherited**. Configure it via `g2p_register_schemas.deduplicate_schema` JSON, not in domain services.
{% endhint %}

{% hint style="warning" %}
`construct_record_name`, `construct_intake_record_name`, and `construct_search_text` are synchronous operations. They cannot query related registers.
{% endhint %}

***

### Package-level requirements

| Component                  | Notes                                                                                                                                                                   |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app.py` Initializer       | `CoreInitializer()` → optional eager domain services                                                                                                          |
| `migrate_database()`       | Must call `create_migrate()` on **every** domain ORM class                                                                                                              |
| `pyproject.toml`           | `name` and `[tool.hatch.version]` point at **your own** package. No source map — see below. A `readme = "README.md"` line means the file must exist, or the build fails |

{% hint style="warning" %}
Celery workers do not run `migrate_database()`, API containers must start first.
{% endhint %}

### The module alias

Your package has one name, and the platform finds it under another:

1. **Your package installs under its own import name** (`openg2p_registry_<domain>_extension`). Do **not** add a `[tool.hatch.build.targets.wheel.sources]` map onto `openg2p_registry_extensions`. That was the pre-1.0 mechanism; it prevents your extension from coexisting with the platform's reference extension in one image.
2. **The platform looks for it as `openg2p_registry_extensions`.** At startup the container entrypoint (`openg2p_registry_staff_api/main.py` and its siblings) registers the module named by `REGISTRY_EXTENSION_MODULE` under that name.

Inside your package, use relative imports.

{% hint style="info" %}
**No factories to write.** The classes that look up your domain services and ID generator (`G2PRegisterDomainFactory`, `G2PIdGeneratorFactory`) are part of the platform. Older extensions carried their own copies in `register_domain/factory/`; those still work, but a new extension should not have the folder.
{% endhint %}

Working example: [Farmer Registry extension, `develop` branch](https://github.com/OpenG2P/farmer-registry/tree/develop/farmer-extension).

***

### Optional components

| Component                      | Location                                | Registration                                                                   |
| ------------------------------ | --------------------------------------- | ------------------------------------------------------------------------------ |
| `G2PIdGeneratorService`        | `register_domain/id_generator/`         | Lazy via factory; keys match Helm `idTypes` (lowercase)                        |
| `G2PScoreComputeService{Type}` | `score_compute/services/`               | Factory; `score_type` in metadata → class name                                 |
| Enrichers                      | `ingestion_pipeline/enricher_services/` | Exact class name in semantic pattern config                                    |
| Jinja templates | `templates/` (one flat folder) | db-seed uploads every file to the object store. Refer to each one in `g2p_registry_documents` and in the incoming or outgoing templates SQL |
