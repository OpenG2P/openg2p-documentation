---
description: >-
  Deploying the Agents Registry: install order and what its Jobs load.
---

# Deployment

This page lists the order and what runs on install. What the Agents Registry is and how it is packaged: [Agents Registry](../README.md#how-it-is-packaged). The install steps and choices: [Deploying on Rancher](rancher.md).

## Order

1. [Infrastructure setup](../../../../operations/deployment/infrastructure-setup/) and [environment creation](../../../../operations/deployment/environment-setup-multi-node.md).
2. **commons-base**, then **commons-services**, in the namespace ([Commons Helm Chart](../../../../deployment/openg2p-commons-helm-chart.md)). Which commons-services settings it needs: [Prerequisites](rancher.md#prerequisites).
3. The Agents Registry: [Deploying on Rancher](rancher.md).

No other registry is needed, and the Exchange is not involved: the Agents Registry shares nothing with partners.

## What happens on install

The install runs the platform's Kubernetes Jobs. Which run, in what order and why: [Kubernetes Jobs](../../../../products/registry/registry/deployment/README.md#kubernetes-jobs) (column **AR**). What is particular to the Agents Registry:

* **`db-seed`** loads the registers, the Agent screens, search and intake form, the training activity types and indicators, and the reporting views. With **Load Sample Data**, also the country pack's sample agents, the sample Agent approval policies and the demo staff users they name.
* **`activity-samples`**, only with **Load sample trainings**, records the sample trainings and certifications.

The seed is idempotent: on upgrade, the registers, screens, search, activity types and indicators are updated in place, and the reporting views recreated. On start, the APIs add any column a newer version declares to the existing tables.

{% hint style="warning" %}
db-seed waits for AWE. If AWE in commons-services is down, db-seed blocks, the install times out, and the later Jobs are never created. If you see no sanity Job, check db-seed and commons-services first.
{% endhint %}

## Next

* [Deploying on Rancher](rancher.md): prerequisites, choices, sample data, checks after install, uninstall
* [Customisation](../customisation.md): what a country changes
