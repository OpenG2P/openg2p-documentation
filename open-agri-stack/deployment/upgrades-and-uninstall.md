---
description: Upgrading and uninstalling.
---

# Upgrades and Uninstall

## Upgrading

Each install is upgraded on its own, in Rancher (**Apps → Installed Apps → ⋮ → Edit/Upgrade**): pick the new chart version, keep the values, set **Timeout** to `1200` seconds in the Helm options (keep **Wait** on), **Upgrade**. The upgrade has succeeded when the app shows **Deployed** again and every Job of the release shows **1/1** in **Workloads → Jobs** ([a successful install](README.md#a-successful-install)). The Exchange and each department can upgrade on their own schedules. There is no upgrade script and no [OpenAgriStack](../README.md)-wide version yet.

| Install | On upgrade | Notes |
| --- | --- | --- |
| Commons Base, Commons Services | Each component's own Jobs and sanity checks run again | [Commons Helm chart](../../deployment/openg2p-commons-helm-chart.md); the CM's sanity suite runs on every upgrade ([CM deployment](../../consent-management/deployment/README.md#sanity-tests-in-cluster)) |
| Farmer Registry | The db-seed and sanity hook Jobs run again | [Data seeding](../../products/registry/farmer-registry/deployment/data-seeding.md#install-sequence) |
| Crop Sown Registry | The seed runs again (idempotent); activity types, indicators and the ODK mapping are updated in place | [Crop Sown Registry → Deployment](../../products/registry/crop-sown-registry/deployment/README.md); [upgrading an early install](../../products/registry/crop-sown-registry/versions/README.md#upgrading-an-early-install) |
| Livestock Registry | The seed runs again (idempotent); registers, event types and indicators updated in place, reporting views recreated; the dashboards Job updates its Superset dashboards | [Livestock Registry → Deployment](../../products/registry/livestock-registry/deployment/README.md#what-happens-on-install) |
| Composite | The console's database Job (idempotent), its IAM registration and the sanity hook run again | Below |

**Composite.**

* **Image versions:** **Image Tag** and **Console UI Image Tag**. The chart's default `develop` moves (pulled on every pod start); pin a released version in production.
* **Use cases:** a change to `composite.useCases` (or your own ConfigMap) is picked up by running pods within the reload interval, without a restart or a chart upgrade.
* **Registries and other settings** are environment variables: changing them rolls the pods.
* **Signing key:** kept on every upgrade (the chart reads its Secret back).
* **After a use case with new data scopes or purposes,** each department decides whether to widen the Composite's scope policy ([Releasing Registry Data to the Composite](../administration/releasing-data-to-the-composite.md#when-use-cases-change)).

After any upgrade, check the Composite, the CMs and the registries' partner APIs together: run the [test](testing.md).

**Upgrading an install from before the generated key.** The Exchange questions of Commons Services moved under `global.agriStackExchange` (so Partner Management sees the role too). On the upgrade form, set **Exchange Role** again (and **Exchange Domain** where used): left at `none`, it overrides the earlier answer. Such an install keeps its Composite key and Partner Management entries; rotating it later: [Keys: an older install](../administration/keys.md#an-older-install).

**Registries whose attachments do not open.** Registry versions on earlier Registry Platform `1.3.0` release candidates reach the object store at the in-cluster `commons-garage:3900`, and the links to documents and record images are signed for that host, which a browser cannot reach. From the next version the registries default to the store's public host. On the upgrade form, in **Infrastructure**, check that **Object Store (S3) Host** is `garage.<your domain>`, **Port** `443` and **Object Store Uses HTTPS** on: an earlier answer of `commons-garage` is kept otherwise. The same three values fix an older version without upgrading ([Object store](../../products/registry/registry/deployment/country-data-and-seeding.md)).

Rotating keys: [Keys](../administration/keys.md).

### Upgrading to the new hostnames

The Commons Services and Composite charts that follow the [hostname rule](README.md#hostnames) rename four hosts:

| Was | Now | Used by |
| --- | --- | --- |
| `agri-composite.<Exchange domain>` | `agri-composite-partner-api.<Exchange domain>` | Partners (the Composite's API and its keys); each department's Partner Management (the Composite's keys) |
| `agri-composite-console.<Exchange domain>` | `agri-composite.<Exchange domain>` | Staff (the Composite console) |
| `consent-partner-portal.<domain>` | `partner-consent-portal.<domain>` | Partner staff (the Partner Consent Portal) |
| `iam-staff-ui.<domain>` | `iam.<domain>` | Administrators (the IAM console) |

{% hint style="warning" %}
**The Composite rename changes what partners and the departments call.** After the upgrade `agri-composite.<Exchange domain>` is the console, so the old API host stops answering at once; no host serves both. Plan it with a partner notice, and change each department's Partner Management at the same time (step 3), or the registries refuse the Composite's calls.
{% endhint %}

1. **Before the upgrade.** Tell every partner the date and the new URLs: `https://agri-composite-partner-api.<Exchange domain>/composite/v1/...` for their calls and `https://agri-composite-partner-api.<Exchange domain>/.well-known/jwks.json` for the Composite's keys. Partners that allow-list hosts on their side add the new one first. On an internet-facing nginx ([nginx in front of the Composite](production.md#nginx-in-front-of-the-composite)), add the new host's server block and certificate first (a wildcard certificate for `*.<Exchange domain>` covers both).
2. **Upgrade** the Exchange (Composite and Commons Services), then Commons Services in each department. The Composite console's Keycloak client, its Staff Portal tile and the national-ID login's eSignet client follow the new hosts by themselves.
3. **Each department's Partner Management** keeps the Composite's old JWKS URL (an existing partner is left as it is on upgrade), and Partner Management has no screen to change it. Change it in the department's database, then wait 5 minutes for Partner Management's key cache:

    ```bash
    kubectl -n <department namespace> exec -it commons-postgresql-0 -- \
      psql -U postgres -d partner_management -c \
      "UPDATE pm_partners SET jwks_url = 'https://agri-composite-partner-api.<Exchange domain>/.well-known/jwks.json' WHERE partner_id = 'PARTNER_AGRI_COMPOSITE' AND keys_from_jwks_url"
    ```

    Where Commons Services sets **Composite JWKS URL**, change that value too.
4. **Keycloak redirects.** An upgrade does not change the redirect URIs of an existing public client. In Keycloak's admin console, in every install that has the client:
    * realm `partner` → **Clients** → `consent-partner-portal`: **Valid redirect URIs** `https://partner-consent-portal.<domain>/*`, **Web origins** `https://partner-consent-portal.<domain>`. Until then partner staff cannot log in.
    * realm `staff` → **Clients** → `iam-staff-ui`: **Valid redirect URIs** `https://iam.<domain>/*`.
5. **The IAM tile** in the Staff Portal keeps its old URL (an upgrade leaves it). In every install:

    ```bash
    kubectl -n <namespace> exec -it commons-postgresql-0 -- \
      psql -U postgres -d iam -c \
      "UPDATE staff_portal_applications SET application_url = 'https://iam.<domain>' WHERE application_mnemonic = 'iam-staff-ui'"
    ```
6. **Check:** run the [test](testing.md); its default hosts are the new ones.

## Uninstalling

`helm uninstall` leaves databases, IAM rows and some Secrets behind. Use each product's script, with `--dry-run` first.

| What | Script | Notes |
| --- | --- | --- |
| Composite | [`scripts/uninstall-agri-composite.sh`](https://github.com/openg2p/open-agri-stack/blob/develop/scripts/uninstall-agri-composite.sh) `--namespace <ns> [--release composite] [--keep-db] [--keep-iam] [--drop-signing-secret] [--force] [--dry-run] [--yes]` | Removes the release, leftover Jobs, and the ConfigMaps and Secrets labelled with the release; drops the console's database `agri_composite` and its role in `commons-postgresql` (unless `--keep-db`) and deletes the console's IAM rows (unless `--keep-iam`); the signing Secret only with `--drop-signing-secret`. Other options: `--console-db`, `--console-db-user`, `--console-mnemonic`, `--iam-db`, `--postgres-release`, `--postgres-namespace`, `--signing-secret`. `--force` runs while a Helm operation is in progress. Leaves the console's Keycloak client. No PVCs |
| Crop Sown Registry | [`scripts/uninstall-registry.sh`](https://github.com/OpenG2P/crop-sown-registry/blob/develop/scripts/uninstall-registry.sh) `--namespace <ns> [--release csr] [--keep-iam] [--keep-pvs] [--dry-run] [--yes]` | Also drops the registry's database and role in `commons-postgresql`, its IAM rows, PVCs and their PVs ([Uninstall](../../products/registry/crop-sown-registry/deployment/rancher.md#uninstall)) |
| Livestock Registry | [`scripts/uninstall-registry.sh`](https://github.com/OpenG2P/live-stock-registry/blob/develop/scripts/uninstall-registry.sh) `--namespace <ns> --release lsr [--keep-iam] [--keep-dashboards] [--keep-pvs] [--dry-run] [--yes]` | As for the Crop Sown Registry, and first removes the release's Superset dashboards ([Uninstall](../../products/registry/livestock-registry/deployment/rancher.md#uninstall)) |
| Farmer Registry | [`scripts/uninstall-registry.sh`](https://github.com/OpenG2P/farmer-registry/blob/develop/scripts/uninstall-registry.sh) `--namespace <ns> --release fr [--keep-iam] [--keep-dashboards] [--dry-run] [--yes]` | As above, and first removes the registry's Superset dashboards (its default release name is `registry`, so give `--release fr`) |
| Commons | `helm uninstall` of `commons-services`, then `commons` | [Commons Helm chart: tear down](../../deployment/openg2p-commons-helm-chart.md#tear-down) |

**Reinstalling Commons Services:** if its Superset starts with an empty database, the registries' dashboards are gone. Each registry imports its dashboards only when it is installed or upgraded: after the reinstall, upgrade (or redeploy) the Farmer Registry, the Crop Sown Registry and the Livestock Registry, keeping their values, and their `<release>-dashboards` Job imports them again.

None of the scripts touches Partner Management or the Consent Manager. The partners, their keys and their policies stay in Partner Management: in the Exchange, the Composite and the partners with their use-case policies; in each department, the Composite with its key and scope policies. If needed, disable the partners or revoke their policies there with a policy request ([access policies](../../platform/platform-services/partner-management/functional-specifications.md#access-policies)).
