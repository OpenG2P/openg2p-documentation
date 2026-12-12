---
description: The services, products and libraries OpenG2P is made of, and their repositories.
---

# Platform Services

OpenG2P platform services provide shared, cross-cutting capabilities that every product builds on. They are installed once per install, mostly by the [Commons Helm charts](../deployment/openg2p-commons-helm-chart.md), and used by the Registry, PBMS, G2P Bridge, SPAR and Agri Stack.

## Services

### Platform services

| Service | What it does | Repository |
| --- | --- | --- |
| [Identity & Access Management (IAM)](../identity-and-access-management/README.md) | Users, roles and logins for staff, agents and partners, on Keycloak | [OpenG2P/iam](https://github.com/OpenG2P/iam) |
| [Staff Portal](../staff-portal/README.md) | The staff's start page, with a link to each application they may use | [OpenG2P/staff-portal](https://github.com/OpenG2P/staff-portal) |
| [Consent Management](../consent-management/README.md) | Records consents and checks them on every data request; includes the Partner Consent Portal | [OpenG2P/consent-manager](https://github.com/OpenG2P/consent-manager) |
| [Partner Management](../platform/platform-services/partner-management/README.md) | Onboards partners, their keys and their data-sharing policies | [OpenG2P/partner-management](https://github.com/OpenG2P/partner-management) |
| [Audit Manager](../platform/platform-services/audit-manager/README.md) | The audit trail: who did what, when, and whether it succeeded | [OpenG2P/audit-manager](https://github.com/OpenG2P/audit-manager) |
| [Master Data Service (Catalogue)](../platform/platform-services/master-data-service/README.md) | Reference data: lists, geography and country packs | [OpenG2P/master-data-service](https://github.com/OpenG2P/master-data-service) |
| [Approval Workflow Engine (AWE)](../platform/platform-services/approval-workflow-engine/README.md) | Multi-stage approval of registrations and changes | [OpenG2P/awe](https://github.com/OpenG2P/awe) |
| [ID Generator](../platform/platform-services/id-generator/README.md) | Unique IDs for records | [OpenG2P/id-generator](https://github.com/OpenG2P/id-generator) |
| [Connector](../platform/platform-services/connector/README.md) | Brings records from other systems into a registry, as signed batches | [OpenG2P/registry-connector](https://github.com/OpenG2P/registry-connector) |
| [Verifiable Credentials](../platform/platform-services/vc-issuance/README.md) | Issues and verifies credentials (Inji Certify and Inji Verify, with OpenG2P's plugins and configuration) | [OpenG2P/verifiable-credentials](https://github.com/OpenG2P/verifiable-credentials) |
| [Reporting & Analytics](../platform/platform-services/reporting-and-analytics/README.md) | Dashboards and map drill-down (G2P Insights) | [OpenG2P/g2p-insights](https://github.com/OpenG2P/g2p-insights) |
| Keycloak themes | OpenG2P's Keycloak login pages | [OpenG2P/keycloak-themes](https://github.com/OpenG2P/keycloak-themes) |
| Mock Identity System | A national-ID system for testing | [OpenG2P/mock-id-system](https://github.com/OpenG2P/mock-id-system) |
| [Commons](../deployment/openg2p-commons-helm-chart.md) | The Helm charts that install the shared services: Commons Base and Commons Services | [OpenG2P/commons](https://github.com/OpenG2P/commons) |

Commons also installs third-party services: PostgreSQL, Keycloak, Redis, Kafka, Garage (object storage), SoftHSM, Novu ([Notifications](../platform/platform-services/notifications/README.md)), Superset, eSignet, ODK Central, Keymanager, a [WebSub](../platform/platform-services/websub/README.md) hub, Inji Certify and Inji Verify.

Cross-cutting topics without a service of their own: [Privacy & Security](../privacy-and-security/README.md) and [System Monitoring](../platform/platform-services/system-monitoring/README.md).

### Products

| Product | What it does | Repository |
| --- | --- | --- |
| [Registry Platform](../products/registry/registry/README.md) | The platform registries are built on: registers, activity registers, staff and agent portals, partner APIs. The registries built on it are listed under [Registry](../products/registry/README.md) | [OpenG2P/registry-platform](https://github.com/OpenG2P/registry-platform) |
| [PBMS](../pbms/README.md) | Programme and beneficiary management: programmes, eligibility and entitlements | [OpenG2P/pbms](https://github.com/OpenG2P/pbms) |
| [G2P Bridge](../g2p-bridge/README.md) | Disburses programme payments to beneficiaries through banks | [OpenG2P/g2p-bridge](https://github.com/OpenG2P/g2p-bridge) |
| [SPAR](../spar/README.md) | Social Payments Account Registry: maps a beneficiary's ID to the account they are paid into | [OpenG2P/spar](https://github.com/OpenG2P/spar) |

## Libraries

Code that services and products build with, rather than run.

| Library | Repository | Used by |
| --- | --- | --- |
| `openg2p-fastapi-common` | [OpenG2P/openg2p-fastapi-common](https://github.com/OpenG2P/openg2p-fastapi-common) | Most Python services: IAM, Consent Manager, Partner Management, Master Data, G2P Insights, the Registry Platform and its registries, PBMS, G2P Bridge, SPAR, the Agri Stack Composite |
| `iam-core` | [OpenG2P/iam](https://github.com/OpenG2P/iam) (`iam-core`) | Registry Platform and its registries, Master Data, G2P Bridge, the Agri Stack Composite |
| Notification connector | [OpenG2P/notifications](https://github.com/OpenG2P/notifications) (`connector`) | Registry Platform, AWE |
| `@openg2p/notification` (client package, npm) | [OpenG2P/notifications](https://github.com/OpenG2P/notifications) | Registry Platform staff UI |
| `@openg2p/registry-widgets` (npm) | [OpenG2P/registry-platform](https://github.com/OpenG2P/registry-platform) (`ui/ui-widgets`) | Registry Platform staff UI |
| `openg2p-g2pconnect-common-lib` | [OpenG2P/openg2p-g2pconnect-common](https://github.com/OpenG2P/openg2p-g2pconnect-common) (archived) | Registry Platform and its registries, G2P Bridge |
| G2P Bridge connectors | [OpenG2P/g2p-bridge-connectors](https://github.com/OpenG2P/g2p-bridge-connectors) | G2P Bridge |
| PBMS connectors (registry models and connectors) | [OpenG2P/pbms-connectors](https://github.com/OpenG2P/pbms-connectors) | PBMS |
| SPAR models | [OpenG2P/spar](https://github.com/OpenG2P/spar) (`core/models`) | G2P Bridge |
| G2P Bridge models | [OpenG2P/g2p-bridge](https://github.com/OpenG2P/g2p-bridge) (`core/models`) | PBMS |
| G2P Bridge models, older | [OpenG2P/openg2p-g2p-bridge](https://github.com/OpenG2P/openg2p-g2p-bridge) (archived) | PBMS (Odoo) |
| PBMS background task models | [OpenG2P/openg2p-pbms-bg-tasks](https://github.com/OpenG2P/openg2p-pbms-bg-tasks) (archived) | PBMS (Odoo) |
| `postgres-init` (Helm chart) | [OpenG2P/postgres-init](https://github.com/OpenG2P/postgres-init) | Almost every chart: creates each service's database |
| `keycloak-init` (Helm chart) | [OpenG2P/keycloak-init](https://github.com/OpenG2P/keycloak-init) | Commons, IAM, Consent Manager, Partner Management, Master Data, AWE, Registry Platform |
| `openg2p-data` (reference data) | [OpenG2P/openg2p-data](https://github.com/OpenG2P/openg2p-data) | Registry Platform and its registries, Master Data, G2P Insights |

Published versions and change logs of the services: [OpenG2P Versions](https://openg2p.github.io/versions/index.html).
