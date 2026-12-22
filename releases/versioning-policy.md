---
description: What OpenG2P version numbers mean, how releases are tagged, and where they are cut from.
---

# Versioning policy

This page is the OpenG2P versioning policy for all repositories, products and artifacts. How the CI turns it into Docker image and Helm chart versions is described in [Helm & Docker Versioning Strategy and CI](helm-docker-versioning-and-ci/README.md); the step-by-step tagging instructions are in [Cutting a release](helm-docker-versioning-and-ci/cutting-a-release.md).

## What the numbers mean

OpenG2P follows [Semantic Versioning 2.0](https://semver.org/spec/v2.0.0.html). A release version is `MAJOR.MINOR.PATCH`:

| Change since the last release | Next version | Example |
| --- | --- | --- |
| Only bug fixes, no change in behaviour that users rely on | **patch** | `1.3.2` → `1.3.3` |
| New features or new behaviour, backward compatible | **minor** | `1.3.2` → `1.4.0` |
| Breaking changes: removed or changed APIs, configuration or data that need an upgrade step | **major** | `1.3.2` → `2.0.0` |

The version is decided by what the release contains, not by the branch it is tagged on. Before tagging, look at everything since the last release (`git log <last-tag>..HEAD`). If any of it is a feature, the release is at least a minor one.

**Products** such as OpenAgriStack have their own version, and the same rule applies to it: a product patch may only take patch releases of its components. If a component moves to a new minor version, the product moves to a new minor version too.

## Tags

* A release is a Git **tag** with the bare version: `1.3.0`, not `v1.3.0`. A bare `N.N.N` means a stable release; anything with a suffix (`-rc.N`, `-develop.N`) is a pre-release.
* Use an **annotated** tag (`git tag -a`). Its message becomes the release notes.
* A tag is never moved or reused once it is published. A fix is released as the next patch.
* Libraries that already use a `v` prefix (for example `v1.3.0`) may keep it.

## Where releases are tagged

There are two ways to cut a release. Both are valid.

* **On `develop`.** Tag the commit on `develop` directly when `develop` holds exactly what the release should contain. This suits one-off releases and products that are released often.
* **On a release line.** A release line is a branch named `MAJOR.MINOR`, for example `1.3`. It carries the `1.3.x` patches while `develop` moves on to the next minor version. One branch holds the whole series: `1.3.0`, `1.3.1`, `1.3.2` are tags on it.

Create a release line from the last tag as soon as you need to patch a release and `develop` already has features in it. Only fixes go on a release line; new features go to `develop` and ship in the next minor release.

Fixes made on a release line are merged back into `develop`, so they are not lost and `develop` does not fall behind the released code.

Never create a branch named after a full version, such as `1.3.0`. The branch is `1.3`; the tag is `1.3.0`.

## Pull requests

Pull requests go to `develop`, the default branch of most repositories. A fix for a released version goes to its release line, for example `1.3`, and is then merged into `develop`.

## Odoo repositories

Odoo repositories prefix their branch names with the Odoo version: `17.0-develop`, `17.0-1.3`. Tags do not carry the prefix. Module versions in `__manifest__.py` follow [Odoo versioning](https://setuptools-odoo.readthedocs.io/en/latest/#versioning), but they are not updated for every release, so trace the exact code by the repository tag.

## Docker images and Helm charts

Images and charts carry the version of the commit they were built from, derived by CI from Git:

| Version | Meaning |
| --- | --- |
| `1.3.2` | a release |
| `1.3.3-rc.41` | a release candidate built on the `1.3` release line |
| `0.0.0-develop.39` | a build of `develop` |
| `develop` | a moving alias for the newest `develop` build; never pin it |

Every version except the `develop` alias is immutable. Deployments pin a release or a specific build. See [Helm & Docker Versioning Strategy and CI](helm-docker-versioning-and-ci/README.md).

## Older conventions

Older repositories have tags with a `v` prefix (`v1.2.0`) and branches named after full versions (`1.1.0`). They are kept for history. Do not create new ones.

All released versions are listed in the [OpenG2P Versions](https://openg2p.github.io/versions/) catalogue.
