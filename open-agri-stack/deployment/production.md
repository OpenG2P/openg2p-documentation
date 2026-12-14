---
description: Preparing an install for production.
---

# Production

A demo install keeps the defaults; a production install changes the items below, during the [install steps](README.md#install-steps). Names and commands on this page are from the [example topology](README.md#example-topology); use your own. The registries' own production settings are in their guides ([Farmer Registry](../../products/registry/farmer-registry/deployment/README.md#before-going-to-production), [Crop Sown Registry](../../products/registry/crop-sown-registry/deployment/rancher.md#production), [Agents Registry](../../products/registry/agents-registry/deployment/rancher.md#production), [Livestock Registry](../../products/registry/livestock-registry/deployment/rancher.md#production)). A production install loads no sample data: [Sample Data: in production](sample-data.md#in-production).

## Topology

In production, each department and the Exchange usually run on their own clusters: [Separate Clusters](separate-clusters.md).

## Capacity

Size the services a query passes through together: the Composite, the Exchange's and each department's Consent Manager partner API, the registries' partner APIs and the Audit Managers. Two Composite pods serve about 16 queries a second when the rest keeps up; the settings for that, and how to size for more: [Performance and Capacity](../performance/README.md).

## Exchange Consent Manager signing key

The demo key is public: anyone could sign consent tokens the departments accept. Create the Secret before installing Commons Services:

```bash
kubectl -n agrix create secret generic agrix-cm-signing \
  --from-file=cm_signing.p12=./cm_signing.p12 --from-literal=password='<p12 password>'
```

## Exchange: Commons Services

| Field | Value | Why |
| --- | --- | --- |
| Base Domain (both commons charts) | The Exchange's domain | The departments find the Exchange CM at `agrix.<parent domain>`; with another name, each department sets **Exchange Domain** |
| Signing Key (Consent Manager) | **existing** | Use your own key |
| Signing Key Secret | `agrix-cm-signing` | The Secret above |
| Signing Key ID | e.g. `agrix-cm-2026-01` | Stamped on each consent token; change it when the key is rotated |
| Install Mock Identity System? | **No** | eSignet connected to the real national ID system |
| Load Sample People | **Off** | |

Step by step: [replacing the demo key](../../consent-management/deployment/README.md#replacing-the-demo-key-for-production-rancher-step-by-step).

## Composite

| Field | Value | Why |
| --- | --- | --- |
| Base Domain | The same as the Exchange's commons | Every hostname sits under it |
| Image Tag, Console UI Image Tag | A released version | `develop` images move |
| Composite Hostname, Console Hostname | Under the Exchange domain | Partners call the Composite there |
| Allowed Browser Origins (CORS) | `https://<Partner Consent Portal hostname>` | The Partner Consent Portal reads the use-case list |
| Enable Autoscaling, Min/Max Replicas | On, with **Min Replicas at least 2**, [sized to the load](../performance/README.md) (or a fixed **Replica Count** of 2 or more) | A demo install runs one pod; two or more keep partners served during an upgrade, a node drain or a pod failure |
| Pod Disruption Budget | **On** (needs at least 2 API pods) | Keeps one API pod running while nodes are drained |
| Edge Rate Limit, Edge Limit (Requests) | On, above the expected peak of all partners together | [Edge rate limit](#edge-rate-limit) |

### nginx in front of the Composite

The Composite's host (e.g. `agri-composite-partner-api.<exchange domain>`) is the one public entry for partners. On the internet-facing nginx, give it its own server block that limits each client IP, caps the request size and closes slow clients, before anything reaches the cluster. It is the cheapest layer of [rate limiting](../composite/rate-limiting.md), the only one per client IP, and it stops a flood of made-up partner IDs before the Composite has to look them up ([senders not seen recently](../composite/request-handling.md#senders-not-seen-recently)).

```nginx
# http { } context, once:
limit_req_zone  $binary_remote_addr zone=composite_ip:10m rate=20r/s;
limit_conn_zone $binary_remote_addr zone=composite_conn:10m;

server {
    listen <public-nginx-ip>:443 ssl;
    server_name agri-composite-partner-api.<exchange domain>;
    ssl_certificate     /etc/letsencrypt/live/agri-composite-partner-api.<exchange domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/agri-composite-partner-api.<exchange domain>/privkey.pem;

    client_max_body_size  256k;   # a query envelope is a few kB
    client_body_timeout   10s;
    client_header_timeout 10s;
    limit_req        zone=composite_ip burst=40 nodelay;
    limit_conn       composite_conn 20;
    limit_req_status  429;
    limit_conn_status 429;

    location / {
        proxy_pass         http://openg2pClusterUpstream;
        proxy_http_version 1.1;
        proxy_read_timeout 30s;   # above the Composite's overall timeout (10 s) and the CM's (5 s)
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host  $host;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

* `rate`, `burst` and `limit_conn` are examples for one client IP: set them above what one partner sends at its peak. A partner whose calls all leave through one NAT address counts as one client. Several nginx servers behind a load balancer each count their own.
* Over the limit nginx answers `429` (plain text, not a signed envelope); partners retry after a pause.
* The Composite's own limits stay as they are: the gateway limit for all partners together ([below](#edge-rate-limit)) and the per-partner limit of each use case.
* The internal API (`/composite/v1/internal`) and the console's admin API (`/composite/v1/admin`) answer `404` on this host whatever nginx forwards; the console has its own host.
* Refuse unknown hosts on the public nginx, as for the [public catalogue](#public-catalogue-master-data).

### Edge rate limit

The Composite chart limits calls to its use-case API (`/composite/v1/use-cases`) at the Istio ingress gateway, for all partners together, before they reach a pod. Other paths of the Composite, and other installs, are not limited. What it is: [Rate Limiting](../composite/rate-limiting.md); the settings: [chart settings](composite-chart-settings.md#scaling-and-rate-limits).

1. In Rancher, **Upgrade** the Composite release (e.g. `composite`), group **Rate Limits**.
2. Turn **Edge Rate Limit** on and set **Edge Limit (Requests)** and **Edge Limit Interval** above the expected peak of all partners together. The limit is counted per gateway pod: two pods allow up to twice the number.
3. Upgrade. The chart creates the EnvoyFilter `<namespace>-<release>-edge-ratelimit` (e.g. `agrix-composite-edge-ratelimit`) in `istio-system`, beside any EnvoyFilters already there:

```bash
kubectl -n istio-system get envoyfilter
```

Turning the setting off, or uninstalling the Composite, removes the EnvoyFilter.

## The Composite's key

The install generates it. Where keys must come from your organisation's own key management, create the Secret `agri-composite-signing` with your `.p12` before installing the Composite ([Keys: use your own key](../administration/keys.md#use-your-own-key)). Only the Composite and its operators may read the Secret.

## Approvals

Separate who raises and who approves Partner Management requests, at the Exchange and in each department ([Managing Partners](../administration/managing-partners.md#onboard-a-partner), [Releasing Registry Data to the Composite](../administration/releasing-data-to-the-composite.md#add-the-policy)).

## Services that stay internal

Partner Management's partner API and the CMs' partner APIs have no login: check that no public route exposes them (the charts put them on the internal gateway). The Composite's API is the only public entry for partners; on its host the Composite's own internal API and the console's admin API answer `404` ([chart settings](composite-chart-settings.md#hostnames-and-ingress)). Keep `composite.istio.virtualservice.publicAdminApi` off.

## Public catalogue (Master Data)

Commons Services serves Master Data's [public catalogue](../../platform/platform-services/master-data-service/public-catalogue.md) (the anonymous, read-only `/public/` API, with the datasets marked public) on its own host, `master-data-public-api.<base domain>`, which serves only `/public/`. Like every host, it is on the internal gateway: reachable over WireGuard only. Publishing it on the internet is a separate decision: which datasets may be public is each department's.

The API does not limit callers itself (behind proxies it cannot tell them apart), so **limit the public host as a whole at the public nginx**, the only entry from the internet.

1. **DNS:** in Route 53, an A record `master-data-public-api.<base domain>` → the public nginx. It takes precedence over the wildcard `*.<base domain>`, which keeps pointing at the private nginx; every other host stays private.
2. **TLS:** a certificate for the host on the public nginx (e.g. certbot).
3. **nginx:** a server block for the host that forwards only `/public/`, with a rate limit for the whole host:

```nginx
# http { } context, once:
limit_req_zone $server_name zone=mds_catalogue:1m rate=50r/s;

server {
    listen <public-nginx-ip>:443 ssl;
    server_name master-data-public-api.<base domain>;
    ssl_certificate     /etc/letsencrypt/live/master-data-public-api.<base domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/master-data-public-api.<base domain>/privkey.pem;

    location /public/ {
        limit_except GET HEAD OPTIONS { deny all; }
        limit_req        zone=mds_catalogue burst=100 nodelay;
        limit_req_status 429;
        proxy_pass         http://openg2pClusterUpstream;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host  $host;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
    location / { return 404; }
}
```

   * `rate` and `burst` are examples: set them to what the Master Data API handles (here about 50 requests a second for all callers together, with bursts of 100). Beyond them nginx answers `429`.
   * The key `$server_name` makes one limit for the host. Several nginx servers behind a load balancer each count their own: divide the rate by their number.
4. **Refuse unknown hosts** on the public nginx, if not already done. Otherwise a request with another `Host` (e.g. `master-data-staff-api.<base domain>`) falls into the first server block and reaches a private service:

```nginx
server { listen <public-nginx-ip>:443 ssl default_server; ssl_reject_handshake on; }
server { listen <public-nginx-ip>:80  default_server; return 444; }
```

5. **Check:** `https://master-data-public-api.<base domain>/public/datasets` answers from the internet; any other path there answers `404`; the Master Data staff API host still answers over WireGuard only.

Internal users keep reaching `/public/` on the Master Data staff API host (`master-data-staff-api.<base domain>/public/…`), which the nginx limit does not touch. For heavy public use, put a CDN with caching (e.g. CloudFront, with AWS WAF rate rules) in front: the API marks its answers cacheable for 5 minutes.

## Remove test leftovers

If the test ran on this install: [Testing: clean up](testing.md#clean-up). Also disable the partner `PARTNER_CM_SANITY` in Partner Management if this install ran the Consent Manager's former e2e sanity (Consent Manager `0.0.0-develop.103` or older, **Run Full E2E** on). Sample data cannot be removed cleanly: an install that loaded it is installed fresh ([Sample Data](sample-data.md#in-production)).

## Keep

* The Audit Manager on in every install.
* Backups of each Partner Management and Consent Manager database: partners, keys, policies and consents live there.
