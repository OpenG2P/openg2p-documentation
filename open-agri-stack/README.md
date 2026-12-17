---
description: Open digital public infrastructure for agriculture.
---

# OpenAgriStack (OAS)

OpenAgriStack is **open-source digital public infrastructure (DPI) for agriculture**. A country deploys it so that the services farmers need (credit, insurance, subsidies, OAN (marketplace), advisory) can draw on trusted farmer data, **with the farmer's consent**.

## Key features

* **Distributed registries.** Each department runs its own registry and keeps its own data; OpenAgriStack brings them together without centralising any of it ([Registries](registries/README.md#each-registry-is-sovereign)).
* **Four reference registries, ready to deploy:** [Farmer Registry](../products/registry/farmer-registry/README.md), [Crop Sown Registry](../products/registry/crop-sown-registry/README.md), [Livestock Registry](../products/registry/livestock-registry/README.md) and [Agents Registry](../products/registry/agents-registry/README.md).
* **Consent-based data sharing.** Banks, insurers and agritechs get farmer data only with the farmer's consent, checked on every request ([Consent](architecture/consent.md)).
* **Powerful catalogues.** One national vocabulary for crops, seeds, inputs, livestock, land and locations, shared by every registry ([Catalogue](architecture/catalogue.md)).
* **Verifiable credentials.** Registries issue tamper-proof ID cards to farmers and agents, with a QR code that verifies offline ([VC Issuance](../platform/platform-services/vc-issuance/README.md)).
* **Open source, open standards.** MPL 2.0; DCI registry APIs, W3C Verifiable Credentials, OpenID Connect and DEPA-style consent. No vendor lock-in ([Standards](architecture/standards.md), [licence](../license.md)).
* **Integrate once, reach every registry.** One onboarding, one consent and one call return data from many departments ([Exchange](architecture/exchange.md), [Partner Guide](partner-integration-guide.md)).
* **Three locks on every byte shared.** The partner's policy, the department's policy and the farmer's consent ([Data-Sharing Policies](architecture/data-sharing-policies.md)).
* **Insights out of the box.** Ready-made dashboards and map drill-down ([Reporting and Analytics](../platform/platform-services/reporting-and-analytics/README.md)).
* **Built to scale** ([Performance and Capacity](performance/README.md)).
* **Production-grade deployment on Kubernetes** ([Deployment](deployment/README.md), [Production](deployment/production.md)).
* **A foundation for farmer services networks.** A natural building block for networks such as the Open Agri Network (OAN), and usable on its own without one ([OpenAgriStack and OAN](#openagristack-and-oan)).

## At a glance

<figure><img src="../.gitbook/assets/open-agri-stack-overview.svg" alt="OpenAgriStack. Above it, farmer services offered by banks, insurers, government programmes and agritechs, with the farmer's consent; for example credit, insurance, subsidies, OAN (marketplace), advisory and more. A use case for a farmer reaches OpenAgriStack through its API. OpenAgriStack has three layers: the Exchange for consented data sharing (Composite, consent with national-ID login, Partner Management); the registries, systems of record, each run by its own department and each issuing verifiable credentials (Farmer Registry, Crop Sown Registry, Livestock Registry, Land Registry); and the catalogues, a public common vocabulary (crop, seed, inputs, livestock, location, land)."><figcaption><p>Concept: OpenAgriStack makes farmer data available, with consent, to the farmer services offered in a country</p></figcaption></figure>

## What OpenAgriStack does

OpenAgriStack lets service providers (banks, insurers, government programmes, agritechs) get the farmer data they need for a service, **only with the farmer's consent**. The farmer proves who they are with the national ID and agrees to what is shared, for what purpose and for how long. Each registry releases only what the consent and its own department allow, and every access is recorded.

## The layers

### Farmer services

The services that use OpenAgriStack's data sit above it. They can be anything a country offers farmers: loans, insurance, subsidies, market linkages, advisory. They reach OpenAgriStack through its API, or through a farmer services network such as OAN ([below](#openagristack-and-oan)).

### Exchange

The **Exchange** is where service providers (partners) onboard once and ask for farmer data. It collects and checks the farmer's consent, decides which partner may ask for what, and queries several registries in one request. Data is shared through **use cases**, which partners are assigned when they are onboarded ([Use Cases](architecture/use-cases.md)). A registry can also be used directly, without the Exchange. More: [The Exchange](architecture/exchange.md).

### Registries

The **registries** are the systems of record, each run by its own department. Registries envisaged in OpenAgriStack today:

* **[Farmer Registry](../products/registry/farmer-registry/README.md):** who the farmers are, their households and holdings.
* **[Crop Sown Registry](../products/registry/crop-sown-registry/README.md):** what each farmer grows, plot by plot and season by season.
* **[Livestock Registry](../products/registry/livestock-registry/README.md):** animals, their owners and the vets who serve them, and each animal's births, vaccinations, treatments, sales and deaths; shared with the farmer's consent.
* **[Agents Registry](../products/registry/agents-registry/README.md):** the agents who serve farmers (e.g. extension agents), their assignments and trainings; for managing agents, not shared with partners.
* **Land Registry:** parcels, holdings and tenure.

More can be added as a country needs them. All registries identify the farmer by the **Farmer ID** the Farmer Registry issues; the national ID is used to authenticate the farmer. Each registry also issues verifiable credentials to farmers. More: [Registries](registries/README.md).

### Catalogues

The **catalogues** are the common vocabulary every registry and service uses: crops, seed varieties, farm inputs (fertilisers, pest control, machinery, irrigation), livestock, locations, land. They are defined once for the country, and can be published openly. More: [Catalogue](architecture/catalogue.md).

## OpenAgriStack and OAN

OpenAgriStack stands on its own: any authorised partner uses it through its API. A country that also runs an agricultural services network such as the Open Agri Network (OAN), built on Beckn, can make OpenAgriStack one of that network's providers, so partners on the network reach it with the same order mechanism they use for everything else. That is a proposal, described in [Interoperability with OAN (Beckn)](roadmap/oan-interoperability.md).

<figure><img src="../.gitbook/assets/open-agri-stack-oan-overview.svg" alt="OAN above OpenAgriStack. OAN holds use cases of value to the farmer, for example access to credit, access to market, grievance, access to payment, and more. A use case for a farmer reaches OpenAgriStack through Beckn or OpenAgriStack's own API. OpenAgriStack has the Exchange for consented data sharing, the departments' registries and the public catalogues."><figcaption><p>Concept: OpenAgriStack with OAN on top (proposal)</p></figcaption></figure>

## Licence and ownership

OpenAgriStack is available under the **Mozilla Public License 2.0** ([licence](../license.md)). It is owned and maintained by the International Institute of Information Technology, Bangalore ([IIITB](https://www.iiitb.ac.in/)). Each version's modules and their source code: [Versions](versions/README.md).
