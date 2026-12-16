# Network Architecture
>Last Reviewed: December 15, 2026
## 1. Purpose

This document describes the network architecture of the homelab, including LAN connectivity, remote access, DNS, reverse proxy routing, and communication between infrastructure hosts.

The network is designed to provide reliable connectivity between services while keeping most applications accessible only through the local network or private remote access.

## 2. Network Overview

The homelab operates on a private IPv4 LAN.

| Property | Configuration |
|---|---|
| LAN subnet | `192.168.1.0/24` |
| Gateway | Fios G3100 router |
| DNS and DHCP | AdGuard Home |
| DHCP range | `<DHCP_RANGE` |
| Remote connectivity | Tailscale |
| Reverse proxy | Caddy |
| External application access | Cloudflare Tunnel |

The two Proxmox hosts and their guests communicate over the LAN. Tailscale provides private connectivity when accessing the environment remotely.

## 3. Network Hosts

| Host | IP Address | Role |
|---|---|---|
| `melchior` | `<PROXMOX_PRIMARY_IP` | Proxmox host |
| `docker-main` | `DOCKER_MAIN_VM_IP` | Primary application VM |
| `balthasar` | `PROXMOX_SECONDARY_IP` | Proxmox host and NUT server |
| `ollama` | `<OLLAMA_VM_IP>` | AI VM and NFS server |
| `monitoring` | `<MONITORING_VM_IP>` | Monitoring LXC |
| `uptime-kuma` | `<UPTIME_KUMA_IP>` | Uptime-kuma |

Additional devices and services connect through the same LAN.

## 4. Network Diagram

![Homelab Network Topology](diagrams/network-topology.png)

> Diagram to be created in draw.io. It should show the router, AdGuard Home, Proxmox hosts, guests, Tailscale, Caddy, Cloudflare Tunnel, and NFS connections.

## 5. DNS and DHCP

AdGuard Home runs on `docker-main` using Docker host networking.

Its responsibilities include:

- Providing DNS resolution for LAN clients.
- Filtering DNS requests using configured blocklists.
- Providing DHCP services for the LAN.
- Managing address assignments within the configured DHCP range.

Configured filtering lists include HaGeZi Pro++, AdGuard DNS, Samsung Tracker, and Dandelion Sprout.

## 6. Remote Access

### Tailscale

Tailscale provides private remote connectivity between authorized devices and homelab hosts.

It allows access to internal services without requiring those services to be directly exposed to the public internet.

Tailscale is used for:
- Remote administration of Proxmox hosts.
- Access to internal applications.
- Private connectivity between supported devices.
- Remote access to services that are not intended for public exposure.

### Cloudflare Tunnel

Cloudflare Tunnel provides external access to Nextcloud.

The tunnel runs through the `cloudflared` container on `docker-main` and forwards traffic to the Nextcloud service.

The tunnel establishes outbound connectivity, avoiding the need to forward incoming router ports for this application.

## 7. Reverse Proxy Architecture

Caddy runs on `docker-main` and provides reverse proxy routing for selected applications.

| Application | Backend |
|---|---|
| Immich | `<DOCKER_MAIN_VM_IP>:2283` |
| Message Crate | `<DOCKER_MAIN_VM_IP>:8080` |
| Homepage | `<DOCKER_MAIN_VM_IP>:3002` |
| Grafana | `MONITORING_VM_IP:3000` |
| Jellyfin | `<DOCKER_MAIN_VM_IP>:8096` |
| Vaultwarden | Internal Docker service, port 80 |

Caddy listens on ports 80 and 443.

Jellyfin uses Caddy's internal TLS configuration. Nextcloud is accessed through Cloudflare Tunnel rather than Caddy.

Router port forwards for Caddy's HTTP and HTTPS ports have been removed. Caddy remains available on the local host network.

## 8. Inter-Host Connectivity

Several infrastructure services communicate across the LAN.

| Source | Destination | Protocol / Port | Purpose |
|---|---|---|---|
| `docker-main` | `ollama` | NFS TCP 2049 | Shared storage |
| `docker-main` | `ollama` | TCP 11434 | Local AI API |
| `docker-main` | `monitoring` | TCP 3000 | Grafana access |
| `melchior` | `balthasar` | NUT TCP 3493 | UPS monitoring |
| Tailscale devices | Homelab hosts | Tailscale | Private remote access |

NFS exports on `ollama` provide shared storage to `docker-main`, including Jellyfin media and Samsung storage.

## 9. Firewall and Access Boundaries

The network uses multiple layers of access control:

- Router port forwarding is not configured for Caddy's HTTP and HTTPS ports.
- Tailscale provides private remote access.
- UFW is enabled on `docker-main`.
- Docker-specific firewall rules are used to restrict selected published ports.
- Splunk HEC is bound to localhost on `docker-main`.
- Splunk API access on port 8089 has additional source restrictions.

### Intended Access Policy

| Service Category | Intended Access |
|---|---|
| Nextcloud | External access through Cloudflare Tunnel |
| Personal applications | LAN and Tailscale |
| Administration interfaces | Restricted to authorized network access |
| AI and infrastructure services | Internal network access |

**Security considerations:**

- Docker-published ports may bypass ordinary UFW filtering depending on firewall rules.
- Some containers publish ports on both IPv4 and IPv6 interfaces.
- IPv6 firewall exposure has not yet been fully reviewed.
- Router port-forward removal does not, by itself, establish that all services are inaccessible externally.

These areas should be reviewed before considering the network fully restricted.

## 10. Related Documentation

- [`overview.md`](overview.md) — Overall homelab architecture.
- [`compute.md`](compute.md) — Proxmox hosts, VMs, and containers.
- [`storage.md`](storage.md) — NFS and storage architecture.
- [`../inventory/network.md`](../inventory/network.md) — Network configuration inventory.
- [`../inventory/services.md`](../inventory/services.md) — Service inventory.
- [`../infrastructure/proxmox.md`](../infrastructure/proxmox.md) — Proxmox administration.
- [`../infrastructure/ups.md`](../infrastructure/ups.md) — UPS and shutdown coordination.
