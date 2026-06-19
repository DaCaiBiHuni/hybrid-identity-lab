# Microsoft Azure Knowledge Base

## Purpose

Index reusable cloud administration knowledge for Azure resources.

## Scope

Subscriptions, resource groups, compute, network, identity, RBAC, logging, cost, governance, backup, and lifecycle operations.

## Prerequisites

Cloud concepts, Entra identity, IP networking, secure administration, and budget awareness.

## Architecture

The current cloud workload is an Ubuntu VM connected to authorized lab nodes through Tailscale. Future services must document Azure and Entra boundaries separately.

## Configuration

Candidate articles include resource organization, RBAC, NSGs, VM access, update management, monitoring, and cost controls.

## Validation

Validate resource state, access paths, effective permissions, network rules, monitoring, backup, and spend controls.

## Troubleshooting

Check Azure service health, activity logs, effective routes/security rules, identity/RBAC, guest OS, and private connectivity.

## Security considerations

Use MFA, least-privilege RBAC, no exposed management ports by default, logging, patching, encryption, and secret management.

## Rollback

Record resource dependencies and data persistence before deletion, redeployment, or snapshot restoration.

## References

- [Azure documentation](https://learn.microsoft.com/azure/)
