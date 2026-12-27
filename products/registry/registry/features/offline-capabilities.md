---
description: >-
  What works without a connection in an OpenG2P registry: collecting data in
  the field, and carrying and verifying credentials.
---

# Offline Capabilities

Many of the people a registry serves live where connectivity is poor or absent. OpenG2P recognises this: field work should not stop, and people should not be left out, because there is no network.

The approach is simple: **capture in the field, send when connected, and let the registry check and approve.** The registry stays the single source of truth, and data collected offline goes through the same controls as any other data.

It works in the other direction too. The registry can **issue verifiable credentials**, so people carry trusted registry data with them to places the registry itself cannot be reached.

## What works offline

| Capability | What it offers | Today |
| --- | --- | --- |
| **Collect data** | Field staff fill in forms on a phone or tablet, with photos and location. Forms are kept on the device and sent when it is back online. | [ODK](../../../../tools/odk-collection-app/README.md) |
| **Carry credentials** | The registry issues verifiable credentials from its own records, as a printed card with a signed QR code or into a mobile wallet. Once issued, a person can carry proof of who they are and what the registry holds about them; the printed card needs no phone or connection to present. | [Verifiable Credentials](../../../../platform/platform-services/vc-issuance/README.md) |
| **Verify credentials** | The QR code holds the person's details, signed by the issuer. A verifier scans it and checks the signature with the issuer's public key, with no lookup in the registry. | [Verification](../../../../platform/platform-services/vc-issuance/verification.md) |

{% hint style="info" %}
The QR code is designed to be verified offline, but the verifier available today is a web page, which needs a connection. Verifying with no connection at all needs an app on the verifier's device that holds the issuer's public key ([details](../../../../platform/platform-services/vc-issuance/phase-1-paper-credential.md)).
{% endhint %}

## What happens when the data is sent

The registry processes the forms once they arrive. A form can be used to:

* register a new person or household
* update an existing record
* record an activity, such as a visit or a sowing

New registrations and updates go through the registry's usual [checks and approval](change-management-and-approval-workflow.md). Activities are validated and added to an [activity register](activity-register.md#pulling-activities-from-odk-central).

Collection is not tied to one tool. ODK is used today, and other field apps, such as an agent app, can bring data in through the same [Connector](../../../../platform/platform-services/connector/README.md) and [partner APIs](../design/partner-apis.md).

## What needs a connection

* sending the collected data
* checking for duplicates, and approvals
* issuing a credential, which is done once; it is then used offline
* using the Staff Portal and the [Agent Portal](agent-portal.md)
* verifying a credential with today's web-based verifier
