# Homelab Project Roadmap

**Project:** RevChatham Homelab

**Document:** Homelab Project Roadmap

**Document Version:** 1.1.0

**Last Reviewed:** 2026-11-01

**Status:** Operational

---

# Vision

Build and maintain a production-inspired homelab that demonstrates practical experience with Linux administration, Docker, networking, reverse proxies, identity management, monitoring, documentation, backup and recovery, and infrastructure security.

The homelab serves three primary purposes:

- Hands-on learning
- IT portfolio development
- Long-term infrastructure experimentation

---

# Completed Milestones

## v0.1.0 — Core Infrastructure

### Objectives

- Install Proxmox
- Configure networking
- Deploy Ubuntu Server
- Deploy Docker
- Configure Cloudflare Tunnel

**Status:** Complete

---

## v0.2.0 — Production Services

### Objectives

Deploy and validate production services.

### Deliverables

- Homepage
- Pi-hole
- Authentik
- Portainer
- Grafana
- Prometheus
- Uptime Kuma
- Nginx Proxy Manager
- Portfolio Website

**Status:** Complete

---

## v0.3.0 — Repository Foundation

### Objectives

Establish repository structure and documentation standards.

### Deliverables

- GitHub repository
- Documentation framework
- Repository organization
- Engineering standards

**Status:** Complete

---

## v0.4.0 — Documentation Framework

### Objectives

Standardize service documentation.

### Deliverables

- README documentation
- Environment standards
- Audit templates
- Service documentation

**Status:** Complete

---

## v0.5.0 — Service Audit & Standardization

### Objectives

Audit every production service and standardize deployment documentation.

### Deliverables

- Service audit reports
- Standardized `.gitignore`
- Standardized `.env.example`
- Standardized Docker Compose files
- Configuration review

**Status:** Complete

---

## v0.6.0 — Backup, Restore, and Recovery Framework

### Objectives

Develop a complete operational recovery framework.

### Deliverables

- Backup Strategy
- Backup Inventory
- Backup Schedule
- Recovery Point Standard
- System Recovery Manual
- System Recovery Runbook
- Disaster Recovery Procedure
- Restore Procedures
- GitHub Backup Procedure
- Docker Backup Procedure
- Proxmox Backup Procedure
- Offsite Backup Procedure
- Recovery Point `RP-20260711-001`

**Status:** Complete

---

# Recently Completed Milestone

## v0.7.0 — Recovery Automation & CBART

### Objectives

Reduce manual administration while preserving approved operational standards.

### Deliverables

- Recovery Point automation
- CBART terminal application
- Backup automation
- Verification automation
- Repository quality assurance
- Infrastructure validation scripting

**Status:** Complete

---

# Completed Milestone

## v0.8.0 — Website v1, Portfolio & Documentation

### Objectives

Transform the operational homelab into a polished public portfolio and synchronize repository documentation with the deployed environment.

### Deliverables

#### Website v1

- Responsive public website
- Portfolio, resume, background, projects, and homelab presentation
- Responsive navigation and shared interaction standards
- Architecture and infrastructure relationship visuals
- Website v1 feature-freeze policy

#### Documentation

- Public-facing engineering and homelab documentation presentation
- Service and recovery documentation
- Incident and change documentation
- Repository documentation synchronization
- Changelog, roadmap, and Project Improvement Register reconciliation

#### Observability & Operations Added During the Milestone Window

- Grafana Loki centralized logging
- Grafana Alloy log collection
- PLA website traffic metrics
- Cloudflare traffic analytics collector and read API
- Analytics backup and restore procedures
- October Proxmox and Ubuntu Server IP migration documentation

Security work originally associated with this milestone was intentionally moved to v0.9.0 so Website v1 and documentation could close without expanding scope.

**Status:** Complete

---

# Current Milestone

## v0.9.0 — Security, Operations & NOC

### Objectives

Strengthen the security and operational maturity of the homelab while creating a centralized view of infrastructure health and administrative status.

### Security Deliverables

- Secrets review
- Host and service hardening review
- Authentication and access review
- External exposure review
- Cloudflare Tunnel and access review
- Docker security review
- Proxmox security review
- Patch-management policy
- Backup security review
- Disaster Recovery validation
- Security-event and alerting strategy
- Evaluate Wazuh deployment and either implement it or document the approved alternative / deferral

### Operations & NOC Deliverables

- Centralized NOC / operations view
- Grafana, Prometheus, Loki, Alloy, and Uptime Kuma integration
- PLA and Cloudflare analytics visibility
- Backup and Recovery Point status visibility
- Security-event visibility
- Proxmox and service-health visibility
- Additional Grafana operational dashboards
- Useful authenticated quick links and operational controls
- Separation between monitoring and privileged control
- API- or authentication-backed control paths rather than unsafe direct shell exposure

### Operational Polish

- Alerting review
- Documentation cleanup discovered during operations work
- Service-health consistency
- Maintenance and patching workflow
- Backup and recovery verification
- Operational dashboard refinement

**Status:** Current

---

# Future Milestones

## v1.0.0 — Initial Public Release

### Objectives

Publish the RevChatham Homelab as a complete, production-inspired portfolio project.

### Exit Criteria

- Documentation synchronized and release-ready
- Website v1 stable
- Security baseline established
- Recovery automation operational
- Repository standards finalized
- NOC / operations baseline established
- Public release ready

**Status:** Target

---

# Website v2 Backlog

Website v2 is intentionally separate from Website v1 maintenance.

Potential Website v2 work may include:

- New features
- Major visual redesigns
- New interaction patterns
- Optional presentation enhancements
- Additional portfolio experiences

Website v1 remains eligible for defect, compatibility, accessibility, and security patches.

---

# Future Projects

## Infrastructure as Code

- Docker Compose improvements
- Configuration templating

## Identity

- Additional OIDC integrations

## Monitoring

- Advanced dashboards
- Custom metrics

## Networking

- VLAN expansion
- Internal DNS improvements

## Security

- Wazuh
- CrowdSec
- Fail2Ban
- Vulnerability scanning

---

# Success Criteria

The project continues to evolve through milestone-based development.

Success is measured by:

- Operationally validated infrastructure
- Accurate and maintainable documentation
- Verified backup and recovery capability
- Secure, reproducible deployments
- Continuous improvement through documented standards
- Professional portfolio quality

---

Homelab Project Roadmap v1.1.0
