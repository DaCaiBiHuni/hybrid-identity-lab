# Project Roadmap

## Purpose

Sequence learning and implementation into measurable phases with entry and exit criteria.

## Scope

The complete path from the existing on-premises lab through hybrid identity, management, and security hardening.

## Roadmap

| Phase | Outcome | Key deliverables | Exit criteria | State |
|---|---|---|---|---|
| 1. Foundation | Operational Windows domain and network services | AD DS, DNS, DHCP, OU, identities, GPO | Client authenticates and core services validate | Complete |
| 2. Cloud connectivity | Secure lab-to-cloud reachability | Azure Ubuntu VM, Tailscale | Authorized nodes communicate over defined path | Complete |
| 3. Hybrid design | Approved synchronization architecture | Current/target diagrams, ADRs, risk and rollback plan | Scope, ownership, and tests are documented | In progress |
| 4. Identity pilot | Controlled directory synchronization | Entra Connect, pilot OU, Password Hash Sync | Pilot identities synchronize and authenticate correctly | Planned |
| 5. Device integration | Hybrid device identity and management | Hybrid join, Intune pilot | Test device reaches intended join/compliance state | Planned |
| 6. Productivity | Microsoft 365 identity integration | Licensing, test workload, access model | Test user accesses assigned service securely | Planned |
| 7. Security controls | Layered identity and endpoint controls | MFA, Conditional Access, hardening, logging | Controls pass positive/negative tests without lockout | Planned |
| 8. Operations | Repeatable administration and recovery | Runbooks, monitoring, recovery tests, review cadence | Routine and failure scenarios are reproducible | Planned |

## Near-term backlog

- Complete Entra terminology and licensing research.
- Document identity source of authority and attribute mapping.
- Run AD DS health and UPN readiness checks.
- Draft Entra Connect build, validation, and rollback procedures.
- Define pilot users, groups, devices, and success measures.

## Future enhancements

- Infrastructure-as-code and configuration automation
- Centralized monitoring and alerting
- Privileged access workstation or tiered administration concepts
- Security incident simulation and evidence collection
- Cost, capacity, continuity, and lifecycle management
