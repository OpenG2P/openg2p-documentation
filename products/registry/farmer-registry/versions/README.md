---
description: Where Farmer Registry releases and changelogs are published.
---

# Versions

Every version, with its changes: [Farmer Registry changelog](https://openg2p.github.io/versions/farmer-registry/CHANGELOG.html). All OpenG2P components are indexed at [openg2p.github.io/versions](https://openg2p.github.io/versions/). Which version of each registry is in each [OpenAgriStack (OAS)](../../../../open-agri-stack/README.md) release: [OAS versions](../../../../open-agri-stack/versions/README.md).

## Releases

Releases are tagged `N.N.N` in the [`farmer-registry`](https://github.com/OpenG2P/farmer-registry) repository and lead the changelog. Between releases, release candidates (`N.N.N-rc.N`) and develop builds (`0.0.0-develop.N`) are published too: in Rancher, tick **Show pre-release versions** to see them. How versions are derived, frozen and promoted: [Helm & Docker Versioning Strategy and CI](../../../../releases/helm-docker-versioning-and-ci/README.md).

## What is published

Every image and the Helm chart built from a commit carry the same version, so a chart version tells you exactly which images it deploys.

| Artifact | Where |
| --- | --- |
| Helm chart `openg2p-farmer-registry` | [`openg2p-helm`](https://openg2p.github.io/openg2p-helm) |
| Docker images | Docker Hub `openg2p/openg2p-farmer-registry-<name>`: `staff-api`, `partner-api`, `agent-portal-api`, `celery`, `db-seed`, `staff-ui`, `agent-ui` |

## The Registry Platform version

The registry extends one [Registry Platform](https://openg2p.github.io/versions/registry-platform/CHANGELOG.html) version, which moves only when it is bumped. It is pinned in three places: the Dockerfiles (`ARG RP_VERSION`), the chart's `openg2p-registry` dependency, and the Staff Portal's UI source (`ui/staff-ui/deps.json`). `scripts/bump-rp-version.sh` moves the first two together, and CI fails the build if they differ; the UI source is set with them by hand ([Domain registry charts](../../../../products/registry/registry/deployment/README.md#domain-registry-charts)).

## Earlier versions

The changelog lists every release. Develop builds and release candidates from earlier periods are listed in the older catalogues:

| Earlier catalogue | What it holds |
|---|---|
| [GitLab catalogue](https://openg2p.gitlab.io/versions/registry-farmer-registry/CHANGELOG.html) | develop builds and release candidates from the GitLab period |
| [previous GitHub catalogue](https://openg2p.github.io/openg2p-packaging/farmer-registry/CHANGELOG) | develop builds and release candidates from before that |
