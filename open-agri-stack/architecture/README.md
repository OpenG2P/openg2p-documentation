---
description: How OpenAgriStack is put together.
---

# Architecture

**Registries are distributed.** [OpenAgriStack](../README.md) does not assume that all registries sit in one department or one system. Each department runs its own registry, in its own install and often its own cluster, for its own work, and stays in control of its data. The **Exchange** is one more install above them: it lets a partner onboard once and use one farmer consent across several registries, without centralising any data. A registry works the same with or without the Exchange.

<figure><img src="../../.gitbook/assets/open-agri-stack-components.svg" alt="OpenAgriStack in layers: the partner on top; the Exchange, its own install behind its own ingress (Partner Consent Portal, Composite, eSignet, Consent Manager, Partner Management, catalogue, Audit Manager); below it the departments, each running its registry install behind its own ingress with its own Consent Manager, Partner Management, catalogue and Audit Manager (Department A: Farmer Registry; Department B: Crop Sown Registry). Paths: A, a partner uses one registry directly; B1 to B6, distributed registries through the Composite; C, one registry as a partner of another"><figcaption><p>Components of OpenAgriStack, across departments</p></figcaption></figure>

## The Exchange

Its own install ([Exchange](exchange.md)). **Everything goes through a use case:** a partner never asks for arbitrary data, only for a use case it is assigned (for example a farmer's loan profile), which says exactly what is read from each registry ([Use Cases](use-cases.md)).

| Component | Role |
| --- | --- |
| [Composite](../composite/README.md) | The partners' entry point: runs approved use cases across registries and returns one signed answer; keeps no farmer data |
| Partner Consent Portal (part of the [Consent Manager](../../consent-management/README.md)) | Partner staff raise consent requests and record the farmer's consent and evidence |
| [Consent Manager](../../consent-management/README.md) | Holds the farmers' consents; issues a consent token per registry for each query |
| [Partner Management](../../platform/platform-services/partner-management/README.md) | Partners, their keys, and the use cases each may call |
| eSignet | The farmer's login with the national ID |
| [Catalogue](catalogue.md), Audit Manager | The shared codes; who asked for what |

## Department registries

Each department is its own install, with its registry and its own services:

| Component | Role |
| --- | --- |
| Registry ([Farmer Registry](../../products/registry/farmer-registry/README.md), [Crop Sown Registry](../../products/registry/crop-sown-registry/README.md), [Livestock Registry](../../products/registry/livestock-registry/README.md)) | The system of record; serves its partners through its partner API ([Registries](../registries/README.md)) |
| Consent Manager | Checks each consent, including the Exchange's consent tokens |
| Partner Management | The department's partners, and what it releases to the Composite (the Composite's scope policy) |
| [Catalogue](catalogue.md), Audit Manager | The same codes as every install (one country pack); who accessed the department's data |

Registries are joined on the farmer's Farmer ID; the national ID only authenticates the farmer. Other departments (Land, …) follow the same pattern, as the Livestock Registry does.

## Infrastructure

Each install is a namespace on Kubernetes, installed with the OpenG2P Helm charts. A department runs its own cluster; the Exchange runs in its own or shares one. The ingress of each cluster (Nginx, Istio) is the API gateway: TLS, routing and edge limits. Each service checks the caller's signature against its Partner Management, and the Composite enforces per-partner rate limits ([API Gateway](networking-and-gateway.md)). Installs call each other only over public hostnames with signed requests; staff portals can stay on an internal gateway. Installing: [Deployment](../deployment/README.md).

## Who uses OpenAgriStack

The people and systems that use the installs above, and where each of them comes in:

| Who | Where they come in |
| --- | --- |
| Department staff | The registry's Staff Portal: register and update records, approve changes ([Registries](../registries/README.md)) |
| Field agents | The registry's [Agent Portal](../../products/registry/registry/features/agent-portal.md): issue a farmer their ID card (a verifiable credential) |
| Partner (bank, insurer, agritech) | Its system calls the Composite (path B below) or one registry directly (path A); its staff raise consent requests in the Partner Consent Portal ([Partner Guide](../partner-integration-guide.md)) |
| Farmer | Calls no API: gives consent to a partner, proving who they are with the national ID through eSignet ([Consent](consent.md)) |

## Data-sharing paths

The letters in the diagram:

**A — a partner uses one registry directly (no Composite).** The partner is onboarded in that registry's Partner Management, with a scope policy for that registry, and calls the registry's partner API (DCI): searching a farmer by ID with no consent (the registry's Consent Manager finds the one it holds), or, if its policy allows, with a consent it signed itself. The registry checks the signature at its own Partner Management and the consent at its own Consent Manager, and releases only the effective scopes. Every registry shares data this way, Composite or not.

**B — distributed registries, through the Composite** (the OAN layer). The partner onboards once, in the Exchange, and uses one consent for several registries. The Composite runs only approved use cases (each a configuration file, such as `loan-profile`); there is no general query engine across registries. Its steps, in order, are the arrows B1 to B6 in the diagram:

1. **B1 — Consent request.** The partner asks for the farmer's consent at the Exchange's Consent Manager, for example from the Partner Consent Portal, from a consent template (a use case granted to the partner, published by the Composite).
2. **B2 — Consent.** The farmer gives it through one of several mechanisms ([consent](consent.md#how-a-farmer-gives-consent)), always proving who they are with the national ID (eSignet). Once it is active, the partner can use it.
3. **B3 — Query.** The partner's system sends a signed query to the Composite with the consent's ID, or with none (the Exchange's Consent Manager finds it), or, if its policy allows, a consent the partner signed.
4. **B4 — Consent tokens.** The Composite checks the partner's use-case policy, then asks the Exchange's Consent Manager for one signed consent token per registry, sending the use case's purpose, the scopes it needs and the policy's limits.
5. **B5 — Search.** The Composite searches each registry with its consent token, through that department's ingress.
6. **B6 — Check.** Each registry checks its consent token at its **own** Consent Manager, which trusts the Exchange's consent tokens: it checks them offline with the Exchange CM's public keys and never calls the Exchange, and applies the Composite's scope policy (in its Partner Management).

**C — registry to registry.** A registry that needs another's data is simply one of its partners: onboarded in its Partner Management with a scope policy there, no Composite involved. The reference design is crop activity from the Crop Sown Registry kept in the Farmer Registry, through the registries' outgestion and ingestion and a small relay (not built): [registry data sync](../roadmap/registry-data-sync.md), including [how it would be set up](../roadmap/registry-data-sync.md#how-it-would-be-set-up). Sharing of this kind usually rests on a mandate rather than each farmer's consent; a Partner Management policy for that (a standing permission for a purpose) is on the [Roadmap](../roadmap/README.md).

**To each department, the Composite is one partner,** and the department decides at its own boundary what leaves its registry ([Composite as a partner](exchange.md#composite-as-a-partner), [request flow](request-flow.md)). Beckn is used only at the OAN layer, for discovery; it does not carry registry data ([Interoperability with OAN](../roadmap/oan-interoperability.md)).

Each version's components and their source code: [Versions](../versions/README.md).
