# Current-State Architecture

| Field | Value |
|---|---|
| Document owner | Lab Administrator |
| Status | Draft |
| Version | 0.1.0 |
| Last reviewed | 2026-06-19 |
| Next review | 2026-07-19 |
| Related change | Initial repository baseline |

## Purpose

Record the implemented lab environment as the baseline for hybrid identity design.

## Scope

VMware-hosted Windows infrastructure, an Azure Ubuntu VM, and Tailscale connectivity. Entra synchronization is not yet implemented.

## Prerequisites

Access to the lab hypervisor, Windows administrative credentials, Azure access, and Tailscale administration.

## Architecture

| Layer | Implemented components | State |
|---|---|---|
| Virtualization | VMware Workstation | Operational |
| Identity | Windows Server 2022 AD DS, OUs, users, groups | Operational |
| Core network services | AD-integrated DNS and DHCP | Operational |
| Endpoint | Domain-connected Windows client | Operational |
| Policy | Group Policy experiments | Operational / iterative |
| Cloud compute | Azure Ubuntu VM | Operational |
| Connectivity | Tailscale VPN | Operational |
| Cloud identity | Microsoft Entra ID research | Design phase |

## Configuration

Detailed values are intentionally maintained in component build guides. Hostnames, address ranges, domain names, and identifiers must use sanitized values in this public portfolio.

## Validation

- Confirm the domain controller advertises AD DS and DNS services.
- Confirm DHCP provides the intended scope options to the Windows client.
- Confirm the client resolves internal records and authenticates to the domain.
- Confirm Tailscale connectivity between authorized lab nodes.
- Confirm Azure VM administrative access uses the approved secure path.

## Troubleshooting

Use the [troubleshooting index](../troubleshooting/README.md). Capture baseline failures as separate records rather than expanding this overview.

## Security considerations

The current environment is a lab. Administrative accounts, cloud identities, network access, snapshots, and logs still require least privilege and safe handling.

## Rollback

Restore the last known-good VM snapshot or component configuration only after recording the failure and checking for downstream identity effects.

## References

- [AD DS documentation](https://learn.microsoft.com/windows-server/identity/ad-ds/)
- [Tailscale documentation](https://tailscale.com/kb)

## Revision history

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1.0 | 2026-06-19 | Lab Administrator | Initial baseline |
