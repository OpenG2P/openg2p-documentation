# Agent Portal Users

<figure><img src="../../.gitbook/assets/IAM-Auth-Flow-Agents.png" alt=""><figcaption><p>Auth flow for Agent Users</p></figcaption></figure>

## Agent App tiles

When an Agent User signs in to the Agent App, the landing page shows one tile for each application in the IAM `applications` table whose `user-type` is `agent`. The `application-type` of each application (`SPA-Registry`, `IB-Registry`, `Domain-Registry`, `PBMS` or `Bridge`) says what kind of application it is.

Each application has a Keycloak client of the same name in the `agent` realm, just as it has one in the `staff` realm: the application's mnemonic in IAM is its Keycloak client ID. A tile opens only if the Agent User holds at least one role on that client. Tiles for applications where the Agent User has no role on the client are greyed out (disabled).

| Tile state | When                                                                    | What the Agent User can do                                                                                                                 |
| ---------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Active     | The Agent User has a role on the application's client in realm `agent`  | Open the application. What they can do inside is governed by that role and by the [data policies](../data-policies/agent-portal-users.md). |
| Greyed out | The Agent User has no role on the application's client in realm `agent` | Nothing. The tile is visible but cannot be opened.                                                                                         |

For example, an Agent User with roles on two registries and none on Bridge sees all the agent tiles, with the two registry tiles active and the Bridge tile greyed out.

<figure><img src="../../.gitbook/assets/Agent-Mobile-Landing-Page.png" alt=""><figcaption><p>Agent Mobile - Landing Page</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Agent-Mobile-Roles-Privileges.png" alt=""><figcaption><p>Agent Mobile - Roles, Privileges and Data Policies</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Agent-Mobile-Registry-Actions.png" alt=""><figcaption><p>Agent Mobile - Actions on Registries</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Agent-Mobile-Bridge-Actions.png" alt=""><figcaption><p>Agent Mobile - Actions on Bridge</p></figcaption></figure>
