---
description: >-
  The catalogue in OpenAgriStack: what it holds for agriculture, where it runs,
  its consumers, dataset versions, ownership of a dataset, the public catalogue
  and standards
---

# Catalogue

The **catalogue** is the platform's [Master Data Service](../../platform/platform-services/master-data-service/README.md) (MDS), under its new name; these pages call it the catalogue. In OpenAgriStack it is the common vocabulary: the codes every registry and service uses for crops, seed varieties, farm inputs, livestock and land, and for the geography. A crop recorded as `CROP_TEFF` in the Crop Sown Registry means the same crop in the Farmer Registry, in a report and to a partner.

The catalogue holds reference data as **datasets** (lists such as crops or seed types, whose entries each have a code that records store and a label that people see) and the **geography** (the country's levels, such as region, zone and woreda, and their units, each with its P-code and boundaries). These, and versions, approvals and the public API, are explained in the catalogue's [Concepts](../../platform/platform-services/master-data-service/concepts.md); this page says how OpenAgriStack uses them.

In OpenAgriStack the catalogue holds:

* **Agricultural datasets:** crops and seasons, seeds, farm inputs, pests, land, livestock, farmers and agents;
* **Core datasets,** used by every sector: gender, marital status and education level, and the consent purposes and subject ID types that consents and partner policies use;
* **The geography:** regions, zones and woredas.

{% hint style="info" %}
**Not to be confused with** a registry's [data scope catalogue](../../products/registry/registry/design/data-scopes.md) (the groups of fields a consent can grant) or Partner Management's [catalogue sources](../../platform/platform-services/partner-management/functional-specifications.md#catalogue-sources) (the use cases a policy can grant). They also use the word "catalogue", but hold no reference data and are not part of the catalogue.
{% endhint %}

## What it holds for agriculture

A country pack has core datasets and **themes**: the agriculture theme holds the farming datasets ([Country Packs](../../platform/platform-services/master-data-service/country-packs.md)). Examples from the Ethiopia pack (the full lists are in the pack):

| Area | Datasets (examples) |
| --- | --- |
| **Crops and seasons** | `CROP_COMMODITY`, `CROP_CATEGORY`, `CROP_SEASON`, `CROP_GROWTH_STAGE`, `CROP_CONDITION`, `CROP_DAMAGE_CAUSE`, `CROP_END_USE`, `CROPPING_SYSTEM` |
| **Seeds and sowing** | `SEED_VARIETY`, `SEED_TYPE`, `SEED_SOURCE`, `SOWING_METHOD` |
| **Farm inputs** | `FERTILIZER_TYPE`, `FARM_MACHINERY`, `PEST_CONTROL_ACTION`, `IRRIGATION_METHOD`, `IRRIGATION_SOURCE` |
| **Pests and disease** | `INFESTATION_TYPE`, `INFESTATION_AGENT`, `INFESTATION_SEVERITY` |
| **Land** | `LAND_OWNERSHIP_TYPE`, `LAND_SIZE_UNIT`, `CURRENT_LAND_USE`, `SOIL_FERTILITY`, `AGRO_ECOLOGICAL_ZONE` |
| **Livestock** | `LIVESTOCK_TYPE`, `LIVESTOCK_BREED`, `LIVESTOCK_SYSTEM`, `LIVESTOCK_SEX`, `LIVESTOCK_VACCINE`, `LIVESTOCK_DISEASE`, `LIVESTOCK_TREATMENT`, `LIVESTOCK_DEATH_CAUSE`, `LIVESTOCK_VET_CADRE` |
| **Farmers** | `FARMING_TYPE`, `FARMER_CLUSTER_ROLE`, `SOURCE_OF_INCOME` |
| **Agents** | `AGENT_POSITION`, `AGENT_SPECIALIZATION`, `AGENT_QUALIFICATION_LEVEL`, `AGENT_TRAINING_TOPIC` |
| **Geography** | Regions, zones and woredas with their P-codes and boundaries |
| **Core** (every sector) | `GENDER`, `MARITAL_STATUS`, `EDUCATION_LEVEL`; `CONSENT_PURPOSE` and `SUBJECT_ID_TYPE`, the purposes and subject ID types consents and partner policies use |

A new dataset is a pack change, not a code change.

**Records store codes, not labels.** A farmer's soil fertility of _High_ is stored as `SF_HIGH`, its code in the `SOIL_FERTILITY` dataset; the label (_High_, in each language) is looked up in the catalogue when it is shown. So two registries that record the same thing store the same codes: the Farmer and Crop Sown Registries both store `SOIL_FERTILITY` codes. Where a registry also checks a field's values, it accepts only the codes of the dataset its form offers. A partner that gets `CROP_TEFF` in a loan profile looks up its label in the catalogue, at the version it needs ([entry codes and labels](../../platform/platform-services/master-data-service/concepts.md#datasets-and-entries)).

## Where it runs

**Today, one catalogue per install.** The Exchange and each department each run their own catalogue, in Commons Services, loaded from the **same country pack version**. The codes agree because the pack is the same, not because one catalogue is read by all ([Architecture](README.md)).

* A code added in one install's admin UI exists only there until the pack is updated and reloaded everywhere. Add shared codes **in the pack**.
* A department may add datasets only it uses.

**Later, one central catalogue** at the Exchange, read by the departments through its API (cached and pinned to a release) or mirrored, with each department's own datasets under its own publisher. See the [roadmap](../roadmap/README.md#openagristack-1.3.0).

## Consumers of catalogue data

| Consumer | What it reads | How |
| --- | --- | --- |
| **Farmer Registry** | Datasets for its fields; geography for addresses | Staff portal dropdowns and cascading address fields, at run time ([country data](../../products/registry/registry/deployment/country-data-and-seeding.md#how-the-registry-reads-mds)) |
| **Crop Sown Registry** | Crops, seasons, pests, inputs, geography | Every activity's codes are checked against the catalogue (reference rules: strict or warn), and the activity records the catalogue versions it used ([customisation](../../products/registry/crop-sown-registry/customisation.md)) |
| **Partner Management** | `CONSENT_PURPOSE`, `SUBJECT_ID_TYPE` | The policy form's lists ([Master Data datasets](../../platform/platform-services/partner-management/functional-specifications.md#master-data-datasets)) |
| **Reporting** | The geography levels | Read at install, to generate the registries' [reporting views](../../platform/platform-services/reporting-and-analytics/reporting-views.md) |
| **Composite** | Nothing | It passes the registries' codes through unchanged |
| **Partners, OAN, agritechs** | The codes in the answers they get, and their labels | The [public catalogue](#public-catalogue), or the lists shared with them |

How any service reads the catalogue: [For Consumers](../../platform/platform-services/master-data-service/consumers.md).

## Dataset version control

Every dataset has numbered versions; a consumer reads the latest, pins a version, or reads as of a date. A code is never deleted: a retired code stays valid on the records that hold it and is no longer offered for new ones ([versions](../../platform/platform-services/master-data-service/concepts.md#versions), [which version a read returns](../../platform/platform-services/master-data-service/concepts.md#which-version-a-read-returns)). In OpenAgriStack:

* **Pinning a season's lists:** a registry can read every list at one [catalogue release](../../platform/platform-services/master-data-service/concepts.md#catalogue-release) with the Helm value `global.catalogueRelease` (empty: the latest). The Crop Sown Registry uses it to freeze its lists for a season.
* **Activities record their versions;** entity registers (the Farmer Registry) do not yet ([roadmap](../roadmap/README.md#openagristack-1.2.0)).
* **Codes used in code:** a few codes are read by the Crop Sown Registry's code (season and severity codes); renaming them needs a code change ([customisation](../../products/registry/crop-sown-registry/customisation.md)).

## Ownership of a dataset

Each dataset names its **publisher**: the department responsible for it (for example, agriculture for crops and inputs, the livestock department for livestock, the mapping agency for geography). Changes are approved before they are published ([Change Control](../../platform/platform-services/master-data-service/change-control.md)).

Today anyone with the catalogue permissions in an install can edit any dataset; edit rights per publisher are on the [roadmap](../roadmap/README.md#openagristack-1.2.0). Which codes a country uses is the system integrator's and the departments' work, not OpenG2P's.

## Public catalogue

Datasets marked public can be read anonymously, with downloads, DCAT and SKOS, so agritechs, OAN providers and open-data portals use the same codes ([Public Catalogue](../../platform/platform-services/master-data-service/public-catalogue.md)). Commons Services serves it on its own host, `master-data-public-api.<base domain>`, on the internal gateway; publishing it on the internet, and which datasets go public, is each department's decision ([Production](../deployment/production.md#public-catalogue-master-data)).

## Standards

The catalogue follows several open standards, for its codes, the geography and the public catalogue. Which ones, and the open choices: [Standards](standards.md#catalogues-and-reference-data).
