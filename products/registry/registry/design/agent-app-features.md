---
description: Feature list of the OpenG2P agent mobile app, with first-release and waiting items.
---

# Agent app features

Feature list of the OpenG2P agent mobile app against registry-platform `1.3`. The first release is a phone or tablet client for field agents. Architecture is in [Agent app architecture](agent-app-architecture.md).

A function the agent cannot use is shown disabled, with the reason. The Agent Portal API remains the authority. Offline work uses the last permission list and the unlocked encrypted store.

## First release

These features belong in the first release. Registry calls reuse existing Agent Portal API routes after the missing agent permission checks are added.

| Feature | What the agent can do | Notes |
| --- | --- | --- |
| Login as an agent | Sign in through IAM and the Keycloak `agent` realm. A staff login fails. | Login needs the network. The app opens a system browser or Custom Tab. It does not collect the agent password in a form the app can read. After login, the app unlocks that agent's encrypted store. |
| Home | See the systems the phone is connected to, then each system's functions, with counts such as drafts waiting to be finalized. | For one registry install, the tiles are that install's registers, plus PBMS and G2P Bridge as waiting. Show unavailable, not zero, when the phone is offline or a registry call fails. |
| View forms | List intake forms and open one in the app. | Online, the list comes from `get_all_intake_forms` and the definition from `render_intake_form`. Offline, the cached definition must already be on the phone. An in-app link still requires an agent session. |
| Draft intake forms | Open, fill, continue, and save intake drafts, including offline fill after the definition has been downloaded. | Local drafts stay encrypted on the device and appear in the draft list marked unsynced. Approve and reject stay on the staff API. |
| Authorized registry records | Search and open registry records the agent is allowed to see. | Data policy filters the records. Published records are read-only. An edit is a change request. |
| Offline record sync | Sync the entire record list, one page, or one record, mainly so a change request can be created with no coverage. | Download needs the network. There is no offline sync API on `1.3`. The phone pages the existing search and open-record routes, then stores the result encrypted. |
| Change requests | Create a change request from a live or cached record, and view existing change requests. | Offline, the create payload stays encrypted until upload. On reconnect, the app re-reads the live record and holds the upload on conflict. Approve and reject stay on the staff API. |
| Program submit | Submit a beneficiary for a program as registry intake. | The registry stores the submission. Staff approve afterwards. Program submit does not call PBMS. Offline, the agent can fill and mark the form submitted locally; sync later saves and finalizes it. |
| Sync upload | Upload unsynced registrations and change requests when the phone is back online. | Local copies stay encrypted until upload succeeds. |

## Later, or waiting on an API

These features are part of the decided product list. They are not in the first working release until the named API exists.

| Feature | Current design | Why it waits |
| --- | --- | --- |
| National ID authentication | Authenticate a beneficiary so a pending change request can be created in the registry. The agent does not approve it. This is registrant authentication, not verifiable-credential issuance. | The staff registrant-auth routes are not mounted on the Agent Portal API. National ID authentication still lives on the staff API and needs the network. Keep it out of the first working release, or port those routes onto the Agent Portal API without approve or reject. Do not reuse VC issuance as this path unless that product decision is explicit. |
| Disbursement list | Show the agent's disbursement list. | PBMS documents no agency-app API. Staff PBMS reads serve the Odoo staff UI. Home can show PBMS as waiting. |
| Mark disbursement | Mark a disbursement through PBMS and G2P Bridge. | G2P Bridge `POST /create_disbursements` is a signed partner ingest API, not an agent mark-paid API. The phone must not hold a Bridge signing key. |
| Proof of delivery | Capture photo, location, signature, and timestamp on the phone, then upload evidence. | This waits on a confirmed agent-facing PBMS or G2P Bridge API. Home can show G2P Bridge as waiting. |

## Related limits

- New document attachments wait until an agent upload route is confirmed. Record reads may return document metadata and a `presigned_url`. Those URLs expire.
- Credential issue and verify already exist on the `1.3` Agent Portal API and the web agent UI. They are outside the requested first-release list. They can stay optional Home cards when those permissions and feature flags are present.
- Approve and reject of intake or change requests stay on the staff API.
