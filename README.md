# Hybrid Identity Lab

An enterprise-style infrastructure learning portfolio documenting the design, deployment, operation, and security of a hybrid Microsoft identity environment.

## Purpose

This repository demonstrates practical IT administration and systems engineering skills through controlled builds, operational runbooks, troubleshooting records, and evidence-based progress tracking.

## Scope

The lab spans:

- On-premises: VMware Workstation, Windows Server 2022, AD DS, DNS, DHCP, Group Policy, and Windows clients
- Cloud: Microsoft Azure and Ubuntu
- Connectivity: Tailscale VPN
- Planned hybrid services: Microsoft Entra ID, Microsoft Entra Connect, Microsoft 365, Intune, Conditional Access, and MFA

Production credentials, tenant identifiers, public IP addresses, recovery material, and other secrets must never be committed.

## Current status

**Phase:** Hybrid identity design and synchronization planning
**Last reviewed:** 2026-06-19

| Workstream | Status | Evidence |
|---|---|---|
| AD DS, OU, users, and groups | Complete | [Current-state architecture](docs/architecture/current-state.md) |
| DNS and DHCP | Complete | [Build guide index](docs/build-guides/README.md) |
| Group Policy experiments | Complete | [Group Policy knowledge base](docs/knowledge-base/group-policy/README.md) |
| Azure VM and Tailscale | Complete | [Current-state architecture](docs/architecture/current-state.md) |
| Entra ID and hybrid design | In progress | [Target-state architecture](docs/architecture/target-state.md) |
| Entra Connect and synchronization | Planned | [Roadmap](docs/project/roadmap.md) |
| Microsoft 365, Intune, and security controls | Planned | [Roadmap](docs/project/roadmap.md) |

See the [project status](docs/project/status.md) for current tasks, risks, and next actions.

## Architecture

```mermaid
flowchart LR
    subgraph LAB["Local VMware Lab"]
        DC["Windows Server 2022\nAD DS / DNS / DHCP"]
        CLIENT["Windows Client"]
        SYNC["Entra Connect\nPlanned"]
        CLIENT --> DC
        DC --> SYNC
    end
    subgraph CLOUD["Microsoft Cloud"]
        ENTRA["Microsoft Entra ID"]
        M365["Microsoft 365"]
        INTUNE["Microsoft Intune"]
        AZURE["Azure Ubuntu VM"]
        ENTRA --> M365
        ENTRA --> INTUNE
    end
    SYNC -->|"Password Hash Sync"| ENTRA
    LAB <-->|"Tailscale VPN"| AZURE
```

Detailed designs live in [docs/architecture](docs/architecture/README.md). Diagrams are conceptual until their validation status is recorded in the associated architecture decision or build guide.

## Repository map

| Area | Purpose |
|---|---|
| [Architecture](docs/architecture/README.md) | Current state, target state, decisions, dependencies, and data flows |
| [Build guides](docs/build-guides/README.md) | Tested, sequential implementation procedures |
| [Runbooks](docs/runbooks/README.md) | Repeatable operational and recovery procedures |
| [Troubleshooting](docs/troubleshooting/README.md) | Symptom, diagnosis, resolution, and prevention records |
| [Knowledge base](docs/knowledge-base/README.md) | Technology concepts, commands, and field notes by domain |
| [Project tracking](docs/project/README.md) | Status, roadmap, weekly/monthly goals, and milestones |
| [Changes](docs/changes/CHANGELOG.md) | Human-readable record of significant lab changes |
| [Lessons learned](docs/lessons-learned/README.md) | Retrospectives and reusable insights |
| [Governance](docs/governance/README.md) | Documentation, naming, change, and security standards |
| [Templates](docs/templates/README.md) | Reusable professional document skeletons |

## Prerequisites

- A workstation capable of running VMware Workstation and the required virtual machines
- Windows Server 2022 and Windows client installation media with appropriate evaluation or lab licensing
- An Azure subscription and Microsoft Entra tenant
- Administrative access scoped to the lab
- Git and a Markdown editor

## Configuration approach

1. Design the change and record assumptions.
2. Open a tracked work item using an issue template.
3. Document prerequisites, implementation, rollback, and validation.
4. Execute in the lab and capture sanitized evidence.
5. Update status, changelog, and lessons learned.
6. Submit the change through a pull request where practical.

## Validation

Repository quality checks should confirm:

- All Markdown links resolve.
- Technical guides include expected results and rollback guidance.
- Commands and screenshots contain no secrets or unique tenant data.
- Status, roadmap, and changelog agree.
- Completed tasks link to reproducible documentation or sanitized evidence.

## Troubleshooting

Start with the [troubleshooting index](docs/troubleshooting/README.md). Record new incidents with the [troubleshooting template](docs/troubleshooting/template.md), then promote durable findings into the relevant knowledge-base article or runbook.

## References

- [Microsoft Learn](https://learn.microsoft.com/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

## Portfolio outcomes

This project is intended to show progression from IT administration through systems, cloud, and security administration. The emphasis is not only on making services work, but on designing safely, validating objectively, documenting clearly, and operating repeatably.
