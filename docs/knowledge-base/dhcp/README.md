# DHCP Knowledge Base

## Purpose

Index dynamic address allocation concepts and operating practices.

## Scope

Scopes, leases, reservations, exclusions, options, authorization, relay concepts, failover, and diagnostics.

## Prerequisites

IPv4 subnetting, DNS, default gateways, and Windows Server administration.

## Architecture

DHCP supplies approved client network parameters; DNS registration and domain discovery depend on correct options and integration.

## Configuration

Candidate articles include scope planning, option precedence, reservations, DNS updates, and lease analysis.

## Validation

Test new lease acquisition, renewal, option values, exclusion boundaries, DNS registration, and event logs.

## Troubleshooting

Check client state, broadcast/relay reachability, scope capacity, server authorization, conflicts, and option inheritance.

## Security considerations

Prevent rogue DHCP service, restrict management, monitor exhaustion, and avoid sensitive data in exported configurations.

## Rollback

Back up DHCP configuration before scope changes and define the client impact of reverting options or leases.

## References

- [Windows Server DHCP documentation](https://learn.microsoft.com/windows-server/networking/technologies/dhcp/)
