---
description: The platform services and libraries OpenG2P develops, and the third-party services it uses.
---

# Platform Services

OpenG2P platform services provide shared, cross-cutting capabilities that every product builds on: the Registry, PBMS, G2P Bridge, SPAR and [OpenAgriStack (OAS)](../open-agri-stack/README.md). This page lists the services and libraries OpenG2P develops, with their repositories, and then the third-party services they use.

## Services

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
| Keycloak Themes | OpenG2P's Keycloak login pages | [OpenG2P/keycloak-themes](https://github.com/OpenG2P/keycloak-themes) |
| Mock Identity System | A national-ID system for testing | [OpenG2P/mock-id-system](https://github.com/OpenG2P/mock-id-system) |

Cross-cutting topics without a service of their own: [Privacy & Security](../privacy-and-security/README.md) and [System Monitoring](../platform/platform-services/system-monitoring/README.md).

## Libraries

Code that the services and products build with, rather than run.

| Library | Technical name | Repository | Used by |
| --- | --- | --- | --- |
| FastAPI Common | `openg2p-fastapi-common` | [OpenG2P/openg2p-fastapi-common](https://github.com/OpenG2P/openg2p-fastapi-common) | Most Python services: IAM, Consent Manager, Partner Management, Master Data, G2P Insights, the Registry Platform and its registries, PBMS, G2P Bridge, SPAR, the OAS Composite |
| IAM Core | `iam-core` | [OpenG2P/iam](https://github.com/OpenG2P/iam) (`iam-core`) | Registry Platform and its registries, Master Data, G2P Bridge, the OAS Composite |
| Notification Connector | `openg2p-notification` | [OpenG2P/notifications](https://github.com/OpenG2P/notifications) (`connector`) | Registry Platform, AWE |
| Notification Client | `@openg2p/notification` | [OpenG2P/notifications](https://github.com/OpenG2P/notifications) (`client`) | Registry Platform staff UI |
| Registry Widgets | `@openg2p/registry-widgets` | [OpenG2P/registry-platform](https://github.com/OpenG2P/registry-platform) (`ui/ui-widgets`) | Registry Platform staff UI |
| G2P Bridge Connectors | `openg2p-g2p-bridge-bank-connectors`, `-mapper-connectors`, `-notification-connectors`, `-agency-allocator`, `-warehouse-allocator`, `-geo-resolver` | [OpenG2P/g2p-bridge-connectors](https://github.com/OpenG2P/g2p-bridge-connectors) | G2P Bridge |
| SPAR Models | `openg2p-spar-models` | [OpenG2P/spar](https://github.com/OpenG2P/spar) (`core/models`) | G2P Bridge |
| G2P Bridge Models | `openg2p-g2p-bridge-models` | [OpenG2P/g2p-bridge](https://github.com/OpenG2P/g2p-bridge) (`core/models`) | PBMS |
| Postgres Init | `postgres-init` | [OpenG2P/postgres-init](https://github.com/OpenG2P/postgres-init) | Almost every service |
| Keycloak Init | `keycloak-init` | [OpenG2P/keycloak-init](https://github.com/OpenG2P/keycloak-init) | Commons, IAM, Consent Manager, Partner Management, Master Data, AWE, Registry Platform |
| OpenG2P Data | `openg2p-data` | [OpenG2P/openg2p-data](https://github.com/OpenG2P/openg2p-data) | Registry Platform and its registries, Master Data, G2P Insights |

## Third-party services

Services OpenG2P uses but does not develop. Most are installed by the [Commons Helm charts](../deployment/openg2p-commons-helm-chart.md).

| Service | Used for | From |
| --- | --- | --- |
| PostgreSQL | Each service's database | PostgreSQL |
| Keycloak | Logins and roles, behind IAM | Keycloak (CNCF) |
| Redis | Caches, rate limits and task queues | Redis |
| Kafka | Event streams, e.g. audit events | Apache |
| Garage | S3-compatible object storage | Deuxfleurs |
| Novu | Notification workflows and the in-app inbox ([Notifications](../platform/platform-services/notifications/README.md)) | Novu |
| Superset | Dashboards ([Reporting & Analytics](../platform/platform-services/reporting-and-analytics/README.md)) | Apache |
| ODK Central | Forms for field data collection | ODK |
| eSignet | National-ID login (OpenID Connect) | MOSIP |
| Keymanager | Signing keys for PBMS's G2P Bridge disbursement requests, and for a registry that keeps its keys there (off by default) | MOSIP |
| Inji Certify, Inji Verify | Issuing and verifying credentials ([Verifiable Credentials](../platform/platform-services/vc-issuance/README.md)) | MOSIP |
| WebSub | Shared hub for topic registration and callback delivery ([WebSub](../platform/platform-services/websub/README.md)) | MOSIP |
| Artifactory | Runtime files for eSignet, the Mock Identity System and Keymanager | MOSIP |

Published versions and change logs of the services: [OpenG2P Versions](https://openg2p.github.io/versions/index.html).
