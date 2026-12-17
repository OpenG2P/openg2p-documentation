---
description: Onboarding and managing partners.
---

# Managing Partners

How the Exchange's partner manager lets a partner (a bank, an insurer, an agritech) use [OpenAgriStack](../README.md), and stops it. All partner decisions are made in the **Exchange's** Partner Management (`https://partner-management.<Exchange's base domain>`); the departments never onboard the Exchange's partners. Why it works this way: [Use Cases](../architecture/use-cases.md).

## Onboard a partner

1. **Agree terms** with the partner outside the system: the use cases it may use, purposes, data retention.
2. **Onboard it in Partner Management** with its public key and a policy for each use case it is assigned ([Creating and Changing Policies](../../platform/platform-services/partner-management/creating-and-changing-policies.md#a-new-partner-with-its-policy)). Its partner ID is its own ID upper-cased with the prefix `PARTNER_` (`bank-a` → `PARTNER_BANK_A`).
3. **Approve** the onboarding request. Partner Management lets the person who raised a request approve it; in production, have another person approve every onboarding, key and policy request.
4. **Partner Consent Portal accounts** for its staff, if they will collect consents in the portal ([below](#partner-consent-portal-accounts)).

The partner's own steps: [Partner Guide: Fetching Farmer Data](../partner-integration-guide.md).

## Assign or remove a use case

* **Assign another use case:** on the partner's page, **Add policy** → **Use case**, enter it (`name@major`, e.g. `loan-profile@1`), submit, approve. Only the use case is required. A use-case policy lists no purposes: granting the use case grants its purpose. Subject ID types, longest consent and partner-signed consents are optional limits (empty means no further limit), and the signing algorithm is pre-filled from the partner's keys. The limits also appear in the use case's consent template in the Partner Consent Portal.
* **Let the partner's staff take consents without an approver (scenario 0):** **May collect consents by assisted confirmation**, under **Optional limits** of the use case's policy, is ticked by default on a new policy. The Partner Consent Portal then offers the farmer's "I agree" tick after the national-ID login, and the consent is active at once ([Collecting a Consent](collecting-a-consent.md#without-an-approver-scenario-0)). Nothing else needs turning on: the Exchange's Consent Manager always has the national-ID login it needs. Untick it to make every consent wait for a Consent Approver. A policy created before this default keeps it off: **Edit**, tick it, submit, approve (a new version takes effect).
* **Partner-signed consents (May present its own signed consents):** leave it off unless the partner takes consent in its own system. With it on, the partner signs each consent with its own key (the one registered in Partner Management) and sends it with the request (`message.consent_jws`) instead of using a consent from the Partner Consent Portal. The Consent Manager checks the partner's signature, but it cannot check that the farmer agreed: you rely on the partner's own process. How the partner builds such a consent: [Partner Integration Guide](../partner-integration-guide.md).
* **A wrong use case name:** if Partner Management reads the Composite's use cases ([Exchange install](../deployment/exchange.md#commons-services)), **Use case** is a list and an unknown name is refused (`PM-POLICY-400`). Without that source the field is free text: a misspelt name (`loan-profil@1`) is accepted and, once approved, grants nothing. The Composite refuses the partner's calls for the intended use case (`403 partner_not_allowed`) and the Partner Consent Portal offers no template for it. Revoke the wrong policy and add the right one.
* **Remove a use case:** **Revoke** on that use case's policy, give a reason, approve. The Composite refuses the partner's requests for that use case from then on, and the Partner Consent Portal no longer offers its consent template; its other use cases are unaffected, including those with the same purpose, which can still use its consents.

Steps and fields: [Creating and Changing Policies](../../platform/platform-services/partner-management/creating-and-changing-policies.md).

## Disable a partner

To stop a partner altogether, for example when its agreement ends:

1. **Disable it in Partner Management:** the partner's page → **Disable** ([Disabling and Enabling a Partner](../../platform/platform-services/partner-management/disabling-a-partner.md)).
2. **Disable its staff's Partner Consent Portal accounts** ([Partner Consent Portal accounts](#partner-consent-portal-accounts)). Disabling the partner already stops their requests from going anywhere; this also stops them logging in.

Every service then refuses the partner: the Composite refuses its queries (so no consent tokens are issued for it), and the Partner Consent Portal offers its staff no consent template. Its consents stay recorded but can no longer be used. A partner that also calls a registry directly is refused there only if it is disabled in that department's Partner Management too. This applies once the services' caches expire: within about a minute for policies and five minutes for keys ([what happens](../../platform/platform-services/partner-management/disabling-a-partner.md#what-happens)).

## Enable it again

The partner's page → **Enable**, and re-enable its portal accounts in Keycloak. Its keys, use cases and unexpired consents work again as they were.

## Partner Consent Portal accounts

Partner staff who collect farmers' consents log in to the [Partner Consent Portal](../../consent-management/partner-portal.md) (`https://partner-consent-portal.<Exchange domain>`) with an account in the Exchange's Keycloak, realm `partner`. The install creates the realm, its client and roles and the `partner_id` attribute; each account is created by hand. A partner needs accounts only if its staff collect consents in the portal.

**Create an account.** In Keycloak (`https://keycloak.<Exchange domain>`), realm **partner**:

1. **Users → Add user**: a username (e.g. `bank-a-operator`), the user's **Email**, **First name** and **Last name** (Keycloak requires them: left empty, the user must fill them in at first login), **Email verified** on. In the attribute **Partner ID** (`partner_id`), the partner's ID as it signs requests: `bank-a`, not `PARTNER_BANK_A`. **Create**.
2. **Credentials → Set password**: a password the user changes at first login (**Temporary** on).
3. **Role mapping → Assign role → Filter by clients**: `consent-partner-portal` **PARTNER_OPERATOR** (or **PARTNER_ADMIN**; the Consent Manager treats them alike today).

The portal then offers the user only the consent templates of the use cases assigned to that partner. Without the **Partner ID** attribute, or with a role from another client, the user can log in but every request is refused.

**Disable or remove an account.** The user → **Enabled** off; or **Action → Delete**. The consents the user collected stay with the partner.
