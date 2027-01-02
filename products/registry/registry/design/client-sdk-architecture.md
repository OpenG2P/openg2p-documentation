---
description: Architecture of the React Native client SDK for the OpenG2P agent app.
---

# Client SDK architecture

Architecture of the React Native client SDK for the OpenG2P agent app. The SDK carries login, secure token use, the encrypted store, sync, the G2P envelope, permission fetch, and capability discovery. It is being built for this app. It does not replace the APIs.

The agent app does not use the web section renderer. Form screens host the React Native section renderer SDK. That SDK uses this client SDK when a widget needs a host call or cached schema and data.

Top architecture: [Agent app architecture](agent-app-architecture.md)

Section renderer: [Section renderer design](section-renderer-design.md)

<figure><img src="../../../../.gitbook/assets/agent-app-sdk-architecture.png" alt="Agent app SDK architecture"><figcaption><p>Agent app SDK architecture</p></figcaption></figure>

## Role

The agent app screens call this SDK. The section renderer SDK does not log the agent in, store tokens, encrypt records, sync, or decide permissions. Those stay here, on the device store, and on the server.

The SDK wraps the client side of IAM and the Agent Portal API. A thin BFF is the working assumption for this app. It is not present in registry-platform `1.3`. The phone talks to the BFF. The BFF talks to IAM or the Agent Portal API.

The SDK must not contain secrets, signing keys, or a plugin loader. The phone never stores the `agent-portal` client secret, Certify keys, Verify keys, or Bridge partner signing keys.

## Layers

From the screens down:

1. Login
2. Secure token use
3. Encrypted offline store
4. Sync
5. G2P envelope
6. Permission fetch
7. Capability discovery

## Login

Login needs the network. The SDK starts agent login in a system browser or Custom Tab. It does not collect the agent password in a form the app can read.

1. The BFF starts IAM `POST /auth/start_authentication_transaction`.
2. IAM redirects to Keycloak realm `agent`, confidential client `agent-portal`, with PKCE.
3. IAM holds the client secret, completes the code exchange, and sets httpOnly cookies prefixed `agent-`.
4. The BFF finishes the redirect and gives the phone a session it can store.
5. The SDK loads the profile and the permission list, then unlocks that agent's encrypted store.

A staff login must fail. Confirm login, profile, and logout on the deployed IAM image. Registry-platform `1.3.0` pins `iam-core` 1.5.0. The matching agent service is `iam-agent-api`. Helm and the published Agent Portal page still say `iam-agent-portal-api`. IAM 1.5.0 serves both `get_user_profile` and `get_logged_in_user`, and `GET /auth/logout` ends the Keycloak session. The plan's `iam-service` `1.3` paths are not the contract to build against until that image is confirmed.

A public PKCE client `agent-mobile` is agency-design direction only. Shipped `1.3` login uses the confidential client.

## Secure token use

The SDK keeps the session, tokens, and wrapping key in the OS secure store. It attaches the session on each call. It clears the session on logout or expiry.

If the phone session is cookie-based and CSRF is on, a state-changing call also sends header `X-CSRF-Token`. The `1.3` UI cookie is `agent-X-CSRF-Token`. The header name is `X-CSRF-Token`. Helm sets Agent Portal API CSRF from `global.csrfEnabled`, default `true`. The API code default is `csrf_enabled: bool = False`. Read the deployed flag before building the client.

Token checks stay on the server. `AgentTokenMiddleware` accepts only an agent application token. A staff token grants nothing on the Agent Portal API.

## Encrypted offline store

After a successful agent login, the SDK unlocks an encrypted store bound to that agent. Form definitions, offline registrations, cached records, and local change requests stay ciphertext on disk. Encryption is AES-256-GCM. The wrapping key lives in the OS secure store. Plaintext exists only in memory while the agent is viewing, filling, or syncing that record. A later login by a different agent cannot open the previous agent's store.

The section renderer SDK reads decrypted schema and values in memory. It does not write plaintext to disk. This client SDK and the device store own encryption, unlock, and wipe.

Logout locks the store. Whether logout also destroys unsynced work is still a product decision. The plan's wipe-on-logout conflicts with a shared agency tablet.

## Sync

Sync is a client being built on existing `1.3` routes. There is no offline sync, bulk export, delta sync, or idempotency API.

- Forms: download `get_all_intake_forms` and `render_intake_form`. Upload a local draft with `save_intake_form_submission`. A locally submitted form, including program intake, saves and then calls `finalize_intake_form_submission`. The registry stores the program submission. Staff approve afterwards. Program submit does not call PBMS.
- Records: sync the entire list, one page, or one record. Page `search_in_a_register`, then download `get_subject_record` and `get_tab_records`. Prefer those policy-scoped reads. Also download the register metadata the section renderer SDK needs, including tab sections and section UI schema. Store `number_of_versions`, `last_updated_at`, and `last_approved_at` as the snapshot.
- Change requests: while offline, the agent opens a cached record, the section renderer SDK draws the form, and the agent creates a change request against that cached record. On reconnect, re-read the live record, hold the upload on conflict, then call `create_change_request` or `create_change_request_for_core_data`. Create has no version field and no client idempotency key.

Local copies stay encrypted until upload succeeds. The `1.3` save and create APIs do not document a client idempotency key. Persist the server id as soon as the call returns. If a retry may have succeeded, search before creating a second submission or change request.

Working assumptions until the limits are set: cache at most 500 records, page size 20, cached records expire 7 days after download.

National ID authentication still lives on the staff API and needs the network. New document attachments wait until an agent upload route is confirmed.

## G2P envelope

Business calls to the Agent Portal API are `POST` with the standard G2P envelope. The SDK sends that envelope through the BFF. It adds `X-CSRF-Token` only when the phone session is cookie-based.

The section renderer SDK asks the host for lookup data. The host maps that request onto this SDK. Widgets do not call the Agent Portal API themselves.

## Permissions

The SDK loads the agent's permission list. Home and each screen use that list to hide or disable a function. The API remains the authority. Hiding a Home tile does not close a missing check.

On `1.3` the check is incomplete. `ResolvePermissionMiddleware` is created with `allow_by_default=True`. Only credential routes declare permissions: `register:issue_credential` and `register:verify_credential`. Those are the only agent permissions in `agent-payload.json` today. Intake, register, and change-request routes use `@requires_auth` only. The proposed app adds `@require_permissions` on those routes, and later registrant-auth routes, and registers those mnemonics on the `agent-portal` application.

Permission lookup exists, and the contract is unconfirmed. The `1.3` agent UI calls staff IAM `GET /user-access/get_application_permissions_for_user?application_mnemonic=agent-portal`. IAM 1.5.0 `iam-agent-api` mounts `POST /user-access/get_permissions_for_roles`. Offline, the app can only use the last fetched list.

Data policy is a server filter. Search, subject record, tab records, summary, history, and draft search use `@data_policy`. Section reads, version reads, intake save, finalize, delete, and change-request create skip it on `1.3`. Registry `1.3` expects `AGC_` and `AGT_` roles when paired with `iam-core` 1.5.0.

## Capabilities

The SDK asks which routes and systems are mounted, so Home can show connected registers and mark PBMS and G2P Bridge as waiting.

Registry-platform `1.3` has no BFF route that lists connected systems. The existing agent UI `/api/capabilities` only reports whether VC issuance, wallet issuance, and verification routes appear in that one API's OpenAPI document. For one registry install, register tiles come from `get_all_registers` or `get_dashboard_registers`. Farmer Registry registers are Farmer and Household. Land and Livestock are Farmer sections. OpenAgriStack registries are separate installs, each with its own Agent Portal API.

Show unavailable, not zero, when the phone is offline or a registry call fails.

## What this SDK is not

The client SDK does not draw sections or widgets. The section renderer SDK does that. The client SDK does not grant access, apply data policy, or hold signing keys. Those stay on the server. The client SDK does not use the web section renderer.
