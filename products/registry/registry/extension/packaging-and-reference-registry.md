---
description: >-
  The reference registry the platform runs out of the box, how the domain model
  is selected at runtime, and how the images and chart are built and versioned
---

# Packaging & the reference registry

The images, the single Helm chart, a domain registry's chart and the hostnames are described under [Deployment](../deployment/README.md).

## The reference registry

`registry-platform` bundles a **reference extension** — a minimal but real registry with an **Individual** register and a **Household** register (borrowed, trimmed, from the National Social Registry model). It lives at `registry-platform/reference-extension`.

Because the reference extension is baked into the images, the platform **runs as-is**: `helm install openg2p-registry` (no overlay) brings up a working registry, seeds it, and passes its own sanity suite. This makes the platform demoable and CI-testable on its own.

{% hint style="info" %}
**Do not copy it to build your own registry.** Copy the [Farmer Registry, `develop` branch](https://github.com/OpenG2P/farmer-registry/tree/develop), which is more complete and kept more current. See [Building a Registry](../developer-zone/building-a-registry/README.md).
{% endhint %}

## How the domain model is selected — `REGISTRY_EXTENSION_MODULE`

The platform code imports the domain model by a fixed name (`openg2p_registry_extensions`). At startup each entrypoint **aliases the env-selected module** into `sys.modules`:

```python
_ext = os.environ.get("REGISTRY_EXTENSION_MODULE", "openg2p_registry_extensions")
if _ext != "openg2p_registry_extensions":
    sys.modules["openg2p_registry_extensions"] = importlib.import_module(_ext)
```

So a single environment variable, **`REGISTRY_EXTENSION_MODULE`**, decides which registry runs:

* the reference extension installs under its **own** import name (`openg2p_registry_reference_extension`) and the images default the env var to it;
* a domain extension installs under **its own** name too, and its image sets the env var to that.

Both extensions can therefore **coexist in one image** — the env var selects one; there is no import-name collision and no `pip uninstall` step. (This replaces the older approach of aliasing every extension onto the same import name via `pyproject.toml`.)

## Versioning & CI

A **single** workflow (`build-publish.yml`) builds **all** images + the chart at **one version per commit**, and rewrites every chart image tag to that version so images and chart stay locked together. The `ui-widgets` npm library is the only separately-versioned artifact.

**Widget changes reach the staff UI one build later.** The staff UI does not build the widgets from the repository's `ui/ui-widgets` source: it installs the published `@openg2p/registry-widgets` package at the version pinned in `ui/staff-ui/package.json`. On a push to `develop` that changes the widgets, two workflows run side by side: the npm workflow publishes a new widgets version and commits the staff UI's new pin with `[skip ci]`, while the image build uses the old pin. The staff UI image therefore gets the new widgets on the next build of `develop`: the next push, or a manual run of `build-publish.yml`. On release-candidate branches the image build waits for the widgets release instead.

* Scheme, derivation and lockstep rules: [**Helm & Docker versioning and CI**](../../../../releases/helm-docker-versioning-and-ci/).
* Released versions / changelog: [**Registry Platform changelog**](https://openg2p.github.io/versions/registry-platform/CHANGELOG.html).
