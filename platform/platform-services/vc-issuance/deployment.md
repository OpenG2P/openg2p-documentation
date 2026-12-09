---
description: >-
  Deploying VC issuance and verification with Helm — the charts, their
  parameters, the jobs they run, and how to test the result.
---

# Deployment

Everything here is installed with **Helm** (directly, or through **Rancher**, which reads the same
charts' `questions.yaml`). There is no manual install path.

**Assumption: Commons Base and Commons Services are already installed.** Commons Base (`commons`)
brings PostgreSQL and Keycloak. Commons Services (`commons-services`) brings IAM, eSignet and the mock
identity system, and it is also where Inji Certify and Inji Verify come from — they are subcharts of
it, not separate installs.

---

# Part A — Concepts

Read once; skip to Part B to deploy. Full detail lives in
[Phase 1 — Paper Credential](phase-1-paper-credential.md) and
[Signatures, Keys and the QR](signatures-keys-and-the-qr.md).

**Who does what.** The **Agent Portal API** (Registry Platform) resolves the record and *pushes* the
claims to **Inji Certify**, which signs the credential and returns it; the API renders the PDF. Certify
never reads the registry. **Inji Verify**'s `verify-service` checks a presented QR. The UI never talks
to Certify or verify-service.

**Two authentications, not one.** The **agent** logs in against Keycloak's `agent` realm; the
**beneficiary** authenticates against **eSignet** to authorise each issuance. Agents are distinct from
registry *staff* — separate realm, separate API, separate portal.

**Two signing keys, stored differently.** This is the one concept that changes what you must back up:

| Signs | Key alias | Private key lives in |
|---|---|---|
| the JSON-LD credential (Ed25519) | `CERTIFY_VC_SIGN_ED25519` | **PostgreSQL** `certify.key_store`, encrypted |
| the printed claim-169 QR (ES256) | `CERTIFY_VC_SIGN_EC_R1` | **the `.p12` keystore** |

The master key that decrypts the database row is itself inside the `.p12`. So `.p12` + the Certify
database + the keystore password are **one backup set** — restoring one without the other loses the
issuer identity, and every credential already issued becomes unverifiable.

**Where verifiers get the public key.** `https://<certify-host>/.well-known/jwks.json` carries **all**
keys including the ES256 QR key; `/.well-known/did.json` carries the **Ed25519 key only**. Paper
verification uses the QR, so **the JWKS is the trust anchor** — both paths exist only because the
Certify chart rewrites them.

**One Certify per environment.** It is a generic signing service; every module (Registry, PBMS, …)
pushes to the same instance and selects its own `credential_configuration_id`. Credential *types* are
owned by the consuming module, not by Certify.

---

# Part B — Deployment

## 1. Charts required

| Chart | Where it comes from | Purpose |
|---|---|---|
| `openg2p-inji-certify` | subchart of **commons-services** (`openg2p-inji-certify.enabled`, default on) | Issues and signs credentials |
| `openg2p-inji-verify` | subchart of **commons-services** (`openg2p-inji-verify.enabled`, default on) | `verify-service` — checks a presented QR |
| `openg2p-registry` | the **registry** chart (Farmer Registry, NSR, …) | Agent Portal API + UI, the VC definitions, and the registration jobs |

So there are only **two installs**: commons-services (which brings Certify and Verify together), and
the registry. Both charts are published from the `verifiable-credentials` repo and share one version
line, so they always pin to the same `0.0.0-develop.N`.

## 2. Versions

Chart and image versions for every component are published in the OpenG2P catalogue:

**https://openg2p.github.io/versions/index.html**

Pin explicitly. Do not install from a floating tag.

## 3. Install parameters

Only the values that matter for VC issuance and verification are listed. Everything else keeps its
chart default. **Rancher field** names the field on the chart's Rancher form; **—** means the value
has no field and is set in YAML (**Edit YAML** in Rancher, or `--set` with Helm).

### 3.1 Commons Services: the Rancher form

| Group | Rancher field | Value | Default |
|---|---|---|---|
| eSignet | **Install eSignet?** | `esignet.enabled` | on |
| eSignet | **Install Mock Identity System?** | `mock-identity-system.enabled` | on |
| Verifiable Credentials | **Install Inji Certify?** | `openg2p-inji-certify.enabled` | on |
| Verifiable Credentials | **Certify Hostname** | `global.certifyHostname` | `certify.<Base Domain>` |
| Verifiable Credentials | **Issuing Authority Name** | `openg2p-inji-certify.certify.appConfig.issuerDisplay[0].name` | `OpenG2P` |
| Verifiable Credentials | **Install Inji Verify?** | `openg2p-inji-verify.enabled` | on |
| Agent Portal | **Agent Portal Hostname** | `global.agentPortalHostname` | `agent-portal.<Base Domain>` |

eSignet is the national-ID login a beneficiary authenticates with before a credential is issued.
The mock identity system stands in for the national ID system, for testing: eSignet checks the
beneficiary against it, so a test beneficiary can authenticate only if their national ID (the
record's `foundational_id`) is one of its identities. Its seed Job loads the sample people from
Master Data, the same people the registries' sample data is built from. Turn it off when eSignet is
connected to the real national ID system.

### 3.2 Inji Certify (via commons-services)

Through Commons Services, the Certify chart's own values sit under `openg2p-inji-certify.`.

| Parameter | Rancher field | Description | Default |
|---|---|---|---|
| `global.baseDomain` | **Base Domain** | Domain every hostname derives from | `<namespace>.openg2p.org` |
| `global.certifyHostname` | **Certify Hostname** | Public host. The issuer DID and the audience Certify accepts derive from it | `certify.<baseDomain>` |
| `openg2p-inji-certify.global.vcIssuerDid` | — | **Issuer identity** stamped on every credential | `did:web:<certifyHostname>` |
| `openg2p-inji-certify.certify.appConfig.issuerDisplay` | **Issuing Authority Name** (the first entry's `name`) | Human-readable issuing authority, shown by wallets and verifiers as "issued by". **Certify will not start without it** | `OpenG2P` (locale `en`) |
| `openg2p-inji-certify.certify.appConfig.vcExpiryDuration` | — | How long the JSON-LD credential is valid (its `validUntil`, ISO-8601). One value for every credential type. The printed claim-169 QR has its own expiry, 180 days, set by Certify | `P730D` |
| `global.postgresqlHost` | **PostgreSQL Host** | Cluster PostgreSQL | `commons-postgresql` |
| `openg2p-inji-certify.global.certifyDB` / `certifyDBUser` | — | Dedicated database and role | `inji_certify` / `inji_certify_user` |
| `openg2p-inji-certify.certify.p12.enabled` | — | Generate the keystore on first boot | `true` |
| `openg2p-inji-certify.certify.p12.persistence.enabled` | — | Keep the keystore on a PVC (`helm.sh/resource-policy: keep`) | `true` |
| `openg2p-inji-certify.certify.p12.existingSecret` | — | Restore a backed-up keystore instead; takes precedence over the PVC | `""` |
| `openg2p-inji-certify.certify.p12.backupToSecret.enabled` | — | Copy the keystore into a Secret so namespace backups capture it | `true` |

{% hint style="warning" %}
The registry's `global.vcIssuer.did` must equal Certify's `vcIssuerDid`. Both default to
`did:web:<certifyHostname>`, so they agree when both installs use the same Certify Hostname. If they
differ, credentials are signed under an issuer nobody can resolve. If `global.vcIssuer.did` is blank
while issuance is on, the registry install fails rather than registering credentials with no issuer.
{% endhint %}

### 3.3 Inji Verify (via commons-services)

| Parameter | Description | Default |
|---|---|---|
| `openg2p-inji-verify.enabled` | Deploy `verify-service` | `true` |
| `global.verifyHostname` | Public host | `verify.<baseDomain>` |
| `openg2p-inji-verify.verifyService.stateless` | Use the image's bundled in-memory database | `true` |
| `openg2p-inji-verify.verifyService.contextPath` | Base path | `/v1/verify` |
| `openg2p-inji-verify.verifyService.database.*` | External PostgreSQL — **only** required when `stateless: false` | — |

Only **Install Inji Verify?** is on the Rancher form. Nothing else needs configuring: the issuer's
public key is **not** a parameter. `verify-service` resolves it at verification time from the
credential's `kid` and the issuer it names.

### 3.4 Registry (any manifestation)

These are the parameters in **any** registry chart that this feature depends on — the same set for
Farmer Registry, NSR or a customer registry, because they all build on the Registry Platform. The
Rancher fields are in the form's **VC Issuance** group.

In a domain registry's chart, such as the Farmer Registry's, each key below is prefixed with
`registry.` (for example `registry.agentPortalApi.enabled`); `global.*` keys keep their names. The
**Default** column gives the platform chart's default and, where it differs, the Farmer Registry's
(FR).

| Parameter | Rancher field | Description | Default |
|---|---|---|---|
| `agentPortalApi.enabled` | **Verifiable Credentials (Agent Portal)** | Deploy the Agent Portal API and its route | `false` (FR: `true`) |
| `agentPortalUi.enabled` | **Agent Portal UI** | Deploy the Agent Portal UI and its route | `false` (FR: `true`) |
| `agentPortalApi.vcIssuance.enabled` | **Enable VC Issuance** | Mount the **issuance** endpoints (paper), and run the bootstrap and register Jobs | `false` (FR: `true`) |
| `agentPortalApi.walletIssuance.enabled` | — | Mount the **wallet offer** endpoint ([Wallet Handover](wallet-handover.md)). Independent of paper — either, both or neither. Requires `vcIssuance.enabled` | `false` (FR: `true`) |
| `agentPortalApi.walletIssuance.offerExpiresInSeconds` | — | How long a credential offer stays redeemable | `300` |
| `agentPortalApi.vcVerification.enabled` | — | Mount the **verification** endpoint (the **Verify Verifiable Credentials** card) | `false` (FR: `true`) |
| `agentPortalApi.vcVerification.serviceUrl` | — | In-cluster verify-service | `http://commons-services-inji-verify-service/v1/verify` |
| `agentPortalApi.vcIssuance.registerId` | **Register ID** | Register credentials are issued from | `""` (FR: the Farmer register) |
| `agentPortalApi.vcIssuance.authWindowSeconds` | **Authentication Window (seconds)** | How long a beneficiary authentication stays valid for issuance | `300` |
| `agentPortalApi.vcIssuance.authProviderId` | **eSignet Provider ID** | The register's eSignet provider row: the bootstrap Job creates it under this id and the API reads it | `esignet-<release>` |
| `agentPortalApi.vcIssuance.registerEnabled` | — | Register the credential definitions with Certify on install and upgrade (the `agent-vc-register` Job) | `true` |
| `agentPortalApi.vcIssuance.bootstrap.enabled` | **Set Up Beneficiary Login Automatically** | Run the `registrant-auth-bootstrap` Job (section 4) | `true` |
| `agentPortalApi.vcIssuance.bootstrap.esignet.hostname` | **eSignet Hostname** | Public host of eSignet; its endpoints and issuer derive from it | `esignet.<baseDomain>` |
| `agentPortalApi.vcIssuance.bootstrap.esignet.acrValues` | **Beneficiary Authentication Factor** | `mosip:idp:acr:generated-code` (OTP) or `mosip:idp:acr:biometrics` (fingerprint or iris) | `mosip:idp:acr:generated-code` |
| `agentPortalApi.vcDefinitions[]` | — | The credential types this registry issues — view, claim columns, Certify config, SVG, `qr_data_label` | `[]` (FR: `OpenG2PFarmerCredential`) |
| `agentPortalApi.svgConfigMap` | — | ConfigMap holding the SVG card designs, mounted at `/app/pdf-templates` | `""` (FR: `<release>-vc-card-templates`) |
| `agentPortalApi.pdf.title` | — | Title printed on the card | `Beneficiary Credential` (FR: `Farmer Registry Credential`) |
| `agentPortalApi.pdf.issuerName` | **PDF Issuer Name** | Issuing authority printed on the card | `OpenG2P` (FR: `Department of Agriculture`) |
| `global.certifyBaseUrl` | — | In-cluster Certify | `http://commons-services-inji-certify/v1/certify` |
| `global.certifyHostname` | **Certify Hostname** | Public host of Certify; must equal the Commons Services value | `certify.<baseDomain>` |
| `global.certifyAudience` | **Certify Proof Audience** | Audience of the proof JWT: Certify's issuer identifier, the bare `https://<certifyHostname>` — not the credential endpoint | `https://<certifyHostname>` |
| `global.vcIssuer.did` | **Issuer DID** | **Must equal** Certify's `vcIssuerDid` | `did:web:<certifyHostname>` |
| `global.agentPortalHostname` | **Agent Portal Hostname** | Public host of the Agent Portal UI | `<release>-agent.<baseDomain>` |
| `global.agentIamPublicUrl` | — | Public URL of the agent login (`iam-agent-portal-api`) | `https://agent-iam.<baseDomain>` |
| `global.agentKeycloakRealm` | **Agent Keycloak Realm** | Realm agents log in to | `agent` |
| `global.agentKeycloakClientId` | — | Must equal IAM's `IAM_AGENT_KEYCLOAK_CLIENT_ID` | `agent-portal` |
| `global.agentUserPassword` | — | Password of the demo `agent` user | `agent` |

{% hint style="danger" %}
**Set Agent Portal Hostname (`global.agentPortalHostname`) to the same value on the commons-services
install** (its **Agent Portal** group). The registry derives it from its own release name
(`fr-agent.<baseDomain>`); commons-services defaults to `agent-portal.<baseDomain>` and cannot know
the registry's release name. A mismatch **breaks sign-out only** — login keeps working — so it
surfaces long after install.
{% endhint %}

With `agentPortalApi.enabled` and `agentPortalUi.enabled` off, the chart renders exactly what it did
before the capability existed. The only always-present addition is the issuance event-log table, created by an additive
migration; it stays empty and is referenced by nothing.

### 3.5 Keys — what you must decide

There is one decision: **how the Certify keystore is held.**

* **New environment** — take the defaults. Keymanager generates the keypairs on first boot onto a PVC
  marked `resource-policy: keep`, and `p12.backupToSecret` copies it into a Secret.
* **Redeploying an existing issuer** — set `openg2p-inji-certify.certify.p12.existingSecret` to the
  backed-up keystore **and** restore the matching Certify database. Both, from the same moment.

Nothing else about keys is configured: the DID is derived from the hostname, and verifiers fetch
public keys from the JWKS endpoint.

### 3.6 Hostnames

With the defaults:

| Host | Serves |
|---|---|
| `<release>-agent.<baseDomain>` | The Agent Portal UI |
| `<release>-agent-api.<baseDomain>` | The Agent Portal API |
| `agent-iam.<baseDomain>` | The agent login (`iam-agent-portal-api`) |
| `esignet.<baseDomain>` | eSignet, where the beneficiary authenticates |
| `<release>-staff-api.<baseDomain>` | The eSignet callback, `https://<release>-staff-api.<baseDomain>/registrant-auth/callback` |
| `certify.<baseDomain>` | Inji Certify (`/v1/certify`, `/.well-known/did.json`, `/.well-known/jwks.json`, and for wallets `/.well-known/openid-credential-issuer`, `/.well-known/oauth-authorization-server`) |
| `verify.<baseDomain>` | Inji Verify's `verify-service` (`/v1/verify`) |

## 4. Jobs that run on the cluster

| Job | Chart | When | What it does |
|---|---|---|---|
| `commons-services-certify-pg-init-inji-certify` | commons (Certify) | with the release | Creates the Certify database and role on the cluster PostgreSQL |
| Commons Services' `keycloak-init` | commons | with the release | Creates the `agent` realm and its theme, the `agent-portal` client and its two roles, `register:issue_credential` and `register:verify_credential` |
| `<release>-keycloak-init-…` | registry | with the release | Adds the demo `agent` user to the `agent` realm, with both roles. Its password is `global.agentUserPassword` |
| `<release>-<chart>-iam-register-<revision>` | registry | post-install/upgrade, w=5; in the Farmer Registry's chart a regular Job (`iamRegister.runAsHook: false`) | Publishes two IAM applications with their permissions and roles: the registry's own, and, with the Agent Portal on, `agent-portal` with `register:issue_credential` and `register:verify_credential` |
| `<release>-db-seed` | registry | post-install/upgrade, w=10 | Registry schema and seed data; must precede everything that references a register |
| `<release>-registrant-auth-bootstrap` | registry | post-install/upgrade, w=15 | Creates the **eSignet OIDC client** (its redirect URI is the staff API's callback), the register's provider row and the client keypair, and sets `requires_registrant_authentication` on the register. Reuses the key from its Secret rather than rotating it |
| `<release>-agent-vc-register` | registry | post-install/upgrade, w=16 | Registers each `vcDefinitions[].certifyConfig` with Certify (`credential_config`), adding the issuer from `global.vcIssuer` to each. Certify can only issue a type it already knows |
| `<release>-sanity` | registry | post-install/upgrade, w=25 | Smoke and contract checks; fails the install if the wiring is broken |

Certify's schema is not created by a Job. The **`certify-db-init` init container** in the Certify
Deployment applies it, from the ConfigMap `commons-services-certify-db-init-sql`, before Certify
starts: keymanager tables and key policies, and only when they are absent. It seeds **no**
`credential_config` — modules register those.

Weights matter: the bootstrap runs **after** `db-seed` because it sets a flag on the register, which
must exist by then. `iam-register` runs **before** `db-seed`, because the seed calls the staff API and
those calls are authorised through IAM. `sanity` runs last.

Jobs with `hook-delete-policy: hook-succeeded` remove themselves on success, so a completed
`registrant-auth-bootstrap` or `agent-vc-register` will **not** appear in `kubectl get jobs`. Use
`helm get hooks <release>` to see them.

## 5. Testing the deployment

**Automatic.** The registry's `sanity` Job (**Run Sanity Tests**, on by default) runs as an install
hook and fails the install if the wiring is wrong — `/ping`, OpenAPI, the issuance routes present
only when enabled, protected endpoints rejecting anonymous calls. No data is created.

**Opt-in e2e (registry platform only).** With `sanity.runE2e` the suite also issues a credential
and, when wallet issuance is on, plays the wallet's side against Certify. It needs
`sanity.agentPassword` and an agent user named by `sanity.agentUsername` (default `sanity-agent`) in
the `agent` realm, which no chart creates; without them these tests skip. It marks the beneficiary
as authenticated in the database rather than walking the eSignet login, and it leaves test data
behind, so **keep it off in production**. The Agri Stack registries (Farmer, Crop Sown, Agents,
Livestock) do not use it.

**Manual, in order — each step proves the one before it:**

1. **Certify is up and knows its types**

   ```bash
   curl -s https://<certify-host>/v1/certify/.well-known/openid-credential-issuer | jq '.credential_configurations_supported | keys'
   ```
   Empty means `agent-vc-register` did not run.

2. **Both public keys are published** — the QR cannot be verified without the P-256 key

   ```bash
   curl -s https://<certify-host>/.well-known/jwks.json | jq '.keys[] | {kid, crv}'
   ```
   Expect an `Ed25519` entry **and** a `P-256` entry. A 404 here means the chart's well-known rewrite
   is missing.

3. **verify-service answers**

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -X POST https://<verify-host>/v1/verify/vc-verification \
     -H 'Content-Type: application/vc+cwt' --data 'aa'
   ```

4. **Issue a credential** from the Agent Portal and print it. The beneficiary must be able to
   authenticate at eSignet: with the mock identity system, their national ID must be one of its
   identities (section 3.1).

5. **Verify it** — upload the PDF or a photo on the portal's **Verify Verifiable Credentials** card. Expect `SUCCESS` and
   the credential's contents.

6. **Wallet download** (only if `walletIssuance.enabled`) — scan the offer with a wallet app, or let
   the opt-in e2e play the wallet. See
   [Wallet Handover](wallet-handover.md#testing-without-a-wallet-app).

7. **Prove verification is real** — flip one character in the QR payload and confirm the verdict
   becomes `INVALID`. A verifier that accepts everything is worse than none.

---

# Part C — Troubleshooting

## Beneficiary authentication fails

**eSignet must release `individual_id`.** Its discovery document advertises
`subject_types_supported: ["pairwise"]`, so `sub` is a per-client pseudonym, never the national ID. The
adapter falls back to `sub` when `individual_id` is absent, and the binding check then compares a
pseudonym against `foundational_id` and fails every time. Request it explicitly via the provider's
`extra_authorize_params.claims.userinfo.individual_id`.

**The registrant-auth session store must be shared.** The eSignet transaction is created when
authentication *starts* (agent portal) and read back at the *callback* (staff API) — two services, each
with several workers. With the default in-process store the callback has never seen the state. Point
`registry_core_registrant_auth_session_store_backend=redis` and `registry_core_registrant_auth_redis_url`
at one Redis for both; the registry chart does this by default.

## The eSignet client key — why a reinstall must not rotate it

The registry authenticates to eSignet with **`private_key_jwt`**: every token
exchange is signed with a private key whose public half eSignet holds in
`esignet.client_detail`. The `registrant-auth-bootstrap` Job creates both halves
on install.

**The key must survive a reinstall.** It originally lived only in
`g2p_registrant_authentication_providers.client_private_key`, and the registry
schema is rebuilt by a reinstall — so the row disappeared, the Job saw no key,
and minted a new one. That rotates a live credential as a side effect of
reinstalling, and the failure it produces is deeply unhelpful:

```
eSignet: Failed to verify client assertion
         BadJWSException: Signed JWT rejected: Invalid signature
returned to the portal as: invalid_assertion
```

Nothing in that says a key moved. Both databases look *consistent* afterwards,
because the Job updates eSignet's `client_detail` with the new public half too —
so comparing the two moduli shows a match while authentication still fails.

The chart therefore also keeps the keypair in a Secret
(`agentPortalApi.vcIssuance.bootstrap.persistKeyToSecret`, on by default, named
`<release>-registrant-auth-client-key`). The Job restores from it when present
and generates only when it is absent. The Secret is deliberately **not** owned by
the release, so `helm uninstall` leaves it and the key survives an
uninstall/reinstall cycle.

To rotate deliberately: delete that Secret, reinstall, **then clear eSignet's
client cache** (see below).

{% hint style="danger" %}
**eSignet caches the client in REDIS, not in memory. Restarting eSignet does not
clear it.**

The cached entry is `clientdetails::<client_id>` in the Redis that
`spring_redis_host` points at (`commons-redis-auth` in a standard OpenG2P
install). It holds the client's **public key** as it was when first read.

So after any key rotation, eSignet keeps verifying against the *old* public key
while the registry signs with the new private key — and every authentication
fails with `invalid_assertion` until the cache entry is deleted or expires.
Restarting the eSignet pod achieves nothing, because the cache outlives it.

```bash
kubectl -n <ns> exec <redis-pod> -- \
  sh -c 'REDISCLI_AUTH=<pw> redis-cli DEL "clientdetails::<client_id>"'
```

This is why a reinstall that rotates the key breaks authentication in a way that
looks like a misconfiguration: both databases agree, the assertion is correctly
signed, and eSignet still rejects it.
{% endhint %}

### Diagnosing `invalid_assertion`

The portal reports:

```
Authentication Failed — invalid_assertion: invalid_assertion
```

and eSignet logs `BadJWSException: Signed JWT rejected: Invalid signature` from
`TokenServiceImpl.verifyClientAssertionToken`.

Work through it in this order — the first two are cheap and settle most cases:

**1. Are the two halves of the keypair actually a pair?** Read the private key
from `g2p_registrant_authentication_providers.client_private_key`, derive its
public modulus, and compare with `esignet.client_detail.public_key`.`n`. If they
differ, the registry and eSignet were written at different times.

**2. Is eSignet's Redis cache stale?** Fetch `clientdetails::<client_id>` and
check whether the CURRENT modulus appears in it. If it does not, that is the
fault — delete the key. **This is the common case after any reinstall.**

**3. Is the assertion itself well-formed?** Capture what the registry actually
sends (point `token_endpoint` at a logging proxy) and verify its signature
locally against the stored private key.

{% hint style="warning" %}
**Do not test an assertion with a dummy `code`.** eSignet validates the
transaction *before* the client assertion, so an invalid code returns
`invalid_transaction` having never looked at the assertion. Reading that as "the
assertion was accepted" is wrong and will send you down a blind alley — only a
real authorization code exercises assertion verification.
{% endhint %}

## Sign-out returns a 404

`global.agentPortalHostname` on commons-services does not match the registry's agent UI host. See
[Agent Portal → Signing out](../../../products/registry/registry/features/agent-portal.md).

## Uninstalling

`helm uninstall` does **not** remove the Certify database and role (created by `postgres-init`, not
owned by the release) or the keystore PVC (`helm.sh/resource-policy: keep`). That is deliberate — both
are the issuer identity. Remove them by hand only when you intend to retire the issuer, and understand
that every credential it signed becomes unverifiable.
