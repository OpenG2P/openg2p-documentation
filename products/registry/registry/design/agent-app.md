---
description: OpenG2P agent mobile app for registry-platform 1.3.
---

# Agent App

The Agent App is a React Native phone or tablet client for field agents. An agent logs in, sees the systems the phone is connected to, fills intake forms, opens authorized registry records, and creates change requests. Form fill and change-request work can continue offline. Offline registrations, cached records, and unsynced change requests stay encrypted on the device.

The app sits beside the existing `1.3` web agent UI. That web UI is a credential task list. The mobile app hosts a React Native section renderer SDK for forms and uses a React Native client SDK for login, tokens, the encrypted store, sync, and the API envelope.

## Overall design

<figure><img src="../../../../.gitbook/assets/agent-app-architecture.png" alt="Agent app overall design"><figcaption><p>Agent app overall design: mobile client, thin BFF, identity, registry 1.3, and later disbursement systems</p></figcaption></figure>

The phone talks to a thin BFF. The BFF finishes agent login and forwards registry calls with the agent session. IAM and Keycloak authenticate the agent. The Agent Portal API and registry serve forms, records, and change requests. PBMS and G2P Bridge stay waiting until an agent-facing API exists. Program submit stays in the registry.

## Features

The first release covers the registry work an agent does away from a desk:

- Log in as an agent, never as staff.
- Show Home as connected systems, then each system's functions, with counts.
- View intake forms and open one in the app.
- Draft intake forms, including offline fill after the definition has been downloaded.
- Search and open registry records the agent is allowed to see.
- Sync the entire record list, one page, or one record, so a change request can be created with no coverage.
- Create and view change requests. Approve and reject stay on the staff API.
- Submit a beneficiary for a program as registry intake. The registry stores the submission. Program submit does not call PBMS.
- Upload unsynced registrations and change requests when the phone is back online.

National ID authentication still lives on the staff API and needs the network. Disbursement list, mark disbursement, and proof of delivery wait until an agent-facing PBMS or G2P Bridge API exists.

## Detailed pages

- [Agent app features](agent-app-features.md) — first-release and waiting features
- [Agent app architecture](agent-app-architecture.md) — request flow, login, Home, offline store, and SDKs
- [Agent app wireframes](agent-app-wireframes.md) — prototype screenshots
