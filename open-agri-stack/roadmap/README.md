---
description: What comes next, by version.
---

# Roadmap

What is still to be built in Agri Stack, by version: 1.0.0 is the first production release, then 1.1.0 and 1.2.0. Each item says what is to be done and where its design stands: a design page, the approach already decided, or "not designed yet". Country data and registry settings are set by the system integrator for each rollout and are not listed here.

The longer designs are on their own pages: [Generic Exchange](generic-exchange.md), [Interoperability with OAN (Beckn)](oan-interoperability.md), [Registry Data Sync](registry-data-sync.md), [API Metering and Billing](api-metering.md) and [Registry Effectiveness](registry-effectiveness.md).

## Agri Stack 1.0.0

The first production release. Still to do before it ships:

* **Restrict the registries' partner APIs** — an Istio `AuthorizationPolicy` so only the Composite (and partners deliberately allowed direct access) can call them. *Design:* decided ([Networking and Gateway](../architecture/networking-and-gateway.md)).
* **Registry Connector signing** — the connector is installed with every registry, but the partner API checks a detached signature inside each ingested message against the sender's Partner Management key, while the connector signs with a JWT in an `X-Signature` header (and signing is off by default); so its records are refused while **Verify Partner Signature** is on. The connector to sign as the partner API expects, with its key registered in the department's Partner Management. *Design:* not designed yet.
* **Load test of the Composite** — measure a pod's throughput and latency with the registries and the Exchange CM in the loop, to size replicas, workers and the rate limits in [Production](../deployment/production.md#composite). Not done yet. *Design:* not needed.
* **Composite on a fastapi-common release** — its image builds openg2p-fastapi-common and iam-core from `develop`; pin released versions instead (fastapi-common's 1.2.x releases now have the same `crypto` layout as `develop`). *Design:* decided as stated.
* **Finding consents** — a **Consents** search in the CM console: by the farmer's ID (national ID or Farmer ID), consent ID or partner, with filters (status, how it was given, consent template), paged, each opening the consent's page (revoke there); for Consent Approvers and admins. Today a consent is reached only from an approval, from the **Access Log** once used, or by its ID, so revoking at a farmer's request needs the consent ID. And the Partner Consent Portal's **Consents** listing the partner's own signed consents too, marked as signed by the partner (today only consents collected through the CM). No database change. *Design:* decided as stated.

## Agri Stack 1.1.0

### Functional, in order

1. **Consent without a form** — the farmer gives consent in person digitally (national-ID login, then approval on the Consent Manager's own screen: no form, no staff step), and is notified (e.g. of consent requests). Built in 1.0.0: **assisted, operator-confirmed** consent (scenario 0: the national-ID login, then one "I agree" tick in the Partner Consent Portal and the signed form uploaded but not checked, active at once; allowed per install and per use-case policy), and the national-ID login, today part of the form-and-staff flow. The SMS and the farmer's recourse are below. *Design:* [consent](../architecture/consent.md#how-a-farmer-gives-consent).
2. **Sharing on a mandate** — sharing for a purpose on a legal basis other than each farmer's consent (a public function or legitimate use): programmes such as a subsidy run; registry-to-registry checks, e.g. the Crop Sown Registry checking a farmer is registered; a yes/no Farmer ID check before consent; staff of another department or the Exchange reading a farmer's data for their work, e.g. a grievance desk. The basis (`consent` or a named mandate) in each Partner Management policy: the use-case policy at the Exchange (the Composite then asks for no consent tokens), and the scope policy at each department, which decides whether it accepts the mandate; the registry then skips the Consent Manager but still applies its scope ceiling. One internal caller, named use cases, narrow scopes; every use audited with the basis and the purpose (e.g. the grievance ticket) and shown to the farmer among the accesses to their data. Today the partner API checks consent on every query or, with `consent_enforcement_enabled` off, never; staff working on their own registry need no consent (IAM roles). *Design:* recommended as stated, not detailed yet. *Depends on:* the departments agreeing the legal basis.
3. **Dashboards and cross-registry figures** — dashboards (Superset or Insights) on the Crop Sown Registry's reporting views, open only to roles allowed to see every location, since the views bypass data policies; and figures that combine registries (e.g. area sown by farmer gender): a consented copy of farmer attributes on activities, or an analytics layer joining the registries. *Design:* dashboards decided as stated; the combined figures not designed yet.
4. **Land ownership as events** — transfers, inheritance and tenure changes recorded as dated events with history and evidence (an activity register on land parcels, or events on the Farmer Registry's land records). *Design:* not designed yet; the [activity register](../../products/registry/registry/features/activity-register.md) is the likely mechanism.
5. **Contributions from value-chain actors** — cooperatives, input suppliers, buyers and certification bodies onboarded as partners that add or update records directly: activities already can ([partner activity submission](../../products/registry/registry/features/activity-register.md#partner-activity-submission)), and entity records too, through partner ingestion as change requests. Still to do: onboarding them as partners, and registries for inputs used or produce sold when needed. *Design:* not designed yet.
6. **Attestation on records** — who verified a record, when and with what evidence, visible to partners: one verification model for entity and activity registers, corrections marked as such, disputes, verification reset on change. Programme approval stays in PBMS. *Design:* [Verification and Correction](../../products/registry/registry/design/verification-and-correction.md#phase-2).
7. **Registry-to-registry sync** — crop activity kept in the Farmer Registry, and basic farmer data mirrored in other registries, by publish/subscribe set up by configuration; the registries' outgestion pointed at the commons WebSub hub (`websub.<baseDomain>`), consumers polling meanwhile. *Design:* [Registry Data Sync](registry-data-sync.md). *Depends on:* sharing on a mandate.
8. **Use cases written in the Composite console**:
   1. a query shorthand instead of Jinja for common sources, e.g. `query: {by: subject}` (raw `query_template` stays for unusual cases);
   2. "New use case": use cases stored in the Composite's database instead of the Helm ConfigMap, edited with live validation and a "try it" run for a sample farmer, published or retired from the UI, with who changed what and when (in the database and the Audit Manager);

   *Design:* decided as listed.
9. **Livestock Registry, the rest** — built in 1.0.0 ([Livestock Registry](../registries/livestock-registry/README.md)): an Animal register, a Veterinarian register and a livestock events register, shared with consent, and a source of the Exchange's `loan-profile` use case. Still to do: reduce the Farmer Registry's per-herd Livestock section, and verify vaccinations from a vet's trusted system. *Design:* decided as listed.

### Hardening

* **Authorised access to the catalogue API** — non-public reads already need a staff or service token; partners still need requests signed with their Partner Management key and per-partner grants, as on the registries' partner APIs, so data that is not fully public can be shared with them. `/public` stays anonymous. *Design:* decided as stated.
* **Publish checks** — a use case is published only if its purpose, each source's scopes and its subject ID types are within the Composite's scope policy in each department it reads, every mapping path reads only fields its scopes cover, and its response schema validates the output. Today only the templates are checked, when the file loads. *Design:* decided as stated.
* **Request ID end to end** — the Composite sends it in the DCI header, but the registries' audit reads only the `x-request-id` header and the Consent Manager records none; one ID recorded at every hop. *Design:* decided as stated.
* **Composite key rotation without a gap** — the Composite's JWKS serving the next key before it signs with it (and the old one for a while after); today registries may refuse its calls for up to 5 minutes after a rotation ([Keys](../administration/keys.md#rotate-the-generated-key)). *Design:* not designed yet.
* **Partner end dates** — an end date for a partner or its use-case policies, and a renewal step; today a partner stays active until disabled. *Design:* not designed yet.
* **The Exchange Consent Manager in the Audit Manager** — the Composite sends its events to the Audit Manager; the Exchange CM keeps only its own decision log and sends nothing. *Design:* not designed yet.
* **Registry answers verified by the Composite** — the Composite checks a registry's signature on its answers only when that registry's partner ID is set (`composite.registries.<controller>.partnerId`), which needs the registry's key in the Exchange's Partner Management; until then it relies on TLS. *Design:* decided as stated; the setup steps are to be written.
* **Replay check on partner requests** — a signed request is accepted again within its 5-minute freshness window; remembering `header.message_id` per partner (in the rate-limit Redis) would refuse a repeat. *Design:* decided as stated.
* **Migrations run once** — as a Helm hook Job instead of in every API on start (an advisory lock already stops runs from colliding). *Design:* decided as stated.
* **Pinned catalogue release in the staff UI** — the registry APIs honour `global.catalogueRelease`; the staff UI still reads the latest. *Design:* decided as stated.

### Farmers, partners and the Open Agri Network

* **Interoperability with OAN (Beckn)** — the Composite as a provider node on the Open Agri Network. *Design:* [Interoperability with OAN](oan-interoperability.md).
* **Farmer access to their own records** — a farmer portal or app and beneficiary APIs for the Farmer Registry and Crop Sown Registry, to see their records and consents and ask for corrections (the Consent Manager's farmer routes are a start). *Design:* not designed yet.
* **Corrections and grievances with service levels** — a farmer's correction request or grievance (from the farmer app, or assisted at an office) tracked to closure: a timeline per kind, overdue cases, rejection reasons, and whether the farmer confirms it was resolved. Registries already take changes as change requests (AWE); what is missing is the farmer-facing channel, the timelines and these figures. *Design:* not designed yet. *Depends on:* farmer access to their own records.
* **Registry effectiveness figures** — per registry and season, four shares rather than counts of records: **coverage** (records out of the eligible farmers or plots: the denominator comes from outside the registry, e.g. the land records or the plots chosen for the crop survey), **quality** (records complete, verified, correctly linked and updated within their timeline), **usage** (records used in a successful service: the Composite's `ok` answers per use case and per record, not API calls or failed ones) and **trust** (from an independent farmer survey, outside the software), and their product, as in the [Trust-Adjusted Registry Effectiveness Index (TAREI)](https://www.linkedin.com/pulse/agristack-trust-adjusted-registry-effectiveness-index-chawla-ias-xrpbc/) proposed for India's AgriStack. Each share broken down by gender, location, holding size and farmer category. *Design:* the study in [Registry Effectiveness](registry-effectiveness.md); not designed yet. *Depends on:* dashboards and cross-registry figures; attestation on records (for quality).
* **Map Registry** — a registry of land parcels with their surveyed polygons and a unique parcel ID, kept by the land or survey department; the Farmer Registry and the Crop Sown Registry then refer to parcels by that ID instead of holding their own shapes (today the Farmer Registry holds each farmer's land parcels). India's AgriStack has this as its third registry (geo-referenced village maps, parcels identified by ULPIN), beside the Farmer Registry and the Crop Sown Registry. Includes an accuracy tier per parcel, since some uses (soil sampling) need only a point and others (insurance on boundaries) need surveyed boundaries. *Design:* why, in [Registry Effectiveness](registry-effectiveness.md#indias-registries-and-agri-stacks); not designed yet; land ownership as events (Phase 1) would then be recorded on its parcels.
* **Crop records checked against the parcel and imagery** — a crop survey record's location checked to lie within its parcel's polygon, and each season's crop records compared with a satellite crop map, so field checks go to the plots where they disagree. *Design:* not designed yet. *Depends on:* Map Registry (for the parcel polygons).
* **Open aggregate data** — the effectiveness figures and other non-personal aggregates (by district, crop, season) published openly, e.g. in the public catalogue. *Design:* not designed yet. *Depends on:* registry effectiveness figures; public catalogue on the internet.
* **Farmer-readable consent form** — generated from the request: the purpose, the period and, per registry, each data scope in plain language and the farmer's language, instead of a form the partner prepares. *Design:* not designed yet.
* **Partial consent and revocation** — the farmer declines individual data items, or revokes one registry's grant only, instead of the whole consent. *Design:* not designed yet.
* **Consent notifications by SMS** — after an assisted (scenario 0) or digital (scenario 2) consent, an SMS through the [Notifications](../../platform/platform-services/notifications/README.md) service (Novu) to the phone registered with the national ID, read from the login, never a number the partner types: the partner, the purpose, the validity, a reference and a link. *Design:* [the subject's recourse](../../consent-management/design/consent-collection.md#the-subjects-recourse).
* **The farmer's recourse** —
  * a consent page in the Consent Manager, opened from the SMS link with a national-ID login: the consent and what was fetched under it, **Revoke**, and **I did not give this consent**;
  * "I did not give this consent" revokes at once and marks the consent **disputed**, with the farmer's statement;
  * a helpline or grievance officer for farmers without a smartphone: CM staff revoke and mark the consent disputed by its reference;
  * disputed consents in the CM console, with the partner user who raised them, the partner and the data fetched; the Exchange's partner manager alerted, who can withdraw the partner's permission for assisted consents or disable it.

  *Design:* [the subject's recourse](../../consent-management/design/consent-collection.md#the-subjects-recourse).
* **Assurance in consent tokens** — the consent tokens carry how the consent was given (assisted, signed form, digital), so a department's scope policy can refuse the weaker kinds. Today the departments trust the Exchange's consents however they were given. *Design:* not designed yet.
* **API metering and billing** — counting each partner's billable calls at the Composite so partners can be charged per call, and departments paid by how often their registry answered: a usage outbox in the Composite, a queue (Kafka), metering (OpenMeter), billing (Lago), quotas from the same meter, a partner usage page and a daily reconciliation against the Audit Manager. The audit records alone are not enough: they can drop events and do not say what was billable. *Design:* [API Metering and Billing](api-metering.md); what is billable is still to be decided.
* **Partner-level limits and daily quotas** — `limits.daily_quota_per_partner` in use cases, and the policy's `max_fetch_frequency` and `data_life` enforced (today recorded only), counted in the Redis that holds the rate-limit buckets. *Design:* [rate limiting](../composite/rate-limiting.md#later).
* **A published schema per use case** — an endpoint serving each use case's JSON Schema (`response.schema`), and responses checked against it. *Design:* decided as stated.
* **Exchange consent used directly at a registry** — a consent held by the Exchange Consent Manager used at a registry without the Composite (path A in the [architecture](../architecture/README.md#data-sharing-paths)); today a registry's own Consent Manager finds only the consents it holds. *Design:* recommended: always collect consent spanning registries at the Exchange.
* **Which Consent Manager to trust, per partner** — today a department trusts the Exchange Consent Manager's tokens for every partner the Composite presents. *Design:* not designed yet.
* **Who may search across farmers** — searches of season summaries without a farmer (e.g. for a benefit run) allowed by a Partner Management policy with the programme's legal basis, approved by the department, instead of the registry's allow-list (`dci_bulk_aggregate_partners`). *Design:* not designed yet.
* **Sources that are not registries** — e.g. the G2P Bridge (a beneficiary's payments) or PBMS, read by the Composite: a source type for a REST API (request template, response mapping), its data scopes defined at the Exchange, and consent (or another legal basis) checked by the Exchange Consent Manager; the source trusts the Composite as a service. *Depends on:* each source's API to search by a beneficiary's ID for a signed, allowed partner (the G2P Bridge has none today). *Design:* not designed yet.
* **Credentials after a change** — decide whether changing or correcting a record suspends or revokes credentials already issued from it (Inji Certify's status list) and prompts reissue. *Design:* not designed yet.
* **Catalogue: registries on its API only** —
  * entity registers record the catalogue versions they used (activities already do), and accept an unchanged retired value when a record is edited;
  * the staff UI stops using the legacy `/attributes` and `/geo` reads (geo levels already come from `/catalogue`);
  * the National Social Registry moves its seeded lists to catalogue datasets;
  * the Farmer Registry's maps stop assuming three levels with Ethiopian names (its reporting views already work for any levels);
  * the Disability Registry chart drops `syncGeoWidgets` and `loadGeoData`.

  *Design:* registries read the catalogue only through its API ([consumers](../../platform/platform-services/master-data-service/consumers.md)).
* **Catalogue: edit rights per publisher** — only the dataset's publisher (department) edits and approves it, instead of anyone with the catalogue permissions. *Design:* not designed yet.
* **Public catalogue on the internet** — a public gateway, DNS and TLS, and the choice of which datasets go public; decide whether a published version not yet in effect stays hidden from `/public`. *Design:* [public catalogue](../../platform/platform-services/master-data-service/public-catalogue.md).
* **Activity register screens from configuration** — what varies between activity registers set in the activity configuration (tabs shown and their labels, list columns, the context and summary pages), and the record form drawn with the platform's widget library, as register forms are, so no registry needs UI code; today's screens stay the default. *Design:* proposed ([Activity Register UI Configuration](../../products/registry/registry/design/activity-register-ui-configuration.md)).

## Agri Stack 1.2.0

Many departments, other stacks, conveniences.

* **Data from partners through the Composite** — partners (e.g. on OAN) send data back into Agri Stack through the Composite only, which routes it to the registries; partners make no arrangement with each registry. *Design:* open; everything is still to be designed.
* **Generic Exchange** — generic names in place of Agri ones (one coordinated release), stacks as packs (`agri-stack` holding content only), connectors per registry for other standards, use cases from criteria and a field picker. *Design:* [Generic Exchange](generic-exchange.md).
* **Across departments** —
  * shared services by URL in the registry charts (catalogue, Exchange Consent Manager), and setup jobs that call service APIs instead of writing into another service's database;
  * a gateway between departments with mutual TLS (a client certificate per department) on top of signed requests; site-to-site WireGuard documented as the alternative for a few departments;
  * versioning and a compatibility promise for the shared APIs (Composite, consent tokens, catalogue, registry partner API);
  * onboarding a department as one documented step list (the [test](../deployment/testing.md) already does the keys and scope policies for test installs).

  *Design:* not designed yet.
* **Central catalogue** — the Exchange's catalogue as the authoritative copy, read by departments through its API (cached, pinned to a release) or mirrored; department-only datasets in it under their own publisher. Today each department has its own catalogue, loaded from the same country pack version. *Depends on:* authorised access and edit rights per publisher.
* **Registry endpoints in Partner Management** — instead of the Composite's `composite.registries`. *Design:* not designed yet.
* **Data-blind responses** — each registry encrypts its part to the partner's key; the Composite only bundles the parts. *Design:* not designed yet.
* **Activity registers from configuration** — projection and aggregate specs and per-register tables created from metadata, so simple registers need no extension. *Design:* [configuration file](../../products/registry/registry/design/activity-register.md#configuration-file); decided: a table per register. *Depends on:* a second real activity register.
* **Scripted installs for many departments** — Rancher Fleet (`fleet.yaml` per release, ordering, pinned chart versions), one git repo for the Exchange and each department. *Design:* decided as stated.
* **Consent from the farmer's own app** — self-service: the farmer logs in with the national ID in their own portal or app, approves or declines requests, and revokes any consent. *Design:* [consent](../architecture/consent.md#how-a-farmer-gives-consent) (scenario 3).
* **Conveniences** —
  * in the Composite console: picking fields from the registries' data scopes to fill a use case's scopes and mappings (the console API already lists them); copying an existing use case; "give partner X use case Y" (check the partner's key and raise the policy request in Partner Management);
  * partner self-service in Partner Management: partners file their own onboarding, key and policy requests (today a Partner Management administrator does);
  * a developer sandbox: each use case's schema, sample request and response, and a test harness;
  * data scopes shown in the registry's staff UI (the registry staff API already lists them).

  *Design:* decided for the console items; the rest not designed yet.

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
