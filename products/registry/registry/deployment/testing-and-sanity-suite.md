---
description: >-
  The smoke checks every registry runs on install and upgrade, the repository
  checks that run in CI, and the platform's own functional tests.
---

# Testing & the sanity suite

A registry is tested in three places:

| Where | What | When |
|---|---|---|
| **The deployed registry** | The **sanity suite**: smoke checks that the APIs are up and wired | Every install and upgrade, as a Helm hook Job |
| **The registry's repository** | Checks that the configuration is coherent: field names resolve to real columns, dropdowns have datasets, seed SQL can be re-run | CI, on every push |
| **The registry platform** | The platform's own API and UI functional tests (`registry-platform/functional-testing`) | CI, on every pull request to the platform |

## The sanity suite

The platform ships the suite as an image, `openg2p-registry-sanity-tests` (source in `registry-platform/test/sanity`). After every install and upgrade a Job runs it against the deployed registry. It checks that:

* the Partner API answers and serves DCI search;
* when the Agent Portal API is deployed, it answers, its credential issuance routes are all there or all absent (issuance on or off), and issuance refuses a caller with no agent token.

It needs nothing beyond the registry itself (no Partner Management, Consent Manager or login) and **creates no data**, so it is safe in every environment, production included. A check for a component that is not deployed, such as the Agent Portal, is skipped rather than failed.

The checks do not depend on the registry's fields, so every registry built on the platform runs the platform's image as it is. A registry needs no sanity image of its own.

{% hint style="info" %}
**Upgrading a registry that built its own sanity image.** Earlier versions had an opt-in e2e tier, and a registry extended it by building an image `FROM openg2p-registry-sanity-tests` with its own fixtures and e2e tests. That tier is gone. The image now runs only the smoke checks and ignores any other test files in the image. Remove the registry's own sanity image (its `docker/sanity-tests` and its build entry), point `registry.sanity.image` back at the platform's, and drop the old `registry.sanity.*` e2e values: they are no longer read.
{% endhint %}

### Settings

In the Rancher form, under **Sanity** (the values are `sanity.*` in the platform chart, `registry.sanity.*` in a registry built on it):

| Setting | Value | Default | Meaning |
|---|---|---|---|
| Run Sanity Tests | `sanity.enabled` | On | Run the Job on every install and upgrade |
| Sanity - Fail the Deploy on Test Failure | `sanity.failOnError` | On | A failing check fails the install or upgrade. Skipped checks do not. Turn off only where a red deploy is worse than an unverified one; the results are then only in the Job's log |
| Sanity - API Readiness Timeout (s) | `sanity.readinessTimeout` | 180 | How long the Job waits for the Partner API before it starts. Raise it on a slow cluster |

The Job's pod, `<release>-sanity`, is kept after it finishes, so its log can be read until the next install or upgrade replaces it.

### Running it from a laptop

`run-local.sh`, in `registry-platform/test/sanity`, port-forwards the registry's APIs and runs the same checks locally. Run it from that folder:

```bash
NS=trial RELEASE=fr ./run-local.sh
```

## The tests that need no cluster

The sanity suite proves a **deployed** registry is serving. A second, much cheaper set proves the **repository** is coherent — field names resolving to real columns, dropdowns having datasets, consent scopes existing in the DCI template, seed SQL being re-runnable — and runs in CI on every push, before anything is published.

Those checks catch a class of failure the sanity suite cannot see early enough, because it is silent: see [Contracts that fail silently](../developer-zone/building-a-registry/contracts-that-fail-silently.md). Every registry should ship them.
