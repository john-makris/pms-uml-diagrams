# University Management System — UML & Architecture Diagrams

This repository contains the UML and Entity Relationship diagrams accompanying the undergraduate thesis originally titled *Presence Management System (PMS)*, developed by Ioannis Makris (2022) at Harokopio University.

The project is presented as the **University Management System (UMS)** in the developer's portfolio, while preserving its original academic identity.

The repository also includes the deployment architecture of **FlexUMS**, the self-hosted portfolio demonstration environment established in 2026.

## Language Versions

This branch contains the author-approved English presentation edition of the diagrams. Some diagrams were redrawn and may differ structurally from the originals; this edition is not a verified exact translation or a specification of current runtime behavior.

[Click here to view the original Greek version.](https://github.com/john-makris/pms-uml-diagrams/tree/main)

## Academic Thesis

- [Original Greek undergraduate thesis — ESTIA](https://estia.hua.gr/entities/publication/bf2f541a-8769-47b6-bfca-577a2e667701)
- [English undergraduate thesis (PDF)](thesis/Ioannis_Makris_Thesis_English.pdf)

The English thesis is the author-approved presentation edition. Some UML/ERD diagrams were redrawn and may differ structurally from the originals.

## Academic Diagrams — 2022

The following diagrams document the design, structure, behavior, and data model of the original application, as presented in the English edition.

### Use Case Diagram

📁 [Use Case Diagram](Use%20Case%20Diagram/)

- [UML-01 — Use Case Diagram](Use%20Case%20Diagram/UML-01%20-%20Use%20Case%20Diagram.png)

### Class Diagram

📁 [Class Diagram](Class%20Diagram/)

- [UML-02 — Class Diagram](Class%20Diagram/UML-02%20-%20Class%20Diagram.png)

### Activity Diagrams

📁 [Activity Diagrams](Activity%20Diagrams/)

- [UML-03 — Create Course Schedule](Activity%20Diagrams/UML-03%20-%20Create%20Course%20Schedule.png)
- [UML-04 — Create Students](Activity%20Diagrams/UML-04%20-%20Create%20Students.png)
- [UML-05 — Edit Student Groups](Activity%20Diagrams/UML-05%20-%20Edit%20Student%20Groups.png)
- [UML-06 — View Student List by Group](Activity%20Diagrams/UML-06%20-%20View%20Student%20List%20by%20Group.png)
- [UML-07 — Add Student to Group](Activity%20Diagrams/UML-07%20-%20Add%20Student%20to%20Group.png)
- [UML-08 — Remove Student from Group](Activity%20Diagrams/UML-08%20-%20Remove%20Student%20from%20Group.png)
- [UML-09 — Student Group Enrollment and Withdrawal](Activity%20Diagrams/UML-09%20-%20Student%20Group%20Enrollment%20and%20Withdrawal.png)
- [UML-10 — Create Lecture Session](Activity%20Diagrams/UML-10%20-%20Create%20Lecture%20Session.png)
- [UML-11 — Edit Current Lecture Session](Activity%20Diagrams/UML-11%20-%20Edit%20Current%20Lecture%20Session.png)
- [UML-12 — Declare Attendance at a Current Lecture](Activity%20Diagrams/UML-12%20-%20Declare%20Attendance%20at%20a%20Current%20Lecture.png)
- [UML-13 — Edit Attendance](Activity%20Diagrams/UML-13%20-%20Edit%20Attendance.png)
- [UML-14 — Create Absence Justification Request](Activity%20Diagrams/UML-14%20-%20Create%20Absence%20Justification%20Request.png)
- [UML-15 — Assess Absence Justification Request](Activity%20Diagrams/UML-15%20-%20Assess%20Absence%20Justification%20Request.png)

### Sequence Diagrams

📁 [Sequence Diagrams](Sequence%20Diagrams/)

- [UML-16 — User Login and Access to Services](Sequence%20Diagrams/UML-16%20-%20User%20Login%20and%20Access%20to%20Services.png)
- [UML-17 — Teacher Registration and Activation](Sequence%20Diagrams/UML-17%20-%20Teacher%20Registration%20and%20Activation.png)
- [UML-18 — Create Groups and Enroll or Withdraw a Student](Sequence%20Diagrams/UML-18%20-%20Create%20Groups%20and%20Enroll%20or%20Withdraw%20a%20Student.png)
- [UML-19 — Creating and Declaring Attendance](Sequence%20Diagrams/UML-19%20-%20Creating%20and%20Declaring%20Attendance.png)
- [UML-20 — Edit Attendance](Sequence%20Diagrams/UML-20%20-%20Edit%20Attendance.png)
- [UML-21 — Excuse Absence](Sequence%20Diagrams/UML-21%20-%20Excuse%20Absence.png)

### State Machine Diagrams

📁 [State Machine Diagrams](State%20Machine%20Diagrams/)

- [UML-22 — Attendance](State%20Machine%20Diagrams/UML-22%20-%20Attendance.png)
- [UML-23 — Absence Justification Request](State%20Machine%20Diagrams/UML-23%20-%20Absence%20Justification%20Request.png)

### Entity Relationship Diagram

📁 [Entity Relationship Diagram](Entity%20Relationship%20Diagram/)

- [ERD-01 — Entity Relationship Diagram](Entity%20Relationship%20Diagram/ERD-01%20-%20Entity%20Relationship%20Diagram.png)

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
