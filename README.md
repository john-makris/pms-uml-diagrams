# University Management System — UML & Architecture Diagrams

This repository contains the UML and Entity Relationship diagrams accompanying the undergraduate thesis originally titled *Presence Management System (PMS)*, developed by Ioannis Makris (2022) at Harokopio University.

The project is presented as the **University Management System (UMS)** in the developer's portfolio, while preserving its original academic identity.

The repository also includes the deployment architecture of **FlexUMS**, the self-hosted portfolio demonstration environment established in 2026.

## Language Versions

This branch preserves the original diagrams from the Greek thesis. Some original diagrams already use English technical labels.

[Click here to view the English version.](https://github.com/john-makris/pms-uml-diagrams/tree/english)

## Academic Thesis

- [Original Greek undergraduate thesis (ESTIA)](https://estia.hua.gr/entities/publication/bf2f541a-8769-47b6-bfca-577a2e667701)
- [English undergraduate thesis (PDF)](thesis/Ioannis_Makris_Thesis_English.pdf) — author-approved English edition. Some diagrams were redrawn and may differ structurally from the originals.

## Academic Diagrams — 2022

The following diagrams document the design, structure, behavior, and data model of the original application.

| Diagram Category | Description |
| --- | --- |
| [Use Case Diagram](Use%20Case%20Diagram/) | System actors and functional interactions |
| [Class Diagram](Class%20Diagram/) | Object-oriented structure and relationships |
| [Activity Diagrams](Activity%20Diagrams/) | Application workflows and business processes |
| [Sequence Diagrams](Sequence%20Diagrams/) | Interactions between application components |
| [State Machine Diagrams](State%20Machine%20Diagrams/) | State transitions and lifecycle behavior |
| [Entity Relationship Diagram](Entity%20Relationship%20Diagram/) | Relational database structure |

## Deployment Architecture — 2026

FlexUMS is deployed as a self-hosted, containerized web application on a Raspberry Pi running Ubuntu Linux.

The application stack consists of an Angular frontend, a Spring Boot backend, and a MySQL database, orchestrated using Docker Compose.

Nginx provides reverse proxy functionality, HTTPS termination, and request rate limiting. Authelia introduces an additional authentication layer for controlled demonstration access, while Tailscale enables private remote administration.

The deployment demonstrates practical experience with application containerization, self-hosting, HTTPS configuration, access control, and remote infrastructure management.

[![FlexUMS Deployment Architecture](Deployment%20Architecture/flexums-deployment-architecture.png)](Deployment%20Architecture/flexums-deployment-architecture.png)

*Click the diagram to view it at full resolution.*

> FlexUMS is intended for controlled portfolio demonstrations and is not classified as a production-ready university management system.

## Related Repositories

- [Backend — Spring Boot](https://github.com/john-makris/pms-backend)
- [Frontend — Angular](https://github.com/john-makris/pms-frontend)

## Author

**Ioannis Makris**

Individual undergraduate thesis — Harokopio University, 2022.

Original application development: 2022.

Self-hosted portfolio deployment: 2026.
