# Staff Portal Users

<figure><img src="../../.gitbook/assets/IAM-Auth-Flow-Staff.png" alt=""><figcaption><p>Auth flow for Staff Users</p></figcaption></figure>

## Staff Portal tiles

The Staff Portal home page (Web UI) shows one tile for each application in the IAM `applications` table whose `user-type` is `staff`. The `application-type` of each application (`SPA-Registry`, `IB-Registry`, `Domain-Registry`, `PBMS` or `Bridge`) says what kind of application it is.

A tile opens only for a Staff User who holds at least one role on the staff-realm Keycloak client of the same name: the application's mnemonic in IAM is its Keycloak client ID. For every other Staff User the tile is greyed out (disabled). See [Application tiles](README.md#application-tiles) for the rules shared with the Agent App.

| Tile     | Staff-realm Keycloak client | Role that opens it | Who has it after install                                                                 |
| -------- | --------------------------- | ------------------ | ---------------------------------------------------------------------------------------- |
| IAM      | `iam-staff-ui`              | `IAM_ADMIN`        | The staff realm's `admin` (super admin), and `iam.admin`, created by the IAM chart (password: `global.iamAdminUserPassword`). |
| KeyCloak | `keycloak`                  | none               | No one. IAM's built-in tile list includes it, but the staff realm has no client called `keycloak`, so the tile is greyed out for every user, `admin` included. |

The staff realm's `admin` user is the super admin. Each chart's Keycloak setup grants it a role on that chart's own clients: Kafka, Superset, Master Data, AWE, Partner Management, Consent Manager, IAM and each registry. Other staff users get only the roles of the registries they work in, so the IAM tile is greyed out for them. To let a user open a tile, give them a role on that tile's client in the staff realm.

The KeyCloak tile links to the Keycloak that Commons installs (`keycloak.<domain>`), which holds the staff, agent and other realms. Its admin console is entered with the master realm's `admin` user. That user is separate from the staff realm's `admin`, with its own password. Rancher does not ask for this password: the Keycloak chart generates it at install and keeps it in the Secret `<release>-keycloak` (for example `commons-keycloak`), key `admin-password`. In Rancher, find it under **Storage → Secrets**. The staff realm `admin` user's password is set in Commons Base's `keycloak-init` values (default `admin`). Change it after install.
