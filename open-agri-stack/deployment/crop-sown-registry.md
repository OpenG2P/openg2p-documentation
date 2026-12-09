---
description: Installing the Crop Sown Registry.
---

# Crop Sown Registry

Step 1 of the [install steps](README.md#install-steps), in the Crops Department's namespace (`dept1` in the example). Names and URLs on this page are from the [example topology](README.md#example-topology); use your own.

## Install

Follow the Crop Sown Registry's own guide: [Crop Sown Registry → Deployment](../../products/registry/crop-sown-registry/deployment/README.md) and [Deploying on Rancher](../../products/registry/crop-sown-registry/deployment/rancher.md). It installs Commons Base, Commons Services and the Crop Sown Registry. Set these fields on top:

| Chart | Field | Value |
| --- | --- | --- |
| Commons Services | Exchange Role (Consent Manager) | **department** |
| Commons Services | Exchange Domain (Consent Manager) | Empty when the Exchange is at `agrix.<parent domain>`; otherwise its domain ([Separate Clusters](separate-clusters.md)) |
| Commons Services | Partner Consent Portal? (Consent Manager) | **No** (the default) |
| Commons Services | Country Pack | The same as every other install (default `ETH`) |
| Commons Services | Load Sample People | **On** for a demo only (the default); the sample crop seasons are for these people |
| Crop Sown Registry | Release name | e.g. `csr` (gives the hostname `csr-partner-api.<domain>`) |
| Crop Sown Registry | Install Registry Connector? | **On** (the default): the ingestion gateway, at `csr-connector.<domain>`; keep its hostname and **Partner API Service** defaults. It queues its work in the registry's own Redis (`<release>-redis-master`, database 1; the registry's own tasks use database 0), so the connectors of different registries never share a queue. Records it pushes are refused while **Verify Partner Signature** is on: the connector does not yet sign them the way the partner API checks |
| Crop Sown Registry | Load Sample Data, Load sample crop seasons | **On** for a demo only ([Sample Data](sample-data.md)) |

## Check

1. The registry's own checks pass ([Deploying on Rancher](../../products/registry/crop-sown-registry/deployment/rancher.md)).
2. Note its partner search URL, for the [Composite](exchange.md#composite): `https://csr-partner-api.dept1.openg2p.org/dci/registry/sync/search`.
3. Once the Exchange is installed, Partner Management serves the Composite's key:

   ```bash
   curl -s https://partner-management-partner-api.dept1.openg2p.org/keys/PARTNER_AGRI_COMPOSITE
   ```

   If not: as for the [Farmer Registry](farmer-registry.md#check).
