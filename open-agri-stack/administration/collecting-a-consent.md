---
description: Recording a farmer's consent.
---

# Collecting a Consent

Records a farmer's consent in the Exchange's Consent Manager, made from a consent template (one of the partner's use cases), collected in person by a partner's staff. Once approved, the partner queries the Composite for that farmer without sending a consent. Why consents work this way: [Consent](../architecture/consent.md) and [consent collection](../../consent-management/design/consent-collection.md).

**Needs:** the partner onboarded with a policy for the use case ([Managing Partners](managing-partners.md)), and a partner portal account for the staff member ([partner portal accounts](managing-partners.md#partner-portal-accounts)).

There are two ways, both with the farmer's national-ID login and the signed paper form:

| | When | Who makes it active |
| --- | --- | --- |
| **Without an approver** (scenario 0) | The partner's policy for the use case allows it (**May collect consents by assisted confirmation**, [Managing Partners](managing-partners.md#assign-or-remove-a-use-case)) and assisted confirmation is on in the Exchange's Commons Services (Consent Manager) | The farmer's "I agree" tick: active at once |
| **With an approver** (scenario 1) | Otherwise | A Consent Approver, after checking the form: until then the request is **pending verification** |

## Partner staff: record the consent

In the partner portal (`https://consent-partner-portal.<Exchange domain>`), logged in with the partner portal account:

1. **Consents → New consent**, choose the **consent template** (each is a use case granted to the partner; the **Consent templates** tab lists them). Optional scopes may be left out; required ones stay.
2. Enter the farmer's **national ID** as the subject, and the **Farmer ID** in its own field (`946053125409`, `FR-0007` in the sample data). The consent is about the person, who logs in with the national ID, so the subject is the national ID: with the Farmer ID as the subject, the national-ID login cannot match it, and an install that requires the Farmer ID answers "the subject's FARMER_ID is required".
3. **Authenticate with national ID**: the farmer logs in with eSignet in the popup.
4. **Upload the signed paper form:** the farmer signs the printed consent form by hand; scan or photograph it and upload the file.
5. Then either:
   * **Without an approver** (offered only when allowed, above): the farmer reads the statement and ticks **"I agree to share my data with … for the purpose … until …"**, within 10 minutes of the login. The consent is active at once.
   * **With an approver:** **Submit**. The request is **pending verification** until a Consent Approver acts on it.

### Without an approver (scenario 0)

Nobody checks the form: it is kept as evidence. The consent records how it was given (assisted confirmation, the login, the statement the farmer agreed to). If the farmer later says they did not give it, it is revoked and marked disputed, and the Exchange's partner manager can withdraw the partner's permission ([consent collection](../../consent-management/design/consent-collection.md#the-subjects-recourse)).

## Consent Approver: approve it (scenario 1)

In the Exchange's CM console (`https://consent-manager.<Exchange domain>`), **Consent Approvals**: check the request, the scanned form and the national-ID login, **Approve**. The consent is then active.

## Check

The consent shows as active in the CM console, and under **Consents** in the partner portal. The partner's queries for that farmer, for any use case with the template's purpose, now use it without sending a consent (the most recent active consent for the farmer and purpose is used). Trying it with the test script: [Testing](../deployment/testing.md).
