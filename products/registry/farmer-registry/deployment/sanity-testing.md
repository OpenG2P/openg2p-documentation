---
description: >-
  Running the Farmer Registry's sanity smoke tests and reading the results.
---

# Sanity testing

This page lists the steps and choices. What the tests check: [Testing & the sanity suite](../../registry/deployment/testing-and-sanity-suite.md) (all registries).

The Farmer Registry runs the registry platform's smoke tests, from the platform's own image, as the Job `<release>-sanity` on every install and upgrade (**Run Sanity Tests**, on by default). They check that the Partner API is live and serves DCI search, and that the agent portal's API is live and refuses to issue a credential without a login. They need no login and create nothing, so they are safe in every environment, including production.

By default a failing test fails the install (**Sanity - Fail the Deploy on Test Failure**). Turn that off only where an unverified deploy is better than a failed one.

## Read the results

```bash
kubectl -n <namespace> logs job/<release>-sanity
```

The finished pod is kept, so the log stays readable until the next run.

* A test that **skips** checks a component this install does not run (e.g. the agent portal turned off). Skips do not fail the install.
* A test that **fails** found an API that is not answering as it should. Check that API's pod first.
* No `<release>-sanity` Job at all means an earlier Job failed. See [Install sequence](data-seeding.md#install-sequence).

A signed, consented search through the [OpenAgriStack (OAS)](../../../../open-agri-stack/README.md) Exchange is checked end to end after install by the [OAS test script](../../../../open-agri-stack/deployment/testing.md), not by these tests.
