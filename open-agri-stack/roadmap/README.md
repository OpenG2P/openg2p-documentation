---
description: What comes next, by version.
---

# Roadmap

What is still to be built in OpenAgriStack after 1.0.0, the first production release: 1.1.0, then 1.2.0 and 1.3.0. OpenAgriStack 1.1.0 items link to their Jira tickets. Each later item says what is to be done and where its design stands: a design page, the approach already decided, or "not designed yet". Country data and registry settings are set by the system integrator for each rollout and are not listed here.

The longer designs are on their own pages: [Generic Exchange](generic-exchange.md), [Interoperability with OAN (Beckn)](oan-interoperability.md), [Registry Data Sync](registry-data-sync.md), [API Metering and Billing](api-metering.md) and [Registry Effectiveness](registry-effectiveness.md).

## OpenAgriStack 1.1.0

The details of each item are in its Jira ticket.

### Functional

1. **Consent from the farmer's own app** — the farmer approves or declines requests, sees and revokes their consents (including assisted ones), and reports one they did not give, in their own app after a national-ID login (scenario 3); no SMS. ([G2P-6026](https://openg2p.atlassian.net/browse/G2P-6026))
2. **Sharing on a mandate** — data shared on a legal basis other than each farmer's consent (programmes, registry-to-registry checks, other departments' staff), set in Partner Management policies and audited. ([G2P-6027](https://openg2p.atlassian.net/browse/G2P-6027))
3. **Finding consents** — search consents by the farmer's ID, consent ID or partner in the Consent Manager console; partners also see the consents they signed. ([G2P-6028](https://openg2p.atlassian.net/browse/G2P-6028))
4. **Registry-to-registry sync** — basic farmer data and crop activity kept in step across registries by publish/subscribe, set up by configuration ([design](registry-data-sync.md)). ([G2P-6029](https://openg2p.atlassian.net/browse/G2P-6029))
5. **Use cases in the Composite console** — create, try and publish use cases in the UI, checked against the departments' scope policies. ([G2P-6030](https://openg2p.atlassian.net/browse/G2P-6030))
6. **Activity register screens from configuration** — widget-driven activity register pages, as for registers ([design](../../products/registry/registry/design/activity-register-ui-configuration.md)). ([G2P-6031](https://openg2p.atlassian.net/browse/G2P-6031))
7. **Insights maps on the Crop Sown Registry** — map drill-down by location for area sown, crops and seasons. ([G2P-6032](https://openg2p.atlassian.net/browse/G2P-6032))
8. **Credentials as VC 2.0** — farmer and agent credentials issued as W3C VC Data Model 2.0 (today 1.1), for paper and wallet, still verifiable in Inji Verify ([design](../../platform/platform-services/vc-issuance/supporting-vc-2-0.md)). ([G2P-6037](https://openg2p.atlassian.net/browse/G2P-6037))

### Hardening

* **Registry Connector signing** — the connector's deliveries accepted by registries that check partner signatures. ([G2P-6033](https://openg2p.atlassian.net/browse/G2P-6033))
* **Composite key rotation without a gap** — no refused registry calls after a key rotation. ([G2P-6034](https://openg2p.atlassian.net/browse/G2P-6034))
* **Consent Manager decisions in the Audit Manager** — the consent check becomes part of a query's audit trail. ([G2P-6035](https://openg2p.atlassian.net/browse/G2P-6035))
* **Request ID end to end** — one ID recorded at every hop of a query. ([G2P-6036](https://openg2p.atlassian.net/browse/G2P-6036))
* **Registry Platform pin in one move** — the version bump script and the CI pin check also cover each registry's Staff Portal UI source, so the three pins cannot disagree. ([G2P-6041](https://openg2p.atlassian.net/browse/G2P-6041))
* **Rejecting an activity correction restores the verified values** — the season's current state and summaries go back to the last verified entry, and no longer keep values that stopped applying. ([G2P-6052](https://openg2p.atlassian.net/browse/G2P-6052))
* **Register lists with each register's own column labels** — every list shows the labels its register configures, without repeating the name and ID columns or dropping configured ones; Livestock's shared column names (ID, Name, Area) can then go. ([G2P-6055](https://openg2p.atlassian.net/browse/G2P-6055))
* **Composite console sessions refresh silently** — a staff session on the Exchange stays signed in past the access-token lifetime, instead of going back through sign-in. ([G2P-6056](https://openg2p.atlassian.net/browse/G2P-6056))

## OpenAgriStack 1.2.0

Farmers and partners, many departments, conveniences.

### Functional

* **Cross-registry figures** — figures that combine registries (e.g. area sown by farmer gender): a consented copy of farmer attributes on activities, or an analytics layer joining the registries. *Design:* not designed yet.
* **Attestation on records** — who verified a record, when and with what evidence, visible to partners: one verification model for entity and activity registers, corrections marked as such, disputes, verification reset on change. Programme approval stays in PBMS. *Design:* [Verification and Correction](../../products/registry/registry/design/verification-and-correction.md#phase-2).
* **Livestock Registry, the rest** — built in 1.0.0 ([Livestock Registry](../../products/registry/livestock-registry/README.md)): an Animal register, a Veterinarian register and a livestock events register, shared with consent, and a source of the Exchange's `loan-profile` use case. Still to do: reduce the Farmer Registry's per-herd Livestock section, and verify vaccinations from a vet's trusted system. *Design:* decided as listed.

### Hardening

* **Registry answers verified by the Composite** — the Composite checks a registry's signature on its answers only when that registry's partner ID is set (`composite.registries.<controller>.partnerId`), which needs the registry's key in the Exchange's Partner Management; until then it relies on TLS. *Design:* decided as stated; the setup steps are to be written.
* **Replay check on partner requests** — a signed request is accepted again within its 5-minute freshness window; remembering `header.message_id` per partner (in the rate-limit Redis) would refuse a repeat. *Design:* decided as stated.
* **Authorised access to the catalogue API** — non-public reads already need a staff or service token; partners still need requests signed with their Partner Management key and per-partner grants, as on the registries' partner APIs, so data that is not fully public can be shared with them. `/public` stays anonymous. *Design:* decided as stated.
* **Partner end dates** — an end date for a partner or its use-case policies, and a renewal step; today a partner stays active until disabled. *Design:* not designed yet.
* **Migrations run once** — as a Helm hook Job instead of in every API on start (an advisory lock already stops runs from colliding). *Design:* decided as stated.
* **Pinned catalogue release in the staff UI** — the registry APIs honour `global.catalogueRelease`; the staff UI still reads the latest. *Design:* decided as stated.

### Farmers, partners and the catalogue

* **Farmer access to their own records** — a farmer portal or app and beneficiary APIs for the Farmer Registry and Crop Sown Registry, to see their records and consents and ask for corrections (the Consent Manager's farmer routes are a start). *Design:* not designed yet.
* **Corrections and grievances with service levels** — a farmer's correction request or grievance (from the farmer app, or assisted at an office) tracked to closure: a timeline per kind, overdue cases, rejection reasons, and whether the farmer confirms it was resolved. Registries already take changes as change requests (AWE); what is missing is the farmer-facing channel, the timelines and these figures. *Design:* not designed yet. *Depends on:* farmer access to their own records.
* **Farmer-readable consent form** — generated from the request: the purpose, the period and, per registry, each data scope in plain language and the farmer's language, instead of a form the partner prepares. *Design:* not designed yet.
* **API metering and billing** — counting each partner's billable calls at the Composite so partners can be charged per call, and departments paid by how often their registry answered: a usage outbox in the Composite, a queue (Kafka), metering (OpenMeter), billing (Lago), quotas from the same meter, a partner usage page and a daily reconciliation against the Audit Manager. The audit records alone are not enough: they can drop events and do not say what was billable. *Design:* [API Metering and Billing](api-metering.md); what is billable is still to be decided.
* **Partner-level limits and daily quotas** — `limits.daily_quota_per_partner` in use cases, and the policy's `max_fetch_frequency` and `data_life` enforced (today recorded only), counted in the Redis that holds the rate-limit buckets. *Design:* [rate limiting](../composite/rate-limiting.md#later).
* **A published schema per use case** — an endpoint serving each use case's JSON Schema (`response.schema`), and responses checked against it. *Design:* decided as stated.
* **Catalogue: registries on its API only** —
  * entity registers record the catalogue versions they used (activities already do), and accept an unchanged retired value when a record is edited;
  * the staff UI stops using the legacy `/attributes` and `/geo` reads (geo levels already come from `/catalogue`);
  * the National Social Registry moves its seeded lists to catalogue datasets;
  * the Farmer Registry's maps stop assuming three levels with Ethiopian names (its reporting views already work for any levels);
  * the Disability Registry chart drops `syncGeoWidgets` and `loadGeoData`.

  *Design:* registries read the catalogue only through its API ([consumers](../../platform/platform-services/master-data-service/consumers.md)).
* **Catalogue: edit rights per publisher** — only the dataset's publisher (department) edits and approves it, instead of anyone with the catalogue permissions. *Design:* not designed yet.
* **Public catalogue on the internet** — a public gateway, DNS and TLS, and the choice of which datasets go public; decide whether a published version not yet in effect stays hidden from `/public`. *Design:* [public catalogue](../../platform/platform-services/master-data-service/public-catalogue.md).

### Many departments

* **Across departments** —
  * shared services by URL in the registry charts (catalogue, Exchange Consent Manager), and setup jobs that call service APIs instead of writing into another service's database;
  * a gateway between departments with mutual TLS (a client certificate per department) on top of signed requests; site-to-site WireGuard documented as the alternative for a few departments;
  * versioning and a compatibility promise for the shared APIs (Composite, consent tokens, catalogue, registry partner API);
  * onboarding a department as one documented step list (the [test](../deployment/testing.md) already does the keys and scope policies for test installs).

  *Design:* not designed yet.
* **Scripted installs for many departments** — Rancher Fleet (`fleet.yaml` per release, ordering, pinned chart versions), one git repo for the Exchange and each department. *Design:* decided as stated.
* **Conveniences** —
  * in the Composite console: picking fields from the registries' data scopes to fill a use case's scopes and mappings (the console API already lists them); copying an existing use case; "give partner X use case Y" (check the partner's key and raise the policy request in Partner Management);
  * partner self-service in Partner Management: partners file their own onboarding, key and policy requests (today a Partner Management administrator does);
  * a developer sandbox: each use case's schema, sample request and response, and a test harness;
  * data scopes shown in the registry's staff UI (the registry staff API already lists them).

  *Design:* decided for the console items; the rest not designed yet.

## OpenAgriStack 1.3.0

Not needed in OpenAgriStack right away: the Open Agri Network and other stacks, analytics and land, finer consent and trust.

### The Open Agri Network and other stacks

* **Interoperability with OAN (Beckn)** — the Composite as a provider node on the Open Agri Network. *Design:* [Interoperability with OAN](oan-interoperability.md).
* **Data from partners through the Composite** — partners (e.g. on OAN) send data back into OpenAgriStack through the Composite only, which routes it to the registries; partners make no arrangement with each registry. *Design:* open; everything is still to be designed.
* **Generic Exchange** — generic names in place of Agri ones (one coordinated release), stacks as packs (`agri-stack` holding content only), connectors per registry for other standards, use cases from criteria and a field picker. *Design:* [Generic Exchange](generic-exchange.md).
* **Sources that are not registries** — e.g. the G2P Bridge (a beneficiary's payments) or PBMS, read by the Composite: a source type for a REST API (request template, response mapping), its data scopes defined at the Exchange, and consent (or another legal basis) checked by the Exchange Consent Manager; the source trusts the Composite as a service. *Depends on:* each source's API to search by a beneficiary's ID for a signed, allowed partner (the G2P Bridge has none today). *Design:* not designed yet.

### Analytics and land

* **Registry effectiveness figures** — per registry and season, four shares rather than counts of records: **coverage** (records out of the eligible farmers or plots: the denominator comes from outside the registry, e.g. the land records or the plots chosen for the crop survey), **quality** (records complete, verified, correctly linked and updated within their timeline), **usage** (records used in a successful service: the Composite's `ok` answers per use case and per record, not API calls or failed ones) and **trust** (from an independent farmer survey, outside the software), and their product, as in the [Trust-Adjusted Registry Effectiveness Index (TAREI)](https://www.linkedin.com/pulse/agristack-trust-adjusted-registry-effectiveness-index-chawla-ias-xrpbc/) proposed for India's AgriStack. Each share broken down by gender, location, holding size and farmer category. *Design:* the study in [Registry Effectiveness](registry-effectiveness.md); not designed yet. *Depends on:* dashboards and cross-registry figures; attestation on records (for quality).
* **Open aggregate data** — the effectiveness figures and other non-personal aggregates (by district, crop, season) published openly, e.g. in the public catalogue. *Design:* not designed yet. *Depends on:* registry effectiveness figures; public catalogue on the internet.
* **Map Registry** — a registry of land parcels with their surveyed polygons and a unique parcel ID, kept by the land or survey department; the Farmer Registry and the Crop Sown Registry then refer to parcels by that ID instead of holding their own shapes (today the Farmer Registry holds each farmer's land parcels). India's AgriStack has this as its third registry (geo-referenced village maps, parcels identified by ULPIN), beside the Farmer Registry and the Crop Sown Registry. Includes an accuracy tier per parcel, since some uses (soil sampling) need only a point and others (insurance on boundaries) need surveyed boundaries. *Design:* why, in [Registry Effectiveness](registry-effectiveness.md#indias-registries-and-openagristacks); not designed yet; land ownership as events (Phase 1) would then be recorded on its parcels.
* **Crop records checked against the parcel and imagery** — a crop survey record's location checked to lie within its parcel's polygon, and each season's crop records compared with a satellite crop map, so field checks go to the plots where they disagree. *Design:* not designed yet. *Depends on:* Map Registry (for the parcel polygons).
* **Land ownership as events** — transfers, inheritance and tenure changes recorded as dated events with history and evidence (an activity register on land parcels, or events on the Farmer Registry's land records). *Design:* not designed yet; the [activity register](../../products/registry/registry/features/activity-register.md) is the likely mechanism.

### Consent and trust

* **Data-blind responses** — each registry encrypts its part to the partner's key; the Composite only bundles the parts. *Design:* not designed yet.
* **Assurance in consent tokens** — the consent tokens carry how the consent was given (assisted, signed form, digital), so a department's scope policy can refuse the weaker kinds. Today the departments trust the Exchange's consents however they were given. *Design:* not designed yet.
* **Which Consent Manager to trust, per partner** — today a department trusts the Exchange Consent Manager's tokens for every partner the Composite presents. *Design:* not designed yet.
* **Exchange consent used directly at a registry** — a consent held by the Exchange Consent Manager used at a registry without the Composite (path A in the [architecture](../architecture/README.md#data-sharing-paths)); today a registry's own Consent Manager finds only the consents it holds. *Design:* recommended: always collect consent spanning registries at the Exchange.

### Other

* **Credentials after a change** — decide whether changing or correcting a record suspends or revokes credentials already issued from it (Inji Certify's status list) and prompts reissue. *Design:* not designed yet.
* **Central catalogue** — the Exchange's catalogue as the authoritative copy, read by departments through its API (cached, pinned to a release) or mirrored; department-only datasets in it under their own publisher. Today each department has its own catalogue, loaded from the same country pack version. *Depends on:* authorised access and edit rights per publisher.
* **Registry endpoints in Partner Management** — instead of the Composite's `composite.registries`. *Design:* not designed yet.
* **Activity registers from configuration** — projection and aggregate specs and per-register tables created from metadata, so simple registers need no extension. *Design:* [configuration file](../../products/registry/registry/design/activity-register.md#configuration-file); decided: a table per register. *Depends on:* a second real activity register.
* **Contributions from value-chain actors** — cooperatives, input suppliers, buyers and certification bodies onboarded as partners that add or update records directly: activities already can ([partner activity submission](../../products/registry/registry/features/activity-register.md#partner-activity-submission)), and entity records too, through partner ingestion as change requests. Still to do: onboarding them as partners, and registries for inputs used or produce sold when needed. *Design:* not designed yet.

## To decide or explore

* **Activity registers, compared with the Observations design** ([relation](../../products/registry/registry/design/activity-register.md#relation-to-the-observations-design)): activity types defined through an API (today seed SQL only); per-type processing switches and per-stage status for enrichment (weather or satellite data first); a shared calendar-period helper; GPS as standard fields; recomputing aggregates after boundary changes; an agent field app, only if field agents don't use ODK.
* **Activity registers, other gaps** — bulk export API, file import, archiving old partitions, entry in the agent portal, checking Farmer Registry farmer and plot IDs exist (today only their format is checked) ([not built](../../products/registry/registry/design/activity-register.md#not-built)).
* **Plot geography in two places** — whether the Crop Sown Registry checks a crop season's district against the Farmer Registry's land location.
* **Crop sources in parallel with the farmer** — when the partner already sends a Farmer ID, search the Crop Sown Registry alongside the Farmer Registry ([request flow, step 7](../architecture/request-flow.md)).
* **Agricultural data standards per dataset** — AGROVOC, ICC, CPC/FAOSTAT, EPPO, BBCH and others: map our codes (SKOS matches) or adopt the standard's ([standards](../architecture/standards.md#todo-agricultural-data-standards-for-the-catalogues)).
* **Agri input datasets** — fertilisers, pesticides and equipment as country-pack datasets when a deployment needs them; no code change ([typed fields](../../platform/platform-services/master-data-service/concepts.md#typed-fields)).
* **Catalogue APIs for other tools** — OGC API – Features for geography; OData for BI tools, when their users ask.
* **A private data scope list** — an option for a registry to serve its data scope list to signed partners only, with Partner Management reading it through its own login (e.g. to the registry's Staff API, which already lists the scopes) so its policy checklist keeps working. Today anyone who can reach the Partner API can read the list: field names, never records ([who can read the scope list](../../products/registry/registry/design/data-scopes.md#who-can-read-the-scope-list)).
* **API gateway product** — only if a common portal, keys, analytics or billing across many partner-facing APIs are needed, or a national API gateway is mandated ([Networking and Gateway](../architecture/networking-and-gateway.md)).

## Build and tooling

* **SQLAlchemy at the root** — declare `sqlalchemy[asyncio]` in [openg2p-fastapi-common](https://github.com/OpenG2P/openg2p-fastapi-common) (and test with 2.1) instead of each service pinning it. *Depends on:* openg2p-fastapi-common changes, frozen for now.
* **Changelog for one path (CI)** — an option in the shared [openg2p-packaging](https://github.com/openg2p/openg2p-packaging) workflow to build a changelog from one path's commits (here `composite/`). *Design:* not designed yet.
