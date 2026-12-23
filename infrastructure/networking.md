# Network Infrastructure

## Overview

The homelab uses a combination of router-based connectivity, AdGuard Home for DNS and DHCP, UFW for host-level firewall enforcement, Tailscale for remote access, and Caddy as a reverse proxy.

This document covers the configuration and administration of these networking components.

## 1. Network Configuration

The home router provides the primary connection between the local network and the internet.

AdGuard Home handles local DHCP and DNS services.

### DHCP

- DHCP is managed by AdGuard Home rather than the router.
- The DHCP address pool is configured within AdGuard Home.
- Devices receive network configuration through DHCP.
- Static addressing and reservations are managed separately where required.

### DNS

AdGuard Home provides DNS resolution and filtering for the network.

Configured filtering lists include:

- HaGeZi Pro++
- Samsung Tracker
- AdGuard DNS
- Dandelion Sprout

DNS filtering helps block unwanted domains, trackers, and other known undesirable destinations.

## 2. Firewall Configuration

UFW provides host-level firewall management on the primary Docker host.

### Default Policies

The current UFW configuration uses the following defaults:

| Setting | Configuration |
|---|---|
| Firewall | Enabled |
| Logging | Low |
| Incoming traffic | Denied |
| Outgoing traffic | Allowed |
| Routed traffic | Denied |

### UFW Rules

The following summarizes the configured rules:

| Interface | Source | Traffic | Action | Purpose |
|---|---|---|---|---|
| LAN interface | Trusted LAN | All incoming | Allow | Permit trusted local network access |
| Tailscale interface | Tailnet | All incoming | Allow | Permit remote tailnet access |
| LAN interface | Any source | UDP 41641 | Allow | Tailscale connectivity |
| LAN interface | Trusted LAN | UDP 67 | Allow | AdGuard DHCP |
| LAN interface | DHCP discovery | UDP 67 | Allow | DHCP discovery |
| Docker bridge networks | Configured container subnets | TCP 8096 | Allow | Jellyfin connectivity |
| Docker bridge networks | Configured container subnets | Forwarded traffic | Allow | Permit selected Docker network forwarding |

### Docker Firewall Integration

Docker manages its own networking and firewall rules. Published container ports can interact with firewall policies differently from ordinary host services.

The `DOCKER-USER` chain provides an additional filtering point for forwarded traffic before Docker's own forwarding decisions.

The current configuration includes the following rules:

| Order | Traffic | Action | Purpose |
|---|---|---|---|
| 1 | TCP 80 to Caddy | Accept | Permit HTTP traffic |
| 2 | TCP 443 to Caddy | Accept | Permit HTTPS traffic |
| 3 | UDP 443 to Caddy | Accept | Permit HTTP/3 traffic |
| 4 | TCP 8089 from authorized LAN host to Splunk | Accept | Permit authorized Splunk management access |
| 5 | Other traffic targeting the published Splunk TCP 8089 port | Drop | Restrict Splunk management access |
| 6 | Related and established connections | Accept | Preserve existing connections |
| 7 | Non-LAN traffic arriving through the LAN interface | Drop | Restrict other forwarded traffic |
| 8 | Remaining unmatched traffic | Return | Continue processing through Docker's firewall rules |

Rule ordering is important. Earlier matching rules take precedence over later rules.

The Caddy accept rules currently do not restrict source addresses at this filtering point. Upstream router configuration and other network controls therefore remain relevant to determining external accessibility.

### Splunk Management Restrictions

Splunk management access on TCP 8089 is restricted through Docker firewall rules.

- One explicitly authorized LAN host is permitted to access the management port.
- Other traffic targeting the published management port is dropped.
- Connection tracking identifies the original destination and port after Docker address translation.

This provides an additional layer of access control for Splunk management.

## 3. Remote Access

Tailscale provides secure remote connectivity to the homelab.

It allows authorized devices to communicate across the private tailnet without requiring direct public exposure of every hosted service.

Tailscale is used for:

- Remote administration.
- Accessing internal services while away from home.
- Connecting trusted devices to the homelab.
- Accessing services intentionally restricted to home-network and tailnet access.

The host firewall explicitly permits incoming traffic through the Tailscale interface.

## 4. Reverse Proxy

Caddy provides reverse proxy functionality for hosted applications.

Instead of requiring users to remember individual service ports, Caddy routes requests to the appropriate backend service.

Configured reverse proxy destinations include:

- Immich
- Nextcloud
- Vaultwarden
- Message Crate
- Homepage
- Grafana
- Jellyfin

### Access Restrictions

Not every application is intended to be publicly accessible.

Jellyfin is intentionally restricted to home-network and Tailscale access rather than being exposed through the Cloudflare Tunnel.

Access restrictions are maintained according to each application's requirements.

## 5. Network Administration

The following commands are useful for inspecting and troubleshooting network configuration.

| Command | Purpose |
|---|---|
| `ip addr` | Inspect network interfaces and assigned addresses |
| `ip route` | Inspect routing configuration |
| `ip link` | Inspect interface status |
| `sudo ufw status verbose` | Review UFW policies and rules |
| `sudo ufw status numbered` | Review numbered UFW rules |
| `sudo iptables -L DOCKER-USER -n -v` | Inspect Docker firewall rules and packet counters |
| `sudo iptables -S DOCKER-USER` | Display Docker firewall rules in command format |
| `tailscale status` | Review tailnet connectivity |
| `tailscale ip` | Display Tailscale addresses |
| `ss -tulpn` | Identify listening services and ports |
| `resolvectl status` | Inspect DNS resolver configuration |
| `nslookup <domain>` | Test DNS resolution |

## 6. Troubleshooting

When investigating network connectivity issues, troubleshooting generally follows this sequence:

1. **Verify connectivity:** Confirm the affected host has an active network connection.
2. **Check addressing:** Inspect the network interface and routing table.
3. **Test DNS:** Determine whether the hostname resolves correctly.
4. **Inspect firewall rules:** Check UFW and Docker firewall policies for blocked traffic.
5. **Verify service availability:** Confirm the destination service is running and listening on the expected port.
6. **Check reverse proxy routing:** Verify Caddy can reach the backend application.
7. **Check remote connectivity:** Inspect Tailscale status when accessing services remotely.

## Related Documentation

- `inventory/network.md` — Network components and assigned network information.
- `architecture/network.md` — Network topology and traffic flow.
- `infrastructure/docker.md` — Docker networking and container configuration.
- `infrastructure/proxmox.md` — Virtual networking and hypervisor configuration.
- `operations/troubleshooting.md` — Operational troubleshooting procedures.
