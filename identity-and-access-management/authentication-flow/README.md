# Authentication Flow

IAM serves three groups of users. Each group signs in through its own client and sees its own set of application tiles.

| User group | Client | Pages |
| ---------- | ------ | ----- |
| Staff Users | Web UI (Staff Portal) | [Staff Portal Users](staff-portal-users.md) |
| Agent Users | Agent App | [Agent Portal Users](agent-portal-users.md) |
| Bene Users | Web UI (Bene Portal) | [Bene Portal Users](bene-portal-users.md) |

## Application tiles

After sign-in, Staff Users and Agent Users land on a page of application tiles. Bene Users do not see tiles: the Bene Portal uses its applications behind the scenes, as described below.

Every application is a row in the IAM `applications` table. Two attributes decide where its tile appears:

| Attribute | Values | What it decides |
| --------- | ------ | --------------- |
| `user-type` | `staff`, `agent`, `bene` | Which user group's landing page lists the application. |
| `application-type` | `SPA-Registry`, `IB-Registry`, `Domain-Registry`, `PBMS`, `Bridge` | What kind of application it is. |

Two rules apply to the Staff Portal and the Agent App:

1. **Listed:** a user group's landing page shows a tile for every application whose `user-type` matches that group. Staff Users see `user-type = staff` applications. Agent Users see `user-type = agent` applications.
2. **Enabled:** the tile opens only if the signed-in user holds a role on that application's Keycloak client: in realm `staff` for Staff Users, in realm `agent` for Agent Users. A tile without a role is greyed out (disabled) and cannot be opened.

```
applications table
  user-type = staff  ─────►  Staff Portal tiles   (Staff Users, Web UI)
  user-type = agent  ─────►  Agent App tiles      (Agent Users, Agent App)
  user-type = bene   ─────►  Bene Portal          (Bene Users, Web UI): no tiles, used for discovery

For each listed tile:
  user holds a role on the application  ─►  tile is active
  no role on the application            ─►  tile is greyed out
```

Greyed-out tiles stay visible on purpose: the user can see which applications exist and ask an administrator for access.

### Bene Users

Bene Users also use the `applications` table, with `user-type = bene`, but the two tile rules above do not apply to them:

* **No roles.** Bene Users sign in through eSignet, and IAM defines no roles for them. There is nothing to grey out.
* **Access to everything, in the Beneficiary's context.** A Bene User can reach every `user-type = bene` application. Every request is restricted to the Beneficiary ID taken from the token, so the user can only ever see their own data.
* **Application discovery.** The Bene Portal reads the `user-type = bene` applications to find all the registries and other applications, and the URLs it connects to in order to fetch data.

See [Bene Portal Users](bene-portal-users.md).
