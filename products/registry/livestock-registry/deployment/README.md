---
description: >-
  Deploying the Livestock Registry: install order and what its Jobs load.
---

# Deployment

This page lists the order and what runs on install. What the Livestock Registry is and how it is packaged: [Livestock Registry](../README.md#how-it-is-packaged). The install steps and choices: [Deploying on Rancher](rancher.md).

## Order

1. [Infrastructure setup](../../../../operations/deployment/infrastructure-setup/) and [environment creation](../../../../operations/deployment/environment-setup-multi-node.md).
2. **commons-base**, then **commons-services**, in the namespace ([Commons Helm Chart](../../../../deployment/openg2p-commons-helm-chart.md)). Which commons-services settings it needs: [Prerequisites](rancher.md#prerequisites).
3. The Livestock Registry: [Deploying on Rancher](rancher.md).

No other registry is needed: the owner's Farmer ID is checked by format only. To share animals through the Exchange, the registry is added to a use case afterwards ([Adding a Registry](../../../../open-agri-stack/registries/adding-a-registry.md)).

## What happens on install

The install runs the platform's Kubernetes Jobs. Which run, in what order and why: [Kubernetes Jobs](../../registry/deployment/README.md#kubernetes-jobs) (column **LSR**). What is particular to the Livestock Registry:

* **`db-seed`** loads the registers, the Animal and Veterinarian screens, search and intake forms, the event types and indicators, the DCI output and its templates, the theme, and the reporting views. With **Load Sample Data**, also the sample vets and animals, the sample approval policies and the demo staff users they name.
* **`activity-samples`**, only with **Load sample events**, records the sample births, vaccinations, treatments, sale and death.
* **`dashboards`** imports the [dashboards](../README.md#dashboards) into the namespace's Superset, named after the release. Off with `registry.dashboards.enabled: false`.

The seed is idempotent: on upgrade, the registers, screens, search, event types and indicators are updated in place, and the reporting views recreated. The dashboards Job updates the release's dashboards in Superset. On start, the APIs add any column a newer version declares to the existing tables, and publish the data scope catalogue.

{% hint style="warning" %}
db-seed waits for AWE. If AWE in commons-services is down, db-seed blocks, the install times out, and the later Jobs are never created. If you see no sanity Job, check db-seed and commons-services first.
{% endhint %}

## Next

* [Deploying on Rancher](rancher.md): prerequisites, choices, sample data, checks after install, uninstall
* [Customisation](../customisation.md): what a country changes
