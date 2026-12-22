---
description: >-
  Deploying the Crop Sown Registry: install order and what its Jobs load.
---

# Deployment

This page lists the order and what runs on install. What the Crop Sown Registry is and how it is packaged: [Crop Sown Registry](../README.md#how-it-is-packaged). The install steps and choices: [Deploying on Rancher](rancher.md).

## Order

1. [Infrastructure setup](../../../../operations/deployment/infrastructure-setup/) and [environment creation](../../../../operations/deployment/environment-setup-multi-node.md).
2. **commons-base**, then **commons-services**, in the namespace ([Commons Helm Chart](../../../../deployment/openg2p-commons-helm-chart.md)). Which commons-services settings it needs: [Prerequisites](rancher.md#prerequisites).
3. The Crop Sown Registry: [Deploying on Rancher](rancher.md).

The Farmer Registry is not needed ([why](../README.md#how-it-relates-to-the-farmer-registry)).

## What happens on install

The install runs the platform's Kubernetes Jobs. Which run, in what order and why: [Kubernetes Jobs](../../registry/deployment/README.md#kubernetes-jobs) (column **CSR**). What is particular to the Crop Sown Registry:

* **`db-seed`** loads the registers, activity types, indicators, ODK mapping, Cluster screens, reporting views and DCI templates. With **Load Sample Data**, also the two sample clusters, the sample Cluster approval policies and the demo staff users they name.
* **`activity-samples`**, only with **Load sample crop seasons**, records the sample crop seasons.
* **`dashboards`** imports the [dashboards](../README.md#dashboards) into the namespace's Superset, named after the release. Off with `registry.dashboards.enabled: false`.

The seed is idempotent. On upgrade, activity types, indicators and the ODK mapping are updated in place. Cluster screens are inserted once; changes to them need an upgrade script (see [Customisation](../customisation.md#clusters)). The scripts in `meta_data/zz-upgrades/` run on every upgrade and change only what is still out of date, for example the check on the coordinator's phone number (data already stored is kept).

{% hint style="warning" %}
db-seed waits for AWE. If AWE in commons-services is down, db-seed blocks, the install times out, and the later Jobs are never created. If you see no sanity Job, check db-seed and commons-services first.
{% endhint %}

### Upgrading an install from before 1.0.0

Installs from before the Cluster ID was generated are brought up to date on upgrade by `meta_data/zz-upgrades/`: it adds the **Programme Cluster Code** field, turns on ID generation and updates the Cluster screens and search. Existing clusters keep their typed codes as Cluster IDs, since activities refer to them, and the code is also copied into the Programme Cluster Code.

## Next

* [Deploying on Rancher](rancher.md): prerequisites, choices, sample data, ODK, checks after install
* [Customisation](../customisation.md): what a country changes
