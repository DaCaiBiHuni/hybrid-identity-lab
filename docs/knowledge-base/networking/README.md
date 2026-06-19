# Networking Knowledge Base

## Purpose

Index foundational and hybrid network administration knowledge.

## Scope

OSI/TCP-IP models, addressing, routing, switching concepts, DNS, DHCP, firewalls, ports, VPNs, packet analysis, and cloud networking.

## Prerequisites

Binary/subnetting fundamentals and access to safe diagnostic tools.

## Architecture

The lab combines VMware virtual networks, Windows core services, Azure networking, and a Tailscale overlay. Each layer must be diagnosed independently.

## Configuration

Candidate articles include address plans, route selection, stateful filtering, MTU, NAT, Tailscale policy, and packet-capture workflow.

## Validation

Test name resolution, route and interface selection, port reachability, session establishment, return path, latency, and authorization.

## Troubleshooting

Use a layered path: local interface, addressing, gateway/route, name resolution, transport, firewall, authentication, then application.

## Security considerations

Minimize exposed services, segment administrative paths, document trust, restrict VPN policy, and sanitize captures.

## Rollback

Record previous routes, firewall rules, DNS settings, and access paths before network changes.

## References

- [Windows networking documentation](https://learn.microsoft.com/windows-server/networking/)
- [Tailscale documentation](https://tailscale.com/kb)
