---
description: Installing OpenAgriStack.
---

# Deployment

[OpenAgriStack (OAS)](../README.md) is installed from the OpenG2P Helm charts, through Rancher. These pages are the install steps. How the parts work together: [Architecture](../architecture/README.md). Managing partners and keys once it runs: [Administration](../administration/README.md).

## Example topology

These pages follow one example install. Its names are ours: the namespaces `trial`, `dept1` and `agrix`, the domains `<namespace>.openg2p.org`, and the release names `fr`, `ar`, `csr`, `lsr` and `composite`. Every command and URL on these pages uses them; use your own instead.

The example runs three namespaces in one Kubernetes cluster. Each organisation needs its own namespace, because each has its own Commons; each is installed as a separate organisation and calls the others only through their public hostnames.

<figure><img src="../../.gitbook/assets/open-agri-stack-deployment-topology.svg" alt="Example topology: one Kubernetes cluster with three namespaces, each installed as a separate organisation with its own commons. A department's namespace (trial in the example): the Farmer Registry and the Agents Registry; another department's namespace (dept1): the Crop Sown Registry and the Livestock Registry; the Exchange's namespace (agrix): the Composite. Partners call the Composite; the Composite searches the Farmer, Crop Sown and Livestock Registries by their public hostnames, through the ingress. The Agents Registry shares nothing with partners."><figcaption><p>An example topology</p></figcaption></figure>

| Namespace (in the example) | Run by | What is installed |
| --- | --- | --- |
| A department's namespace (`trial`) | Agriculture Department | Commons Base, Commons Services, Farmer Registry, and optionally the Agents Registry |
| Another department's namespace (`dept1`) | Crops and Livestock Departments | Commons Base, Commons Services, Crop Sown Registry, and optionally the Livestock Registry |
| The Exchange's namespace (`agrix`) | The Exchange: the Composite, which partners call, and its Consent Manager; no registry | Commons Base, Commons Services, Composite |

Each namespace has its own domain on the `internal` gateway (in the example `*.trial.openg2p.org`, `*.dept1.openg2p.org`, `*.agrix.openg2p.org`), with DNS and TLS. Departments on their own clusters: [Separate Clusters](separate-clusters.md).

{% hint style="info" %}
**One name is a chart default, not only an example.** A department expects the Exchange at `agrix.<parent domain>`. If yours is elsewhere, set **Exchange Domain** in each department ([Farmer Registry](farmer-registry.md)).
{% endhint %}

## Prerequisites

| What | Where |
| --- | --- |
| A Kubernetes cluster with Rancher, Istio and the `internal` gateway | [Infrastructure setup](../../operations/deployment/infrastructure-setup/README.md) |
| One namespace per install, with its domain, DNS and TLS | [Environment setup](../../operations/deployment/environment-setup-multi-node.md) |
| The OpenG2P chart repository in Rancher (**Apps → Repositories**) | [Commons Helm chart](../../deployment/openg2p-commons-helm-chart.md) |
| For the test: `kubectl` and Python 3 on the operator's machine | [Testing](testing.md) |

## Install steps

<figure><img src="../../.gitbook/assets/open-agri-stack-install-order.svg" alt="Install steps: the registries, each in its own namespace with its commons, and the Exchange with its commons and the Composite, in either order; then each department releases its registry's data to the Composite in its Partner Management; then the test script."><figcaption><p>Install steps</p></figcaption></figure>

| # | Step | Page |
| --- | --- | --- |
| 1 | Install the registries, each department in its own namespace. In the example, the Farmer Registry and optionally the Agents Registry go in `trial`; the Crop Sown Registry and optionally the Livestock Registry go in `dept1` | [Farmer Registry](farmer-registry.md), [Agents Registry](../../products/registry/agents-registry/deployment/rancher.md), [Crop Sown Registry](crop-sown-registry.md), [Livestock Registry](livestock-registry.md) |
| 2 | Install the Exchange in a namespace of its own (`agrix` in the example): Commons Base, Commons Services, the Composite | [Exchange](exchange.md) |
| 3 | In each department's Partner Management, add the Composite's scope policy for its registry. Until then the registry releases nothing to the Composite | [Releasing Registry Data to the Composite](../administration/releasing-data-to-the-composite.md) |
| 4 | Run the test | [Testing](testing.md) |

* Steps 1 and 2 can come in either order. Registries usually exist already; upgrading their Commons Services with **Exchange Role** `department` is then step 1.
* Install each chart as in [Installing a chart on Rancher](#installing-a-chart-on-rancher), and start each install once the one before it in the same namespace has [installed successfully](#a-successful-install).
* Every install loads the same country pack (Commons Services default `ETH`; it carries a [licence obligation](../../platform/platform-services/master-data-service/country-packs.md#sources-and-licence)).
* For a test install, step 4 adds the step 3 policies itself, for the use case it tests. The test queries a sample farmer: load the [sample data](sample-data.md).
* Before going live: [Production](production.md).

## What connects the installs

Each install brings up its own services: Commons Base and Commons Services (the database, Keycloak, the object store, Master Data, Partner Management, the Consent Manager and the rest), then its registries or, at the Exchange, the Composite. The pages of steps 1 and 2 list the charts and the fields to set.

The installs must also know each other. The charts connect them, from fields set in steps 1 and 2:

| Connection | Set up by | From the field |
| --- | --- | --- |
| The Composite signs its requests to the registries. Its key is in Secret `agri-composite-signing`; its public keys are at `https://agri-composite-partner-api.<Exchange domain>/.well-known/jwks.json` | The Composite chart | **Generate Signing Key** (on by default) |
| Each department's Partner Management knows the Composite (`PARTNER_AGRI_COMPOSITE`) and reads its keys from that URL, so the registries can check its requests. It gives the Composite no policy | Commons Services, in each department | **Exchange Role** `department`; **Exchange Domain** when the Exchange is not at `agrix.<parent domain>` |
| The Exchange's Consent Manager issues the Composite a consent token per registry; each department's Consent Manager accepts them, reading the Exchange CM's public keys | Commons Services, at the Exchange and in each department | **Exchange Role** `exchange` at the Exchange, `department` in each department |
| The Exchange's Consent Manager reads the consent templates from the Composite, at `http://composite-api` | Commons Services, at the Exchange | **Exchange Role** `exchange`; the Composite's release name `composite` |
| The Composite searches each registry at its public partner API | You | The Composite's registry search URLs (step 2) |

Each Partner Management reads the Composite's keys when it needs them, so the departments and the Exchange can be installed in either order. Left to people, by design: what each department releases to the Composite (step 3), and which partners may use which use cases ([Administration](../administration/README.md)).

## Installing a chart on Rancher

Every chart of OAS (Commons Base, Commons Services, each registry, the Composite) is installed the same way in Rancher:

1. **Apps → Charts**, in the install's namespace; pick the chart and its version, and name the release.
2. Tick **Customize Helm options before install**, then **Next**.
3. On the Helm options page keep **Wait** on and set **Timeout** to `1200` seconds (20 minutes). Use the same for **Upgrade**.
4. Set the chart's fields (each install's page lists them), then **Install**.

{% hint style="warning" %}
**Pick the version; don't take Rancher's default.** Rancher preselects the highest version of a chart, and a stable release such as Commons `2.3.4` sorts above every `0.0.0-develop.N`, so the default can be an older line than the one OAS needs. Install Commons Base and Commons Services at the **same** version, the one in the [release notes](../versions/1.0.0.md#the-openagristack-bundle). A mismatch fails in odd places: a Commons Services of the develop line on a Commons Base `2.3.4`, for example, leaves ODK Central's backend in `CreateContainerConfigError` (`secret "commons-s3" not found`), because the older Commons Base names the object-store secret `commons-minio`. To fix it, upgrade Commons Base to the same version as Commons Services: its S3 setup Job copies the keys into `commons-s3` ([Commons Helm chart](../../deployment/openg2p-commons-helm-chart.md)).
{% endhint %}

{% hint style="info" %}
**Why 1200 seconds.** Rancher's default timeout is 600 seconds, and it cannot be changed in Rancher itself. A first install pulls every image and runs its setup Jobs (database creation, Keycloak and IAM registration, seeding), which can take more than 10 minutes. With **Wait** on, Helm marks the release `failed` when the timeout runs out, even if everything would have come up a little later; a failed first install is then best uninstalled and installed again.
{% endhint %}

### A successful install

An install has succeeded only when both hold:

1. In **Apps → Installed Apps**, the app shows **Deployed**, and
2. In **Workloads → Jobs** (namespace of the install), every Job of the release shows **1/1** completions.

Every Job a registry install runs, and its purpose: [Kubernetes Jobs](../../products/registry/registry/deployment/README.md#kubernetes-jobs).

{% hint style="warning" %}
**Deployed is not done.** Rancher shows the app **Deployed** once Helm has applied it, its Deployments and StatefulSets are ready, and its hook Jobs have succeeded (in a registry: the seed, sanity and dashboards Jobs). Helm does not wait for regular Jobs: the database and Keycloak setup, the IAM registration, and most setup Jobs of Commons Services. They may still be running, retrying or failing after the app shows **Deployed**. Read the two together: **Deployed** and every Job **1/1**. A Job at **0/1** for long is waiting for something (often a service of another release) or failing: open its pod's log. The same checks from a shell: `helm -n <ns> list` (status `deployed`) and `kubectl -n <ns> get jobs` (every `COMPLETIONS` `1/1`).
{% endhint %}

## Hostnames

Every hostname is `<name>.<domain>` for the screen people open and `<name>-<api>-api.<domain>` for each API, as the registries do: `fr` (Farmer Registry), `fr-staff-api`, `fr-partner-api`. Commons Services and the Composite follow the same rule:

| Service | Screen | APIs |
| --- | --- | --- |
| Master Data | `master-data` | `master-data-staff-api`, `master-data-public-api` (the public catalogue) |
| Partner Management | `partner-management` | `partner-management-staff-api`, `partner-management-partner-api` |
| Consent Manager | `consent-manager` (the console; its staff API under `/consent/` on the same host); `partner-consent-portal` (the Partner Consent Portal; its API under `/consent/v1/partner-portal/` on the same host) | `consent-manager-partner-api` |
| Audit Manager | — | `audit-manager-api` |
| IAM | `iam` (the IAM console), `iam-agent` (the agent screen) | `staff-iam`, `agent-iam` (earlier names, below), `iam-partner-api` |
| Composite (the Exchange) | `agri-composite` (the Composite console) | `agri-composite-partner-api` (partners call it; it serves the Composite's keys) |

Third-party services keep their own names (`keycloak`, `esignet`, `kafka`, `garage`). Two hosts keep earlier names: IAM's `staff-iam` and `agent-iam`, which the staff and agent screens of every OpenG2P product use; they will be renamed together with those products. Upgrading an install that has the earlier names: [Upgrading to the new hostnames](upgrades-and-uninstall.md#upgrading-to-the-new-hostnames).

## Settings that must agree across installs

Each install is configured on its own, yet some values are used by more than one install: the Exchange and the departments recognise each other by them. The defaults already agree, so a default install sets none of them. If you change one, change it in every install listed.

| Setting | Default | Must match in |
| --- | --- | --- |
| Composite partner ID | `agri-composite` | The Composite; its Partner Management entry `PARTNER_AGRI_COMPOSITE` in every install; the token presenter at the Exchange CM and the trusted presenter at the department CMs |
| Composite hostname | `agri-composite-partner-api.<Exchange domain>` | The departments' Partner Management reads the Composite's keys there (**Composite JWKS URL** otherwise). It was `agri-composite.<Exchange domain>`, now the Composite console: an upgraded department keeps the old URL until it is changed ([how](upgrades-and-uninstall.md#upgrading-to-the-new-hostnames)) |
| Consent token issuer | `agri-stack-exchange-cm` | The Exchange CM (issuer); the department CMs (trusted issuer) |
| Data controllers | `farmer-registry`, `crop-sown-registry`, `livestock-registry` | Each registry; the Composite's registries; consents; Partner Management scope policies |
| Subject ID types | `FAYDA_FAN`, `FARMER_ID` | Use cases, Partner Management policies (Master Data list `SUBJECT_ID_TYPE`), consents. The registries map the DCI type `UIN` to `FAYDA_FAN` |
| Purposes | `credit-assessment` | Use cases, Partner Management policies (Master Data list `CONSENT_PURPOSE`), consents |
| Exchange domain | `agrix.<parent domain>` | The department CMs read the Exchange CM's public keys there, and their Partner Management the Composite's |
| Exchange CM partner API hostname | `consent-manager-partner-api.<Exchange domain>` | The department CMs read the Exchange CM's public keys there (**Exchange CM JWKS URL** otherwise). It was `consent-manager-partner.<Exchange domain>`: upgrade Commons Services at the Exchange and in every department together, or the departments refuse the Exchange's consent tokens until they are upgraded |
