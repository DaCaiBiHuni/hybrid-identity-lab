# Target-State Hybrid Identity Architecture

| Field | Value |
|---|---|
| Document owner | Lab Administrator |
| Status | Draft |
| Version | 0.1.0 |
| Last reviewed | 2026-06-19 |
| Next review | 2026-07-19 |
| Related change | Hybrid identity design phase |

## Purpose

Define the intended hybrid identity, endpoint management, and security outcome for the lab.

## Scope

AD DS integration with Microsoft Entra ID, Microsoft 365, Intune, and layered identity controls.

## Prerequisites

- Verified custom domain and Entra tenant design
- Supported AD DS forest/domain health and routable name strategy
- Synchronization scope and source-of-authority decisions
- Dedicated Entra Connect host and least-privilege accounts
- Break-glass and rollback plan
- Licensing review for planned cloud features

## Architecture

The intended flow uses AD DS as the initial source of authority for synchronized identities. Microsoft Entra Connect will synchronize a controlled OU scope using Password Hash Synchronization. Selected Windows devices will progress toward hybrid join, Intune enrollment, and policy-based access.

Key trust boundaries are the local domain, the synchronization server, the Entra tenant, managed endpoints, and remote administration paths.

## Configuration

Planned sequence:

1. Confirm tenant, domain, identity naming, and break-glass design.
2. Assess AD DS health and remediate synchronization blockers.
3. Pilot Entra Connect with limited OU scope and staging safeguards.
4. Validate identity matching, Password Hash Sync, and recovery.
5. Pilot hybrid join and Intune enrollment with test devices.
6. Introduce MFA and Conditional Access in report-only or pilot scope.
7. Expand only after measurable success criteria are met.

## Validation

- Test users synchronize once without duplicates or unexpected attribute changes.
- Password Hash Sync health and sign-in behavior meet the test plan.
- Pilot devices reach the expected join and management state.
- Emergency access remains available and excluded only where justified.
- Audit and sign-in logs provide sufficient evidence.

## Troubleshooting

Prioritize AD DS health, name/UPN alignment, connector scope, synchronization logs, and Entra sign-in diagnostics. Record each confirmed failure in the troubleshooting section.

## Security considerations

Protect the synchronization server as a high-value identity system. Use least privilege, separate administrative identities, MFA, emergency access accounts, staged policy deployment, logging, and documented recovery.

## Rollback

Disable or stage synchronization according to the approved change plan; do not delete cloud identities as an ad hoc rollback. Preserve logs and confirm the source of authority before remediation.

## References

- [Microsoft Entra hybrid identity documentation](https://learn.microsoft.com/entra/identity/hybrid/)
- [Microsoft Entra Connect Sync](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-azure-ad-connect)
- [Conditional Access](https://learn.microsoft.com/entra/identity/conditional-access/overview)

## Revision history

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1.0 | 2026-06-19 | Lab Administrator | Initial target state |
