---
description: Architecture of the OpenG2P agent mobile app against registry-platform 1.3.
---

# Agent app architecture

This is the top architecture of the OpenG2P agent mobile app against registry-platform `1.3`. The app is a React Native client. An agent logs in, sees the systems the phone is connected to, fills intake forms, opens authorized registry records, and creates change requests. Form fill and change-request work can continue offline. Offline registrations, cached records, and unsynced change requests stay encrypted on the device.

Two React Native SDKs belong in this design. The section renderer SDK comprises the registry widgets. The client SDK carries login, tokens, the encrypted store, sync, and the API envelope. The agent app does not use the web section renderer.

SDK documents:

- [Section renderer design](section-renderer-design.md)
- [Client SDK architecture](client-sdk-architecture.md)

Feature list: [Agent app features](agent-app-features.md)

Prototype screens are navigation mocks. They are not APIs.

<figure><img src="../../../../.gitbook/assets/agent-app-architecture.png" alt="Agent app architecture"><figcaption><p>Agent app architecture</p></figcaption></figure>

## Legend

| Mark | Meaning |
| --- | --- |
| Solid green | Exists on registry-platform `1.3`, or on the IAM line that `1.3` pins |
| Dashed blue | Being built or proposed for this app. Not in registry-platform `1.3` |
| Dashed gray | Later. No agent-facing API on `1.3` |
| Solid arrow | Call that exists today, or a proposed call that reuses an existing route |
| Dashed arrow | Proposed or later call |

## Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "16px", "fontFamily": "Arial"}, "flowchart": {"htmlLabels": true, "curve": "linear", "nodeSpacing": 28, "rankSpacing": 40, "padding": 8}}}%%
flowchart LR
  subgraph SDKS["SDKs"]
    direction TB
    RNSDK["Section renderer SDK"]
    CLIENT["React Native client SDK"]
  end

  subgraph APP["Mobile app"]
    direction TB
    PHONE["Agent app"]
    LOGIN["Login"]
    HOME["Home"]
    RENDER["Section renderer SDK"]
    STORE["Encrypted store"]
    SYNC["Sync"]
    PHONE --> LOGIN
    PHONE --> HOME
    PHONE --> RENDER
    PHONE --> STORE
    STORE --> SYNC
    RENDER --> STORE
  end

  BFF["Thin BFF"]

  subgraph ID["Identity"]
    direction TB
    IAM["IAM agent"]
    KC["Keycloak agent"]
    IAM --> KC
  end

  subgraph REG["Registry 1.3"]
    direction TB
    API["Agent Portal API"]
    PERM["Permissions"]
    POLICY["Data policy"]
    DB["Registry"]
    API --> PERM --> POLICY --> DB
  end

  subgraph LATER["Later"]
    direction TB
    PBMS["PBMS"]
    BRIDGE["G2P Bridge"]
  end

  RNSDK -.-> PHONE
  CLIENT -.-> PHONE
  PHONE --> BFF
  SYNC --> BFF
  BFF --> IAM
  BFF --> API
  BFF -.-> PBMS
  BFF -.-> BRIDGE

  classDef exists fill:#d8f3dc,stroke:#1b4332,color:#081c15,stroke-width:2px
  classDef proposed fill:#d6eaf8,stroke:#1a5276,color:#0b2545,stroke-width:2px,stroke-dasharray: 6 4
  classDef later fill:#e9ecef,stroke:#6c757d,color:#212529,stroke-width:2px,stroke-dasharray: 6 4
  class IAM,KC,API,PERM,POLICY,DB exists
  class PHONE,LOGIN,HOME,RENDER,STORE,SYNC,BFF,RNSDK,CLIENT proposed
  class PBMS,BRIDGE later
```

The section renderer SDK comprises the registry widgets. The client SDK carries login, the encrypted store, sync, and the API envelope. Both are being built in React Native for this app.

## Purpose

The first release is a phone or tablet client for field agents. It sits beside the existing `1.3` web agent UI. That web UI is a credential task list: issue, wallet, and verify. It does not host the section renderer SDK.

The first release covers agent login, Home as connected systems then functions with counts, viewing and drafting intake forms including offline fill, authorized registry records, offline record sync, change requests, and program submit stored in the registry. National ID authentication stays as this design states it: it still lives on the staff API and needs the network. PBMS and G2P Bridge functions wait on an agent API. The full list, including what is in the first release and what waits, is in [Agent app features](agent-app-features.md).

## Parts

**Agent app.** The React Native client. Screens cover login, Home, forms, drafts, records, change requests, and sync. Form and record screens host the section renderer SDK. The screens do not hard-code field layouts.

**Section renderer SDK.** The form SDK being built for this app. It draws `section_ui_schema` as Section, then Panel, then Widget. Detail is in [Section renderer design](section-renderer-design.md).

**React Native client SDK.** The client library still to be built for this app. Screens call it for login, secure token use, the encrypted store, sync, the G2P envelope, permission fetch, and capability discovery. Detail is in [Client SDK architecture](client-sdk-architecture.md).

**Thin BFF.** Working assumption, not present in registry-platform `1.3`. Shipped `1.3` login uses confidential client `agent-portal` and sets httpOnly cookies. The phone must not hold that client secret. The BFF finishes the IAM redirect and gives the phone a session it can store. A public PKCE client `agent-mobile` is agency-design direction only.

**IAM agent and Keycloak.** Agents are a separate audience. Keycloak realm `agent`, confidential client `agent-portal`. Registry-platform `1.3.0` pins `iam-core` 1.5.0. The matching agent service is `iam-agent-api`. Helm and the published Agent Portal page still say `iam-agent-portal-api`. Confirm the deployed image before building a client. The plan's `iam-service` `1.3` paths are not the contract to build against until that image is confirmed.

**Agent Portal API and registry.** One registry install has one Agent Portal API and one registry database. Business calls are `POST` with the standard G2P envelope. `AgentTokenMiddleware` accepts only an agent application token. A staff token grants nothing here. Published records are read-only on this API. An edit is a change request. Approve and reject stay on the staff API.

**Encrypted store.** After a successful agent login, the app unlocks a store bound to that agent. Form definitions, offline registrations, cached records, and local change requests are ciphertext on disk. The wrapping key lives in the OS secure store. The client SDK owns unlock, encryption, and wipe. See [Client SDK architecture](client-sdk-architecture.md).

**Later systems.** PBMS and G2P Bridge have no agent-facing API on this design. Home can show them as waiting.

## What exists and what is being built

| Piece | Status |
| --- | --- |
| Agent Portal API, registry, Keycloak `agent` realm | Exists on registry-platform `1.3` |
| IAM 1.5.0 `iam-agent-api` | Exists as the IAM line `1.3` pins. Confirm the deployed image |
| `1.3` agent UI | Exists. Credential tasks only. The mobile app does not use it for sections |
| Agent permission checks on intake, register, and change-request routes | Missing on `1.3`. Those routes use `@requires_auth` only |
| Data policy on every record read | Partial on `1.3` |
| Thin BFF | Proposed. Not in registry-platform `1.3` |
| React Native agent app | Being built |
| React Native section renderer SDK, comprising the registry widgets | Being built |
| React Native client SDK | Being built |
| Encrypted offline store and sync client | Being built. No offline sync API on `1.3` |
| PBMS and G2P Bridge agent functions | Later. No agent API on `1.3` |

Evaluation corrections that this architecture follows:

- Home is connected systems first, then functions with counts. The plan's function-card Home is not the Home used here.
- IAM follows registry `1.3` and IAM 1.5.0, not the plan's `iam-service` `1.3` reading.
- Farmer Registry registers are Farmer and Household. Land and Livestock are Farmer sections. OpenAgriStack registries are separate installs.
- Prototype form screens use a fixed mock field list. The real app hosts the section renderer SDK against the intake definition.

## How a request flows

A live call starts on the phone and ends in the registry. The API is the authority. Hiding a Home tile does not close a missing check.

1. The agent opens a screen. The app checks the last permission list and whether the route is mounted. Offline, it can only use that last list and the unlocked store.
2. The React Native client SDK attaches the stored session and sends the G2P envelope. If the phone session is cookie-based and CSRF is on, a state-changing call also sends header `X-CSRF-Token`. The `1.3` UI cookie is `agent-X-CSRF-Token`.
3. The thin BFF forwards the call with the agent session. The phone talks to the BFF. The BFF talks to IAM or the Agent Portal API.
4. `AgentTokenMiddleware` accepts only an agent application token.
5. Permission middleware should refuse a call the agent is not allowed to make. On `1.3` that check is incomplete: `ResolvePermissionMiddleware` is created with `allow_by_default=True`, and only credential routes declare permissions, `register:issue_credential` and `register:verify_credential`. Those are the only agent permissions in `agent-payload.json` today. The proposed app adds `@require_permissions` on agent intake, register, change-request, and later registrant-auth routes, and registers those mnemonics on the `agent-portal` application.
6. Data policy filters records the agent may see. On `1.3` this is partial. Search, subject record, tab records, summary, history, and draft search use `@data_policy`. Section reads, version reads, intake save, finalize, delete, and change-request create skip it. Registry `1.3` expects `AGC_` and `AGT_` roles when paired with `iam-core` 1.5.0. Confirm the deployed image before treating authorized records as enforced. `agency_id` is stored on the request and unused by routes.
7. The registry returns the payload. The app shows it, or the section renderer SDK draws the section. A write does not patch a published record. Intake save writes a submission. A record edit creates a change request.

Permission lookup exists, and the contract is unconfirmed. The `1.3` agent UI calls staff IAM `GET /user-access/get_application_permissions_for_user?application_mnemonic=agent-portal`. IAM 1.5.0 `iam-agent-api` mounts `POST /user-access/get_permissions_for_roles`.

Client SDK detail for session attach, envelope, permissions, and capabilities is in [Client SDK architecture](client-sdk-architecture.md).

## Login

Login needs the network. The app opens a system browser or Custom Tab. It does not collect the agent password in a form the app can read.

1. The BFF starts IAM `POST /auth/start_authentication_transaction`.
2. IAM redirects to Keycloak realm `agent`, confidential client `agent-portal`, with PKCE.
3. IAM holds the client secret, completes the code exchange, and sets httpOnly cookies prefixed `agent-`.
4. The BFF finishes the redirect and gives the phone a session it can store.
5. The app loads the profile and the permission list, then unlocks that agent's encrypted store.

A staff login must fail. The phone never stores the `agent-portal` client secret. Confirm login, profile, and logout on the deployed IAM image. IAM 1.5.0 serves both `get_user_profile` and `get_logged_in_user`, and `GET /auth/logout` ends the Keycloak session.

The client SDK login and token layers are in [Client SDK architecture](client-sdk-architecture.md).

## How a form flows

Register and intake screens are schema-driven. The backend returns a UI schema per section. The section renderer SDK turns that schema into a form. The host loads the schema and the data. The widgets ask the host when they need lookup data.

On the phone:

1. The screen loads the section schema and the section data from the Agent Portal API, or from the encrypted store after an earlier download.
2. The screen hosts the section renderer SDK with that schema and data.
3. The SDK walks Section, Panel, and Widget, and returns section changes to the host.
4. When a widget needs lookup data, the SDK asks the host. The client SDK makes the authenticated call.
5. Save writes through the client SDK: an intake draft to the encrypted store or to the intake save route, a record edit as a local or uploaded change request.

The section renderer SDK does not grant access, and it does not encrypt the offline store. Those stay on the API, the client SDK, and the device store.

The walk, widget registry, form state, validation, conditions, and host contract are in [Section renderer design](section-renderer-design.md).

## Home

Home lists the systems the app is connected to, then opens each system's functions. Icons can show counts such as drafts waiting to be finalized.

For one registry install, the tiles are that install's registers, plus PBMS and G2P Bridge as waiting. Farmer Registry registers are Farmer and Household. Land and Livestock are Farmer sections, not peer registries. OpenAgriStack Farmer, Crop Sown, Livestock, and Agents registries are separate installs, each with its own Agent Portal API. Prototype tiles that list Farmer, Crop, Livestock, Land, and Agents as one connected register list are mock labels, not the `1.3` model.

Count sources, when online:

- Registers: `get_all_registers` or `get_dashboard_registers`
- Forms: `get_all_intake_forms` per `register_id`
- Drafts: a data-policy draft search or summary, plus local unsynced drafts from the unlocked store
- Records: `get_register_summary_data`, only when the agent has record access

Show unavailable, not zero, when the phone is offline or a registry call fails. Do not use mock catalogue lengths. Registry-platform `1.3` has no BFF route that lists connected systems. The existing agent UI `/api/capabilities` only reports whether VC routes appear in that one API's OpenAPI document.

A function the agent cannot use is shown disabled, with the reason, matching the current agent portal. Each function screen repeats the check. The API remains the authority.

Capability discovery on the phone is in [Client SDK architecture](client-sdk-architecture.md).

## Offline store and sync

After a successful agent login, the app unlocks an encrypted store bound to that agent. Form definitions, offline registrations, cached records, and local change requests stay ciphertext on disk. Encryption is AES-256-GCM. The wrapping key lives in the OS secure store. Plaintext exists only in memory while the agent is viewing, filling, or syncing that record. A later login by a different agent cannot open the previous agent's store.

The section renderer SDK reads decrypted schema and values in memory. It does not write plaintext to disk.

Sync is a client being built on existing `1.3` routes. There is no offline sync, bulk export, delta sync, or idempotency API. Forms, records, and change requests download and upload through those existing routes. Local copies stay encrypted until upload succeeds.

National ID authentication still lives on the staff API and needs the network. Disbursement and proof of delivery stay off the phone until an agent-scoped API exists. New document attachments wait until an agent upload route is confirmed. Record reads may return document metadata and a `presigned_url`. Those URLs expire.

Working assumptions until the limits are set: cache at most 500 records, page size 20, cached records expire 7 days after download. Logout locks the store. Whether logout also destroys unsynced work is still a product decision; the plan's wipe-on-logout conflicts with a shared agency tablet.

Download, upload, conflict, and encryption detail is in [Client SDK architecture](client-sdk-architecture.md).

## SDKs

Two SDKs belong in this design. Both are being built for this app. The agent app does not use the web section renderer.

<figure><img src="../../../../.gitbook/assets/agent-app-sdk-architecture.png" alt="Agent app SDK architecture"><figcaption><p>Agent app SDK architecture</p></figcaption></figure>

### Section renderer SDK

The React Native section renderer SDK is the form SDK. Agent app screens host it. It comprises the registry widgets and the renderer stack that draws them from `section_ui_schema`. It returns section changes to the host. It does not log the agent in, fetch permissions, encrypt the offline store, or sync records.

Read [Section renderer design](section-renderer-design.md).

### Client SDK

The React Native client SDK is the client library under the screens. It carries login, secure token use, the encrypted store, sync, the G2P envelope, permission fetch, and capability discovery. It does not replace the APIs. It must not contain secrets, signing keys, or a plugin loader.

Read [Client SDK architecture](client-sdk-architecture.md).

## Later systems

PBMS documents no agency-app API. Staff PBMS reads serve the Odoo staff UI. G2P Bridge `POST /create_disbursements` is a signed partner ingest API. The agency allocator assigns agencies. Neither is an agent mark-paid or evidence-upload API. The phone must not hold a Bridge signing key. Home can show PBMS and G2P Bridge as waiting. Disbursement list, mark disbursement, and proof of delivery wait on a confirmed agency API.
