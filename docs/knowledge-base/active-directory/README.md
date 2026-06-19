# Active Directory Knowledge Base

## Purpose

Index reusable knowledge about Active Directory Domain Services (AD DS).

## Scope

Forests, domains, domain controllers, replication, sites, OUs, identities, groups, authentication, time, and directory health.

## Prerequisites

Windows Server, DNS, Kerberos, LDAP, identity lifecycle, and least-privilege fundamentals.

## Architecture

AD DS is the current authoritative directory for lab identities and the planned source for controlled synchronization to Microsoft Entra ID.

## Configuration

Candidate articles include OU delegation, group strategy, service accounts, replication health, UPN readiness, and identity matching.

## Validation

Use directory health, replication, DNS, authentication, authorization, and event-log evidence appropriate to the change.

## Troubleshooting

Check DNS and time before treating an authentication symptom as a directory failure.

## Security considerations

Protect privileged groups, domain controllers, administrative paths, backups, and synchronization infrastructure.

## Rollback

Avoid treating object deletion or VM snapshot reversion as a routine directory rollback; document replication and authoritative recovery implications.

## References

- [AD DS documentation](https://learn.microsoft.com/windows-server/identity/ad-ds/)
