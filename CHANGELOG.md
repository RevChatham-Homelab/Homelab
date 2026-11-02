# Changelog

**Project:** RevChatham Homelab

**Document:** Project Changelog

**Document Version:** 1.1.0

**Last Reviewed:** 2026-11-01

**Status:** Operational

---

All notable changes to the **RevChatham Homelab** project are documented here.

This project follows the principles of **Semantic Versioning (SemVer)** and **Keep a Changelog**.

---

## [Unreleased]

### Planned

- Security baseline and hardening review
- Secrets and external-exposure review
- Cloudflare Tunnel and access review
- Docker and Proxmox security review
- Patch-management policy
- Backup security and disaster-recovery validation
- Security monitoring evaluation, including Wazuh or a documented alternative
- Centralized NOC / operations view
- Additional Grafana operational dashboards
- Operational polish and alerting improvements

---

## [0.8.0] - 2026-11-01

### Added

- Public portfolio website v1 and supporting portfolio content.
- Responsive architecture and infrastructure relationship visuals.
- Centralized logging with Grafana Loki and Grafana Alloy.
- PLA website traffic metrics using Nginx log-exporter data.
- Durable Cloudflare traffic analytics collection and read API.
- Cloudflare analytics backup, restore, and scheduled verification documentation.
- Formal infrastructure change documentation for the October Proxmox and Ubuntu Server IP migration.
- Additional operational incident documentation.

### Changed

- Updated Homepage service links following the October IP migration.
- Expanded observability documentation for Grafana, Loki, Alloy, PLA metrics, and Cloudflare analytics.
- Synchronized repository governance, roadmap, documentation indexes, and project-improvement status with the deployed environment.
- Reorganized superseded Docker backup documentation under `docs/archive/superseded/`.
- Declared Website v1 feature-frozen; future feature work is assigned to Website v2, while defects and compatibility fixes remain eligible for v1 patches.

### Fixed

- Corrected stale documentation references and milestone status.
- Corrected the documentation overview reference from the retired `troubleshooting` hierarchy to `incidents`.
- Corrected stale repository service, observability, and documentation-structure summaries.

### Completed

- Completed Milestone v0.8.0 — Website v1, Portfolio & Documentation.
- Closed Website v1 feature development.
- Established v0.9.0 — Security, Operations & NOC as the next active milestone.

---

## [0.7.0] - 2026-07-27

### Added

- Recovery Point automation framework
- CBART terminal application
- Automated verification framework
- Repository quality assurance tooling
- Infrastructure validation scripting

### Changed

- Standardized repository governance documents.
- Updated project roadmap for milestone progression.
- Refined README and repository structure.
- Expanded recovery automation documentation.

### Completed

- Completed Milestone v0.7.0 — Recovery Automation & CBART.

---

## [0.6.1] - 2026-07-16

### Added

- Created the Incident Documentation Framework.
- Added `INCIDENT_REPORT_STANDARD.md`.
- Added `INCIDENT_REPORT_TEMPLATE.md`.
- Added the `docs/incidents/` documentation hierarchy.
- Introduced standardized Incident IDs using the `IR-YYYYMMDD-###` format.

### Changed

- Renamed the `docs/troubleshooting/` directory to `docs/incidents/`.
- Standardized historical incident reports to the Incident Report Standard.
- Standardized repository headers and footers across governance and recovery documentation.
- Updated repository documentation to reference the Incident Documentation framework.
- Refined documentation governance by separating standards from templates.

---

## [0.6.0] - 2026-07-13

### Added

- Established the Backup, Restore, and Recovery Framework.
- Implemented the Recovery Point Standard v1.0.0.
- Created the System Recovery Manual (SRM-1.0.0).
- Created the System Recovery Runbook (SRB-1.0.0).
- Created standardized procedures for GitHub, Docker, Proxmox, Offsite, and Disaster Recovery.
- Created the Restore Procedures index.
- Created the first standardized Recovery Point (`RP-20260711-001`).
- Added Recovery Point templates and verification templates.
- Implemented Recovery Point verification using SHA-256 checksums.
- Integrated Proxmox VM backup documentation into the Recovery Point standard.

### Completed

- Completed Backup, Restore, and Recovery documentation for Milestone v0.6.0.
- Completed Recovery Point `RP-20260711-001`.
- Completed the initial Backup, Restore, and Recovery operational standard.

---

## [0.5.0] - 2026-07-11

### Added

- Service-specific `.gitignore` files for all production services.
- Standardized `README.md` documentation for all production services.
- Standardized `.env.example` files using Environment Standard v1.0.
- Completed Prometheus service documentation.
- Completed Portainer service documentation.
- Completed Uptime Kuma service documentation.
- Completed Nginx Proxy Manager service documentation.
- Added `SERVICE_REVIEW_CHECKLIST.md` to document the repository review process.

### Audited

- Grafana
- Prometheus
- Portainer
- Uptime Kuma
- Nginx Proxy Manager

### Standardized

- Docker Compose files validated against production deployments.
- Service documentation aligned with README Template v1.0.
- Service audits aligned with Audit Template v1.0.
- Environment files aligned with Environment Standard v1.0.
- Repository layout reviewed for consistency across all production services.

### Fixed

- Corrected Docker Compose issues discovered during repository review.
- Corrected missing repository `.gitignore` files.
- Corrected documentation inconsistencies identified during the service review process.
- Corrected Markdown formatting issues discovered during audit validation.

---

## [0.4.0] - 2026-07-06

### Added

- GitHub repository
- SSH authentication for Git
- Documentation framework

### Audited

- Homepage
- Pi-hole
- Authentik

### Standardized

- Environment variable templates (.env.example)
- Service README format
- Audit report format

---

## [0.3.0]

### Added

- Homepage
- Pi-hole
- Authentik
- Grafana
- Prometheus
- Uptime Kuma
- Nginx Proxy Manager
- Portfolio Website

---

## [0.2.0]

### Added

- Docker Engine
- Docker Compose
- Shared Docker network

---

## [0.1.0]

### Added

- Proxmox VE
- Ubuntu Server VM
- Initial networking


Project Changelog v1.1.0
