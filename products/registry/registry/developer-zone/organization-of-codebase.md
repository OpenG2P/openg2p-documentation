# Organization of Codebase

{% hint style="info" %}
**Source code:** [github.com/OpenG2P/registry-platform](https://github.com/OpenG2P/registry-platform)
{% endhint %}

{% hint style="warning" %}
**The Registry codebase has been consolidated.** All platform code — the core library, the APIs, the Celery runtimes and the UI — now lives in a **single repository, `registry-platform`**. The older split repositories (`openg2p-registry-gen2-*`) are being **deprecated**. See [Deprecated repositories](organization-of-codebase.md#deprecated-repositories) below.
{% endhint %}

## The platform repository: `registry-platform`

[**`registry-platform`**](https://github.com/openg2p/registry-platform) holds the entire OpenG2P Registry platform in one place — all libraries, APIs, Celery runtimes and UIs:

```
registry-platform/
├── core/
│   └── openg2p-registry-core              Core library: ORM models, schemas and
│                                          business logic. Packaged into each
│                                          image, not deployed on its own.
├── apis/
│   ├── openg2p-registry-staff-api         APIs for the Staff Portal
│   ├── openg2p-registry-partner-api       APIs for partners
│   ├── openg2p-registry-bene-api          APIs for the Beneficiary Portal
│   └── openg2p-registry-agent-portal-api  APIs for the Agent Portal
├── celery/
│   ├── openg2p-registry-celery-beat       Periodic task scheduler. Must run as
│   │                                      exactly one instance (pod).
│   └── openg2p-registry-celery-worker     Background workers. Add pods to handle
│                                          higher volumes.
├── ui/
│   ├── staff-ui                           Staff Portal (Next.js)
│   ├── agent-ui                           Agent Portal (Next.js)
│   └── ui-widgets                         Shared UI widget library
├── docker/                                Dockerfiles for the API, Celery, db-seed
│                                          and sanity test images
├── helm/openg2p-registry                  The Helm chart that deploys any registry
├── reference-extension/                   A small registry that keeps the platform
│                                          images runnable on their own
└── test/, functional-testing/             Sanity suite and functional tests
```

The APIs, Celery and the UIs are built into Docker images. `openg2p-registry-core` and `ui-widgets` are libraries those images include.

## The platform is installable, and registries extend it

`registry-platform` **publishes its own Docker images and Helm chart**, and ships a
runnable **reference registry** (Individual + Household) so it can be installed and
tested on its own. A domain registry does not re-assemble the platform — it
**extends** the published artifacts with its own domain.

```mermaid
graph LR
    A["registry-platform<br/>(images + Helm chart + reference registry)"] --- P((" <b>+</b> ")) --- B["Domain extension<br/>(models, seed, tests, values overlay)"] --- E((" <b>=</b> ")) --- C["A registry<br/>(NSR, Farmer Registry, …)"]
    style A fill:#e8f4fd,stroke:#2196F3,color:#000
    style B fill:#fff3e0,stroke:#FF9800,color:#000
    style C fill:#e8f5e9,stroke:#4CAF50,stroke-width:2px,color:#000
    style P fill:#fff,stroke:#999,color:#000
    style E fill:#fff,stroke:#999,color:#000
```

How that works: [Extension](../extension/README.md).
To build one: [Building a Registry](building-a-registry/README.md).

## Domain registries

Each domain registry has its own repository, which holds only what is specific to that domain. The most complete and current one is the [Farmer Registry](../../farmer-registry/README.md) ([source, `develop` branch](https://github.com/OpenG2P/farmer-registry/tree/develop)); use it as the reference for your own. The others are listed under [Registry](../../README.md).

A domain registry's repository provides:

1. **A domain extension**: its registers, schemas, services and metadata SQL (e.g. `farmer-extension/`).
2. **Thin Docker images**: a few lines each, built `FROM` the platform's images, adding the extension.
3. **A wrapper Helm chart**: it depends on the platform's `openg2p-registry` chart at a pinned version and adds the registry's own values. It has templates only for what the platform does not cover, such as the registry's dashboards.

It does not copy the platform's code, Dockerfiles or chart templates. Folder by folder: [Anatomy of an extension](building-a-registry/anatomy-of-an-extension.md).

## Deprecated repositories

The following repositories are being **deprecated** in favour of `registry-platform` and the domain registry repositories:

| Deprecated repository                   | Replaced by                                                   |
| --------------------------------------- | ------------------------------------------------------------- |
| `openg2p-registry-gen2-core`            | `registry-platform/core/openg2p-registry-core`                |
| `openg2p-registry-gen2-apis`            | `registry-platform/apis/*`                                    |
| `openg2p-registry-gen2-celery`          | `registry-platform/celery/*`                                  |
| `openg2p-registry-gen2-staff-portal-ui` | `registry-platform/ui/staff-ui`                        |
| `openg2p-registry-gen2-ui-widgets`      | `registry-platform/ui/ui-widgets`                             |
| `openg2p-registry-gen2-deployment`      | `registry-platform/helm/openg2p-registry` and `registry-platform/docker`, plus each domain registry's wrapper chart and images |

## External service dependencies

The Registry platform uses these shared services, which are deployed separately.

| Service | Purpose |
| --- | --- |
| **PostgreSQL** | The registry's database |
| **Keycloak** | Sign-in for staff, agents and services |
| **S3 object store** | Documents, photos and templates |
| [**Identity & Access Management**](../../../../identity-and-access-management/README.md) | Roles and permissions, and checking who a user is |
| [**Master Data Service**](../../../../platform/platform-services/master-data-service/README.md) | Geography, and the lists behind every coded field |
| [**Approval Workflow Engine**](../../../../platform/platform-services/approval-workflow-engine/README.md) | Approvals of intake submissions and change requests |
| [**Partner Management**](../../../../platform/platform-services/partner-management/README.md) | Partners, their keys, and what data they may receive |
| [**Consent Manager**](../../../../consent-management/README.md) | Whether a person has consented to sharing their data |
| [**Audit Manager**](../../../../platform/platform-services/audit-manager/README.md) | The audit trail |
| [**Notifications**](../../../../platform/platform-services/notifications/README.md) | Messages to staff and registrants |
| [**WebSub**](../../../../platform/platform-services/websub/README.md) | Publishing registry events to subscribers |
| [**Verifiable Credentials**](../../../../platform/platform-services/vc-issuance/README.md) | Issuing credentials, if the registry does |

The [ID Generator](../../../../platform/platform-services/id-generator/README.md), which creates functional IDs, is installed with the registry itself.

## Versions

The platform's images and Helm chart are built together and carry the same version. Each domain registry has its own version, and pins the platform version it is built on.

Released versions and what changed: [Versions](../versions/README.md).
