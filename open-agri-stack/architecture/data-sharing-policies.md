---
description: Policies that control data sharing.
---

# Data-Sharing Policies

What a partner gets through the Exchange is decided by four things: the **use case** it calls, the **partner's use-case policy** at the Exchange, the **farmer's consent**, and the **Composite's scope policy** in each department. Both policies are kept and approved in Partner Management (PM); the Consent Manager (CM) keeps only consents.

## What actually gets released

Through the Composite (path B in the [architecture](README.md#data-sharing-paths)), once the partner is granted the use case:

**released = what the use case reads ∩ what the farmer consented to ∩ what the department allows the Composite**

<figure><img src="../../.gitbook/assets/open-agri-stack-released-scopes.svg" alt="Worked example: the use case asks for five scopes; the bank is granted the use case, so all five pass; the farmer declines land; the Livestock Department does not allow herd data; released: Farmer Registry personal details, Crop Sown crop season and measures"><figcaption><p>Worked example of released scopes</p></figcaption></figure>

Each registry releases only its own slice, for the farmer searched.

{% hint style="info" %}
**A scope** is a registry **data scope**: a named group of the registry's fields, `<controller>.<name>` (e.g. `farmer-registry.personal_details`, `crop-sown-registry.crop_season`). Each registry publishes its list at `/partner/data_scopes` ([Data Scopes](../../products/registry/registry/design/data-scopes.md); the [Farmer Registry](../../products/registry/farmer-registry/data-scopes.md) and [Crop Sown Registry](../../products/registry/crop-sown-registry/data-scopes.md) scopes).
{% endhint %}

{% hint style="info" %}
**A partner using one registry directly** (path A, no Composite): released = the partner's scope policy in that registry's PM ∩ the farmer's consent (held by the registry's CM, or signed by the partner if its policy allows).
{% endhint %}

## Who controls what

<figure><img src="../../.gitbook/assets/open-agri-stack-policy-checks.svg" alt="Who controls what a partner receives through the Composite. At the Exchange, the Composite checks that the partner is granted the use case, from the partner's use-case policy in the Exchange's Partner Management; otherwise 403 partner_not_allowed. The Exchange's Consent Manager checks the farmer's consent against the purpose, scopes and limits the Composite sends, and gives a consent token per registry; otherwise consent_denied. In each department, the registry's own Consent Manager checks the token against the Composite's scope policy in the department's Partner Management; a scope it does not allow is withheld, or the registry denies. The registry releases only its own records for the farmer searched, filtered to the allowed scopes, and the Composite returns one signed answer to the partner. Partners deal only with the Exchange; departments only with the Composite."><figcaption><p>The three checks on path B, the policy each reads, and who approves it</p></figcaption></figure>

| | What it decides | Owned by | Kept in | Checked by |
| --- | --- | --- | --- | --- |
| **Use case** | What is read from each registry (required and optional scopes), the purpose, and the response | The [OpenAgriStack (OAS)](../README.md) platform team | The [Composite](../composite/README.md), as configuration (e.g. [`loan-profile.yaml`](https://github.com/OpenG2P/open-agri-stack/blob/develop/composite/use-cases/loan-profile.yaml)) | The Composite runs it |
| **Partner's use-case policy** | Whether the partner may call the use case, and its limits: farmer ID types, signing algorithms, the longest a consent may last, and whether the partner may sign consents itself. One per partner and use case. It lists no data and no purposes: those come with the use case ([decision #9](../design-decisions.md#9-a-use-case-policy-does-not-list-purposes); [example](../../platform/platform-services/partner-management/api-reference.md#post-partners-requests-policy)) | The Exchange's partner manager | The Exchange's PM | The Composite |
| **Farmer's consent** | The farmer's agreement to share with this partner, for a purpose, with scopes per registry | The farmer | The Exchange's CM ([Consent](consent.md)) | The Exchange's CM, which puts what is left for each registry into that registry's consent token |
| **Composite's scope policy** | The most each registry releases to the Composite, for which purposes and farmer ID types. One per registry | The department's partner manager | The department's PM | The registry's own CM |

{% hint style="info" %}
**Partners and departments never deal with each other.** A partner has no policy in any department, and the Composite has no use-case policy: the Exchange deals with the partners, and each department only with the Composite.
{% endhint %}

The Exchange's CM knows no use cases and reads no policy: the Composite sends it the use case's purpose and scopes and the policy's limits. Partner staff make a consent from a [consent template](consent.md#consent-templates), which is a use case granted to the partner. What a policy contains (its fields, versions and statuses): [access policies](../../platform/platform-services/partner-management/functional-specifications.md#access-policies).

## Purposes, not use cases

A department never sees which use case is asking: the consent token carries the use case's **purpose** (e.g. `credit-assessment`), not its name (`loan-profile`). So the Composite's scope policy lists purposes, one entry covers every use case with that purpose, and a purpose it does not list is refused (`purpose_not_allowed`). The purposes are each country's own list ([purposes](consent.md#purposes)).

## Keeping the scope policy in step with use cases

PM does not know what a use case reads, so nothing derives a department's scope policy from the use cases. It must cover **every** published use case: every scope each one reads from that registry, required and optional, and every purpose. Until the department widens it, a new use case, or one that reads more, has the scopes not covered withheld, and that registry denies it if none is covered (a mandatory source then fails the request). Widening is the department's decision: [when use cases change](../administration/releasing-data-to-the-composite.md#when-use-cases-change). Checking a use case against the departments' scope policies when it is published is on the [Roadmap](../roadmap/README.md).

## Who approves what

| Change | Who raises it, and how | Approved in |
| --- | --- | --- |
| A partner joins the Exchange: its keys and a policy per use case it may call | The Exchange's partner manager, at the partner's request: an onboarding request | The Exchange's PM |
| A partner gets another use case | The Exchange's partner manager: **Add policy** on the partner | The Exchange's PM |
| A partner loses a use case | The Exchange's partner manager: **Revoke** that use case's policy | The Exchange's PM |
| A new use case is published | The OAS platform team ([creating a use case](../composite/use-case-configuration.md#creating-a-use-case)) | Not a policy change; partners still need it granted |
| The Composite may read more from a registry (a new scope or purpose) | The department's partner manager: edits the Composite's scope policy ([Releasing Registry Data to the Composite](../administration/releasing-data-to-the-composite.md)) | The department's PM |
| A farmer consents, or revokes | The farmer | The Exchange's CM |

Policy changes are versioned and audited in PM, and take effect when approved; modules see them within their policy cache time (about a minute by default).

## When a policy is missing or cannot be read

Every check refuses rather than allows:

| Check | No policy | PM cannot be read |
| --- | --- | --- |
| The Composite: the partner's use-case policy | `403 partner_not_allowed` | Uses its last answer for up to six hours (default), then `503 partner_policy_unavailable` |
| The registry's own CM: the Composite's scope policy | That registry is `denied` | Uses its last answer for a while, then that registry is `denied` |

The Exchange's CM reads no policy; it denies a consent outside the terms the Composite sends (`consent_denied`). When PM cannot be read, the Composite cannot list consent templates (`503`), so the Partner Consent Portal cannot make a consent.

Partners are matched to PM by convention: `bank-a` → `PARTNER_BANK_A` ([partner ID convention](../../platform/platform-services/partner-management/functional-specifications.md#partner-id-convention)). How the CM evaluates a policy at validate time: [verification & enforcement](../../consent-management/design/verification-and-enforcement.md). How modules read policies from PM and cache them: [PM integration](../../platform/platform-services/partner-management/integration.md).
