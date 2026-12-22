---
description: Installing the Farmer Registry.
---

# Farmer Registry

Step 1 of the [install steps](README.md#install-steps), in the Agriculture Department's namespace (`trial` in the example). Names and URLs on this page are from the [example topology](README.md#example-topology); use your own.

## Install

Follow the Farmer Registry's own guide: [Farmer Registry → Deployment](../../products/registry/farmer-registry/deployment/README.md). It installs Commons Base, Commons Services and the Farmer Registry. Set these fields on top:

| Chart | Field | Value |
| --- | --- | --- |
| Commons Services | Exchange Role (Consent Manager) | **department** |
| Commons Services | Exchange Domain (Consent Manager) | Empty when the Exchange is at `agrix.<parent domain>`; otherwise its domain |
| Commons Services | Partner Consent Portal? (Consent Manager) | **No** (the default) |
| Commons Services | Country Pack | The same as every other install (default `ETH`) |
| Commons Services | Load Sample People | **On** for a demo only (the default); the sample farmers are these people |
| Farmer Registry | Release name | e.g. `fr` (gives the hostname `fr-partner-api.<domain>`) |
| Farmer Registry | Install Registry Connector? | **On** (the default): the ingestion gateway, at `fr-connector.<domain>`; keep its hostname and **Partner API Service** defaults. It queues its work in the registry's own Redis (`<release>-redis-master`, database 1; the registry's own tasks use database 0), so the connectors of different registries never share a queue. Records it pushes are refused while **Verify Partner Signature** is on: the connector does not yet sign them the way the partner API checks |
| Farmer Registry | Load Sample Data | **On** for a demo only ([Sample Data](sample-data.md)) |

## Check

1. The registry's own checks pass ([Farmer Registry → Deployment](../../products/registry/farmer-registry/deployment/README.md)).
2. Note its partner search URL, for the [Composite](exchange.md#composite): `https://fr-partner-api.trial.openg2p.org/dci/registry/sync/search`.
3. Once the Exchange is installed, Partner Management serves the Composite's key:

   ```bash
   curl -s https://partner-management-partner-api.trial.openg2p.org/keys/PARTNER_AGRI_COMPOSITE
   ```

   If not: **Exchange Role** is not `department`, or Partner Management cannot reach `https://agri-composite-partner-api.<Exchange domain>/.well-known/jwks.json` (set **Exchange Domain**, or **Composite JWKS URL**); the PM staff API log ("Bootstrap").
