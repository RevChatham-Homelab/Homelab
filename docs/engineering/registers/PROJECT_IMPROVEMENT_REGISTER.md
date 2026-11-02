# Project Improvement Register

**Project:** RevChatham Homelab

**Document:** Project Improvement Register

**Document Version:** 1.1.0

**Document Owner:** RevChatham

**Last Reviewed:** 2026-11-01

**Status:** Operational

---

# Purpose

The Project Improvement Register (PIR) serves as the authoritative record of engineering improvements that have been reviewed, approved, and accepted for future implementation.

The register provides engineering traceability between ideas, milestone planning, implementation, repository audits, and completed work throughout the lifecycle of the RevChatham Homelab.

The PIR ensures improvements are evaluated, prioritized, and implemented in a controlled and repeatable manner.

---

# Scope

The Project Improvement Register includes:

- Approved engineering improvements
- Infrastructure enhancements
- Documentation improvements
- Operational improvements
- Security improvements
- Automation initiatives
- Repository improvements

The register intentionally excludes:

- Draft proposals that have not been approved
- Experimental ideas
- Daily operational tasks
- Incident records
- Recovery Point records

---

# Engineering Workflow

Engineering improvements follow the lifecycle below.

```text
Idea
    │
    ▼
Draft Proposal
    │
    ▼
Engineering Review
    │
    ▼
Project Improvement Register
    │
    ▼
Milestone Charter
    │
    ▼
Implementation
    │
    ▼
Repository Audit
    │
    ▼
CHANGELOG
```

---

# Improvement Register

| ID | Improvement | Milestone | Status | Completed / Disposition |
|----|-------------|-----------|--------|-------------------------|
| PIR-001 | Operational Automation Framework | v0.7.0 | Completed | 2026-07-27 |
| PIR-002 | Operational 3-2-1 Backup Implementation | v0.7.0 | Completed | 2026-07-27 |
| PIR-003 | Backup Standards Refinement | v0.7.0 | Completed | 2026-07-27 |
| PIR-004 | Deploy Dozzle | v0.7.0 | Superseded | Centralized logging standardized on Grafana Loki and Grafana Alloy |
| PIR-005 | Deploy Grafana Loki | v0.8.0 | Completed | 2026-08-09 |
| PIR-006 | Deploy Grafana Alloy | v0.8.0 | Completed | 2026-08-09 |
| PIR-007 | Additional Grafana Dashboards | v0.9.0 | Deferred | Moved to Security, Operations & NOC |
| PIR-008 | README v1.1 Standardization | v0.8.0 | Completed | 2026-11-01 |
| PIR-009 | Portfolio Website Development | v0.8.0 | Completed | 2026-11-01 |
| PIR-010 | Architecture Diagrams | v0.8.0 | Completed | 2026-11-01 |
| PIR-011 | Docker Network Diagrams | v0.8.0 | Superseded | Integrated Website v1 architecture / infrastructure relationship presentation |
| PIR-012 | Authentication Flow Diagrams | v0.8.0 | Superseded | Integrated Website v1 architecture / infrastructure relationship presentation |
| PIR-013 | Reverse Proxy Architecture Diagram | v0.8.0 | Superseded | Integrated Website v1 architecture / infrastructure relationship presentation |
| PIR-014 | PROJECT_RETROSPECTIVE.md | v1.0.0 | Planned | — |

---

# Status Definitions

| Status | Meaning |
|--------|---------|
| Planned | Approved for a future milestone. |
| In Progress | Currently being implemented. |
| Completed | Successfully implemented and verified. |
| Deferred | Approved but intentionally postponed to a later milestone. |
| Superseded | Replaced by another implementation or integrated deliverable that fulfills the original intent. |
| Cancelled | Removed from future consideration without a replacement implementation. |

---

# Register Management

The Project Improvement Register is reviewed:

- At the beginning of every milestone.
- During repository engineering reviews.
- At milestone completion.
- Before major version releases.

Engineering improvements identified during an active milestone that are **not required** to complete the current milestone should be recorded in this register and deferred until milestone planning for a future release.

Completed and superseded improvements remain in this register to preserve project history, engineering traceability, and project decision history.

---

# Relationship to Other Documents

| Document | Purpose |
|----------|---------|
| [ROADMAP.md](../../ROADMAP.md) | Defines the long-term direction of the project. |
| [draft_proposals](../../draft_proposals/) | Records ideas awaiting engineering review. |
| [charters](../charters/) | Defines milestone objectives and deliverables. |
| [decisions](../../decisions/) | Records accepted Architecture Decision Records (ADRs) that guide the long-term architecture of the repository. |
| [CHANGELOG.md](../../../CHANGELOG.md) | Records completed work and milestone history. |

---

Project Improvement Register v1.1.0
