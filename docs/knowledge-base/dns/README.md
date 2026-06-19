# DNS Knowledge Base

## Purpose

Index name-resolution knowledge supporting AD DS and hybrid services.

## Scope

Zones, records, dynamic updates, forwarders, recursion, caching, client configuration, and diagnostics.

## Prerequisites

IP addressing, Windows Server, and the role of DNS in AD DS discovery.

## Architecture

AD-integrated DNS provides internal resolution and service discovery; external and cloud names require an explicit forwarding and resolution strategy.

## Configuration

Candidate articles include zone design, secure updates, forwarders, aging/scavenging, and diagnostic commands.

## Validation

Test authoritative records, service records, forward and reverse lookup where required, recursion policy, and client resolver settings.

## Troubleshooting

Record the queried name, resolver used, response code, authoritative source, cache state, and network path.

## Security considerations

Restrict zone transfer, prefer secure dynamic updates, protect administration, and monitor unexpected record changes.

## Rollback

Export or record changed zones and values before modification; verify AD replication considerations for integrated zones.

## References

- [Windows Server DNS documentation](https://learn.microsoft.com/windows-server/networking/dns/)
