---
description: >-
  Phase 2 — install your registry into a namespace with demo data, dashboards
  and maps, and prove it works.
---

# Phase 2 — Run it in a sandbox

A sandbox is a **throwaway namespace with demo data in it** — for showing the
registry, exercising it, and catching mistakes before they matter. Everything
here is the opposite of what you want in production, which is
[Phase 3](go-to-production.md).

## 1. Check the environment first

Your registry brings none of the shared services. They come from
**commons-services**, and the install fails in confusing ways when they are
missing.

| Service | Used for |
|---|---|
| PostgreSQL | The registry, Master Data and AWE databases |
| Keycloak | Staff and beneficiary sign-in |
| **Master Data (MDS)** | Geography and the country pack — **required**, see step 2 |
| AWE | Change-request approvals |
| Consent Manager, Partner Management | Consent-aware data sharing |
| Audit Manager | The audit trail |
| S3 object store | Documents, photos, templates |
| Superset | Dashboards, if you want them |

```bash
kubectl -n <namespace> get pods | grep commons
```

{% hint style="danger" %}
**Fix commons before installing.** The db-seed job waits for AWE to be healthy.
If AWE is down, db-seed blocks, Helm's timeout expires, and the release is marked
failed **before the sanity job is ever created** — so you get no test output to
diagnose from.
{% endhint %}

## 2. Load a country pack into Master Data

Do this **before** installing the registry. A country pack gives the deployment
its administrative hierarchy, its **datasets** — the options of every coded
dropdown — and, optionally, sample people who live at real addresses in it.

Enable them on the Master Data chart (`masterData.geoSeed` when it is installed
through commons-services):

```yaml
geoSeed:
  countryPack: ETH      # a directory under openg2p-data/packs — see the note below
  load:
    geo: true           # administrative units — required
    codelists: true     # datasets — required: dropdowns read them live
    samples: true       # sample individuals and households
  domains: []           # domain lists your registry needs, e.g. [agriculture]
```

{% hint style="warning" %}
**Without a hierarchy in MDS, bulk generation refuses to run and maps break.**
Every generated record must point at a real administrative unit.

**Without datasets in MDS, every coded dropdown is empty.** A list under a pack's
`domains/` (for example `agriculture`) is loaded only when that domain is named in
`domains` — a Farmer Registry needs `[agriculture]`. A domain the pack lacks is
skipped, with a warning in the Master Data seed Job's log.

**Pick a pack with samples for a demo.** The MDS chart's default, the fictitious
`XKM`, has geography and datasets but **no sample people**. `ETH` has both; it is
real geography under CC BY-IGO, so attribute it wherever its boundaries are shown.

**Without samples in MDS**, a registry's sample loader stops db-seed with the
reason. There is no fallback: either load the samples or keep the registry's
**Load Sample Data** off.
{% endhint %}

Concepts: [Country Packs](../../../../../platform/platform-services/master-data-service/country-packs.md)
· [Master Data Service](../../../../../platform/platform-services/master-data-service/README.md)

## 3. Install

**From Rancher** (recommended — the form is generated from your chart):

1. **Apps → Repositories** — add the OpenG2P catalogue if it is not there.
2. **Apps → Charts** — pick your registry. Tick **Show pre-release versions** to
   see development builds.
3. Name the release, tick **Customize Helm options before install**.
4. Set the ingress hostname; leave the rest at defaults for a sandbox.

**From the CLI:**

```bash
helm repo add openg2p https://openg2p.github.io/openg2p-helm
helm repo update
helm install <release> openg2p/openg2p-<domain>-registry \
  --version <published-version> \
  --namespace <namespace> --create-namespace \
  --set global.registryHostname=<host>
```

Install the **published** chart, not the folder in your repository: CI sets the image
versions only when it publishes. If you publish to your own Helm repository, use its
address.

The release name scopes Keycloak clients, S3 buckets and secrets, so several
registries can share a namespace.

## 4. Turn on the demo data

Two kinds of data, for two different purposes. This is the part most often
misunderstood:

<table>
  <thead><tr><th width="130">Kind</th><th>What it is</th><th width="230">Switch</th></tr></thead>
  <tbody>
    <tr>
      <td><strong>Sample</strong></td>
      <td>A few dozen realistic records a human reads in the portal. Comes from the country pack's sample people, augmented with your domain fields. Also loads your sample approval policies and the demo staff users they name.</td>
      <td><code>registry.dbSeed.loadSampleData</code><br><code>registry.dbSeed.loadImages</code></td>
    </tr>
    <tr>
      <td><strong>Bulk</strong></td>
      <td>Tens or hundreds of thousands of invented records, so dashboards and maps have volume. Nobody reads an individual row. Only for a registry that ships its own generator: the National Social Registry does, the Farmer Registry does not.</td>
      <td><code>analytics.bulkSample.enabled</code></td>
    </tr>
  </tbody>
</table>

For a sandbox, turn on sample data, and bulk data if your registry has a generator:

```yaml
registry:
  dbSeed:
    loadSampleData: true
    loadImages: true
analytics:
  bulkSample:
    enabled: true      # only if your chart has a bulk generator
```

{% hint style="info" %}
`analytics.*` is **your chart's** key, not the platform's, so it may not appear in
the generated Rancher form unless you declared it in `questions.own.yaml`. Set it
in the YAML editor alongside the form.
{% endhint %}

Details, with every switch from commons-services to the registry:
[Country data & seeding](../../deployment/country-data-and-seeding.md#configuration-or-sample-every-switch)

## 5. Turn on reporting

Dashboards and maps never read your register tables. They read **reporting
views** — one per entity, carrying geography and workflow columns with personal
data withheld. Most are generated at install from your schema; you hand-write
only the ones that pair entities or derive bands.

```yaml
analytics:
  reportingViews:
    enabled: true
    generate: true
    refreshSchedule: "0 * * * *"
registry:
  dashboards:
    enabled: true      # imports the bundle your chart ships
mapsContent:
  enabled: true
```

Concepts: [Reporting views](../../../../../platform/platform-services/reporting-and-analytics/reporting-views.md)
· [Dashboards](../../../../../platform/platform-services/reporting-and-analytics/dashboards.md)
· [Map drill-down](../../../../../platform/platform-services/reporting-and-analytics/map-drill-down.md)
· [Setting up reporting](../../../../../platform/platform-services/reporting-and-analytics/setting-up-reporting.md)

## 6. Read the sanity checks

The sanity suite runs on every install and upgrade: smoke checks that the APIs
are up and DCI search is served. It creates no data. Read its result:

```bash
kubectl -n <namespace> logs job/<release>-sanity
```

Details: [Testing & the sanity suite](../../deployment/testing-and-sanity-suite.md)

## 7. Verify

Work down this list; each failure points somewhere specific.

| Check | If it fails |
|---|---|
| All jobs completed: `kubectl -n <ns> get jobs` | Jobs are ordered — the **first** failure blocks the rest. Fix that one |
| `<release>.<domain>` shows the Keycloak login | Ingress / hostname |
| You can sign in as `admin` (password `admin`, from commons-base) or, with sample data, as a demo staff user (**AWE Approver User Password**) | Change the temporary password when prompted |
| Your registers appear, with their tabs and sections | `meta_data/register-metadata` — most likely a section/ORM field-name mismatch |
| A sample record opens and shows data | Sample data did not load, or the fields disagree |
| Dashboards show numbers | Reporting views, or no data loaded |
| The map drills down | MDS hierarchy missing or geo columns absent from the views |
| The sanity job passed | Read its log: each check is titled, with its result |

Once all of these pass, your registry works. Now install it properly:

---

**Next:** [Phase 3 — Go to production](go-to-production.md)
