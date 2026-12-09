---
description: >-
  What an issuance actually produces — two signed documents, two keys, one QR —
  which component builds each part, which signature a verifier checks, and what
  has to be true before anyone can verify anyt
---

# Signatures, Keys and the QR

The single most confusing thing about this design is that **one issuance produces two separately signed documents**, not one document shown two ways. Almost every question that follows — why two keys, which one a verifier checks, why the QR needs its own signature — falls out of that one fact.

## What an issuance produces

In order, inside Inji Certify:

1. It renders the **compact claim-169 payload** from the credential's `qrSettings` — a small CBOR map of identity attributes.
2. It **signs that payload** as a `COSE_Sign1` / CWT, and compacts it to a Base45 string (the `NCF…` text).
3. It embeds that string in the credential at `credentialSubject.claim169.qrCode`.
4. It **signs the whole credential** with a Linked-Data `Ed25519Signature2020` proof.

So the QR's signature sits **inside** the bytes the credential's signature covers. That ordering is the crux: the QR is later torn out and travels alone — printed on paper, or shown on a wallet screen — detached from the JSON that carried it. A signature only covers the exact bytes it was made over, so the credential's proof says nothing about a QR presented on its own. Hence two.

## Who builds what

| Stage                              | Component                            | Detail                                      |
| ---------------------------------- | ------------------------------------ | ------------------------------------------- |
| Render `qrSettings` templates      | **Certify**                          | `VelocityTemplatingEngineImpl.formatQRData` |
| Map names → claim-169 integer keys | **Certify**, via MOSIP **pixelpass** | `Full Name`→4, `Gender`→9, `MALE`→1         |
| Sign as COSE/CWT                   | **Certify**                          | `CoseSignatureService.cwtSign`              |
| Compact-encode                     | **Certify**, via pixelpass           | CBOR → hex → zlib → **Base45**              |
| Sign the credential                | **Certify**                          | `Ed25519Signature2020`                      |
| Draw the QR image                  | **Agent Portal API**                 | Python `qrcode`: string → PNG → PDF         |

To issue, the Agent Portal API builds **no** CBOR, COSE, CWT or Base45. It reads the finished string out of the credential and turns it into pixels. (For verification it does decode the CWT, with `cbor2` in `services/cwt_claims.py`, only to show the claims once `verify-service` has accepted the signature.) Which is why changing what the QR contains means editing Certify's `credential_config` — never the Python.

The one encoding the Agent Portal API does perform is the **fallback**: when `claim169.qrCode` is absent it gzips the entire credential and base64url-encodes it (the `H4sIA…` form). That is verifiable in principle but roughly four times the size and not a shape claim-169 verifiers recognise, so it means the `qrSettings` are missing or misconfigured — treat it as a defect, not an option.

## The two signatures

|               | The credential                             | The QR                                               |
| ------------- | ------------------------------------------ | ---------------------------------------------------- |
| What it is    | full **JSON-LD VC**, W3C **VC Data Model 1.1** (\~1.5 KB) | compact **CBOR** identity payload (\~470 B)          |
| Signature     | `Ed25519Signature2020` Linked-Data proof   | `COSE_Sign1` wrapped as a **CWT** (CBOR tag 61 → 18) |
| Algorithm     | **EdDSA** (Ed25519)                        | **ES256** (ECDSA P-256)                              |
| Key alias     | `CERTIFY_VC_SIGN_ED25519` / `ED25519_SIGN` | `CERTIFY_VC_SIGN_EC_R1` / `EC_SECP256R1_SIGN`        |
| Configured by | `credentialConfig.signatureAlgo`           | `credentialConfig.qrSignatureAlgo`                   |

### Why two keys and not one

COSE also supports EdDSA, so the credential key _could_ sign both, and there is no security objection — the two structures cannot be confused. It is deliberately not done:

* **Compatibility.** ES256 is what the mDL / EU-DCC / claim-169 ecosystem actually implements. EdDSA is a registered COSE algorithm but less widely supported in verifier stacks — and the QR is the artefact most likely to meet a third-party verifier.
* **Key separation.** A compromised or rotated QR key does not disturb credential signing, and the QR algorithm can change without touching it.
* **Hardware.** P-256 is universally supported in secure elements and HSMs; Ed25519 support is patchier. Worth preserving even though Phase 1 uses a `.p12`.

### Which one is checked, and when

Not paper-versus-wallet — **transfer versus presentation**:

|                                      | Credential signature (Ed25519)                      | QR signature (ES256)        |
| ------------------------------------ | --------------------------------------------------- | --------------------------- |
| Paper (Phase 1)                      | not used — the citizen never receives the JSON      | **the only thing verified** |
| Wallet, scanned at a counter         | checked when the wallet **receives** the credential | **verified at the counter** |
| Wallet, OpenID4VP to a relying party | **the one verified**                                | not used in that exchange   |

A wallet does not hand a shopkeeper a JSON-LD document — it **displays the same claim-169 QR on screen** and the verifier scans it. Same artefact as the paper, same scanner, same trust anchor. The QR signature therefore serves both paths.

Note the inversion: **in Phase 1 the Ed25519 signature is the one nothing checks**, because the JSON is never handed out. It is not wasted — it is what makes this a W3C Verifiable Credential, it is what a wallet validates on receipt in Phase 2, and Certify produces it as part of issuing at all.

## What the QR can carry

Claim 169 has a **fixed vocabulary**, defined by MOSIP's pixelpass mapper. Only those attribute names are accepted:

* Identity — Version, Language, Full Name, First/Middle/Last Name, Date of Birth, Gender, Address, Email ID, Phone Number, Nationality, Marital Status, Guardian
* Photo — `Binary Image` + `Binary Image Format` (PNG / JPEG / JPEG2000 / AVIF / WEBP / TIFF / WSQ)
* Biometrics — fingers, iris, Face, palm, voice

Two consequences people trip over:

* **A photo is optional.** Claim 169 is a compact _signed identity payload_; the face image is one attribute among many, and MOSIP's own specification says biometrics are optional. A QR carrying only name, date of birth and gender is a perfectly valid claim-169 QR. OpenG2P defers the photo to Phase 2 for QR size reasons, not validity ones.
* **There is no dedicated slot for a programme identifier**, so a registry's own id — the
  Farmer Registry's `functionalRecordId`, for instance — travels in claim-169's generic
  **`Data`** key (key 0 on the wire). It has to be in the QR to be worth anything: the QR is
  all an offline verifier sees, so an id living only in the JSON-LD credential could not be
  checked against the card. See
  [Phase 1 — Paper Credential](phase-1-paper-credential.md).

## Where the keys are published

* `GET /.well-known/did.json` — the **DID document**, resolving `did:web:<certify-host>`. Carries the **Ed25519** key only. Certify builds this from the registered credential configs' `signatureAlgo` and never consults `qrSignatureAlgo`, so the QR key does not appear here.
*   `GET /.well-known/jwks.json` — **all** of Certify's public keys, the ES256 QR key included. This is where a verifier obtains the QR key.

    Certify itself serves this at `/v1/certify/.well-known/jwks.json`; the Certify chart's VirtualService rewrites the standard well-known path onto it. Without that rewrite the URL is a **404**, and since the QR key is not in `did.json` there is then no way to obtain it at all.

That split is not a defect, because **claim-169 verification does not resolve DIDs.** The COSE header carries only an `alg` and a `kid` — there is no `x5chain` embedded. A verifier resolves the key by `kid` from the issuer's published JWKS, or holds it from a **pre-distributed trust list**, as EU DCC and mDL do.

Inji Verify's `verify-service` does the former: given a credential naming `https://certify.<domain>` it fetches that host's JWKS and matches the `kid`. Nothing has to be loaded by hand — but equally there is **no trusted-issuer allow-list**, so a verdict means "this signature is authentic for the issuer the credential names".

## Who verifies, and with what

Two Inji products are easily confused, and only one of them verifies:

|                 | What it is                                                                                                                                                                      | Role                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Inji Verify** | a **web portal** the verifying organisation hosts (webcam scan or upload), plus an **SDK** — a React/NPM module — for embedding the same into a relying party's own application | **verifier**                                                                          |
| **Inji Wallet** | a phone app                                                                                                                                                                     | **holder** — stores the owner's own credentials; does not verify someone else's paper |

So "the citizen scans it with an app" is the wrong picture. The **verifier** runs the software; the citizen installs nothing in Phase 1.

This also qualifies the word _offline_. The signature check needs no call back to OpenG2P — the verifier already holds the key. But a web portal is a web page, so a browser-based verifier still has to load it. A genuinely disconnected counter needs the SDK embedded in an installed application.

{% hint style="success" %}
**Verified.** A claim-169 QR issued by our Certify verifies against Inji Verify's `verify-service` end to end: `SUCCESS` for a genuine credential, and `INVALID` both for a tampered signature and for a token re-signed with a different key under the same issuer and `kid` — which is what proves the verifier really fetches the published key rather than trusting the token.
{% endhint %}

## Before anyone can verify anything

Neither of these happens on its own:

1. A **verifier deployment exists** — nothing verifies a credential until a relying party stands one up.
2. The OpenG2P issuer's **ES256 QR key is reachable**, from `https://<certify-host>/.well-known/jwks.json` — resolved automatically by `verify-service`, or pre-loaded as a trust anchor by a verifier that works from a trust list.

See [Deployment](deployment.md) for the issuer side.
