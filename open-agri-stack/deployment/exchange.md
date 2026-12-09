---
description: Installing the Exchange.
---

# Exchange

Step 2 of the [install steps](README.md#install-steps), in the Exchange's own namespace (`agrix` in the example), before or after the registries. Names and URLs on this page are from the [example topology](README.md#example-topology); use your own. What the Exchange is made of: [The Exchange](../architecture/README.md#the-exchange).

In Rancher, **Apps → Charts**, in the Exchange's namespace, install in this order: [Commons Base](#commons-base), [Commons Services](#commons-services), [Composite](#composite). For each, tick **Customize Helm options before install** and set **Timeout** to `1200` seconds, keeping **Wait** on ([Installing a chart on Rancher](README.md#installing-a-chart-on-rancher)). Start each once the one before has [installed successfully](README.md#a-successful-install): **Deployed** in **Installed Apps** and every Job **1/1** in **Workloads → Jobs**.

## Commons Base

Chart **OpenG2P Commons Base** (`openg2p-commons-base`), release `commons`. Keep the defaults, except:

| Field | Value |
| --- | --- |
| Install Novu? | **No** |
| Install Kafka UI? | **No** (keep **Install Kafka?** on) |

## Commons Services

Chart **OpenG2P Commons Services** (`openg2p-commons-services`), release `commons-services`. For production, first create the Consent Manager's signing key Secret ([Production](production.md#exchange-consent-manager-signing-key)).

| Group | Field | Value |
| --- | --- | --- |
| Consent Manager | Exchange Role | **exchange** |
| Consent Manager | Partner Consent Portal? | **Yes**: also creates the portal's Keycloak realm `partner`, its client and roles, and the user attribute `partner_id` |
| AWE | Install AWE? | **Yes** (the default): the catalogue's changes are approved in AWE |
| Staff Portal | Install Staff Portal UI? | **Yes**: the staff's start page, with links to Keycloak, Partner Management, Master Data, the Consent Manager console, the AWE admin portal and the Composite console. Its Superset link leads nowhere: Superset is not installed at the Exchange |
| ODK | Install ODK Central? | **No** |
| Superset | Install Superset? | **No** |
| Verifiable Credentials | Install Inji Certify?, Install Inji Verify? | **No** |
| WebSub | Install WebSub? | **No** |

Keep the rest at the defaults: Master Data (with the same country pack as the registries), Partner Management, Consent Manager, eSignet and the Mock Identity System on; Keymanager off.

**Catalogue approvals in AWE.** Commons Services approves Master Data's changes (datasets, geography) through AWE by default (**Catalogue Approvals** `awe`), so keep AWE on. After the install, give the people who approve catalogue changes the role `MASTER_DATA_APPROVER` ([Approval through AWE](../../platform/platform-services/master-data-service/deployment.md#in-commons-services-on-by-default)). To approve inside Master Data instead, without AWE, set **Catalogue Approvals** to `permission` and **Install AWE?** to **No**.

**Use cases from the Composite in Partner Management.** Set Partner Management's catalogue source to the Composite's use cases (YAML below: `partner-management.staffPortalApi.catalogueSources`; not in the Rancher form). The **Use case** field of a policy is then a list of the Composite's published use cases, and Partner Management refuses a name the Composite does not publish. Left empty, the field is free text and only its form (`name@major`) is checked. The source can be set before the Composite is installed: until it answers, a use case is accepted with a warning for the approver.

<details>

<summary>The same choices as YAML (command-line installs)</summary>

```yaml
openg2p-inji-verify:
  enabled: false
global:
  agriStackExchange:
    role: exchange
openg2p-consent-manager:
  partnerPortal:
    enabled: true
partner-management:
  staffPortalApi:
    catalogueSources:
      - kind: use_cases
        url: http://composite-api/composite/v1/use-cases
        label: Agri Stack Composite
```

</details>

## Composite

Chart **Agri Stack Composite** (`openg2p-agri-composite`). Set or check these fields; keep every other field at its default. The registries are installed by now (step 1); if one is not, the Composite still installs, and that registry's source answers `unavailable` (or `error`, when the gateway answers 404 for its hostname) until it is.

| Group | Field | Value | Notes |
| --- | --- | --- | --- |
| — | Namespace | The Exchange's namespace (`agrix` in the example) | |
| — | Release name | `composite` | Keep it: the Exchange CM reads consent templates from `http://composite-api` (otherwise set `global.agriStackExchange.consentTemplateSourceUrl` in Commons Services, **Edit YAML**). The public hostnames and the partner ID stay `agri-composite` (below); only the in-cluster Services (`composite-api`, `composite-console`) take the release name |
| General | Base Domain | Empty: `agrix.openg2p.org` | `<namespace>.openg2p.org` by default; set it if your domain differs |
| General | Composite Hostname | Empty: `agri-composite-partner-api.agrix.openg2p.org` | The departments' Partner Management read the Composite's keys here |
| Integration | Composite Partner ID | `agri-composite` | The default. Must match in every install ([settings that must agree](README.md#settings-that-must-agree-across-installs)) |
| Integration | Farmer Registry Search URL | `https://fr-partner-api.trial.openg2p.org/dci/registry/sync/search` | Required ([Farmer Registry](farmer-registry.md#check)) |
| Integration | Crop Sown Registry Search URL | `https://csr-partner-api.dept1.openg2p.org/dci/registry/sync/search` | Required ([Crop Sown Registry](crop-sown-registry.md#check)) |
| Integration | Livestock Registry Search URL | `https://lsr-partner-api.dept1.openg2p.org/dci/registry/sync/search` | Optional. Empty: `loan-profile` answers without the farmer's animals (its `livestock` source reports `error`) ([Livestock Registry](livestock-registry.md#check)) |
| Agri Stack exchange | Consent Mode | `exchange` | The default |
| Signing key | Generate Signing Key | On | The default: creates Secret `agri-composite-signing` once and keeps it |
| Console | Enable Console | On | The default: the staff console at `agri-composite.agrix.openg2p.org` |

Registry URLs are each registry's public partner API host, `<release>-partner-api.<department domain>`, never an in-cluster service name. Production: [Production](production.md#composite). Every option: [Composite Chart Settings](composite-chart-settings.md). To set or change a URL after the install: Rancher → **Apps → Installed Apps** → `composite` → **Upgrade**, the same fields (the [console](../composite/console.md) shows the registries but is read-only).

## Check

```bash
helm -n agrix list
curl -s https://consent-manager-partner-api.agrix.openg2p.org/api/consent-manager-partner/.well-known/jwks.json
curl -s https://agri-composite-partner-api.agrix.openg2p.org/composite/v1/use-cases
curl -s https://agri-composite-partner-api.agrix.openg2p.org/.well-known/jwks.json
curl -s -o /dev/null -w '%{http_code}\n' 'https://agri-composite-partner-api.agrix.openg2p.org/composite/v1/internal/consent-templates?partner=bank-a'
```

| Expect | If not |
| --- | --- |
| Three releases `deployed`, and every Job `1/1` (`kubectl -n agrix get jobs`) | `kubectl -n agrix get pods`; a Job waiting for a service of a release not yet installed ([a successful install](README.md#a-successful-install)) |
| The CM's public keys | The Consent Manager's pod and log |
| `loan-profile` listed | The Composite API's log |
| The Composite's public key | Secret `agri-composite-signing` and the Composite API's log |
| `404` for the internal path | Another code: an older Composite chart, or Istio older than 1.15 ([internal API](composite-chart-settings.md#hostnames-and-ingress)) |

The Partner Consent Portal opens at `https://partner-consent-portal.agrix.openg2p.org`. The Exchange's own Partner Management does not list the Composite: only the departments check its signature ([what connects the installs](README.md#what-connects-the-installs)). Next: step 3 of the [install steps](README.md#install-steps).
