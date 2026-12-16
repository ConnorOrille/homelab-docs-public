# Homelab Architecture Overview

Last reviewed: December 15, 2026

## 1. Purpose

This document provides a high-level overview of the homelab architecture, explaining how its physical hosts, virtual machines, containers, storage, and networking components work together.

The homelab is built around two Proxmox VE hosts, with workloads separated by purpose. The design prioritizes reliability, data preservation, service availability, and self-hosted applications.

Detailed hardware specifications, service inventories, and configuration procedures are documented separately.

## 2. Architecture Diagram

![Homelab Architecture](diagrams/homelab-overview.png)

> Diagram to be created in draw.io and maintained in `architecture/diagrams/`.

## 3. Physical Infrastructure

The homelab uses two physical Proxmox hosts.

| Host | Platform | Primary Responsibilities |
|---|---|---|
| `melchior` | Lenovo ThinkCentre M920q | Primary application hosting and monitoring |
| `balthasar` | HP ProBook 450 G6 | AI workloads, shared storage, UPS management, and availability monitoring |

Both hosts run Proxmox VE and provide virtualization for the homelab.

## 4. Compute Architecture

Workloads are distributed across virtual machines and LXC containers.

### melchior

| Workload | Type | Responsibilities |
|---|---|---|
| `docker-main` | VM 100 | Primary Docker environment, applications, media services, and logging |
| `monitoring` | LXC 200 | Grafana and Prometheus monitoring |

### balthasar

| Workload | Type | Responsibilities |
|---|---|---|
| `ollama` | VM 200 | Local AI inference, n8n automation, and NFS storage |
| `uptime-kuma` | LXC 100 | Service availability monitoring |
| NUT Server | Host service | UPS monitoring and shutdown coordination |

This separation keeps the primary application environment independent of the AI workloads.

## 5. Application Architecture

The primary application environment runs on `docker-main`.

Applications are grouped by function:

- **Personal cloud and photos:** Immich and Nextcloud.
- **Media management:** Jellyfin, Sonarr, Radarr, Prowlarr, Bazarr, qBittorrent, Seerr, and Maintainerr.
- **Security and access:** Vaultwarden.
- **Reverse proxy and dashboard:** Caddy and Homepage.
- **Logging and observability:** Splunk.

Additional AI and automation services run on the dedicated `ollama` VM:

- Ollama provides local language-model inference.
- n8n orchestrates automated workflows.
- Splunk events can be analyzed by Ollama, with findings delivered through Telegram.

## 6. Storage Architecture

Storage is distributed across local disks and network-mounted storage.

- `docker-main` uses local external storage for application data and media-related files.
- `ollama` provides NFS exports for shared storage.
- Jellyfin media storage is mounted by `docker-main` over NFS.
- Samsung storage is also exported over NFS for shared application data.
- The Seagate external drive serves as a cold, offline backup destination.

The storage design separates active application data from backup storage and allows services to access shared data across hosts.

See [`../inventory/storage.md`](../inventory/storage.md) for the storage inventory and `storage.md` in this directory for the storage architecture.

## 7. Network Architecture

The homelab operates on a private LAN with Tailscale providing remote private connectivity.

Key network components include:

- **AdGuard Home:** DNS filtering and DHCP.
- **Caddy:** Reverse proxy for selected internal services.
- **Cloudflare Tunnel:** External access to Nextcloud.
- **Tailscale:** Private remote access to homelab services and hosts.
- **NFS:** Shared storage connectivity between hosts.

The intended access model keeps most services restricted to the LAN and tailnet, while Nextcloud is accessible externally through Cloudflare Tunnel.

See [`network.md`](network.md) for the network topology and access boundaries.

## 8. Monitoring and Reliability

Monitoring and power management are distributed across the infrastructure.

- **Splunk:** Centralized log collection, searching, and analysis.
- **Prometheus:** Metrics collection.
- **Grafana:** Monitoring dashboards and visualization.
- **Uptime Kuma:** Service availability monitoring.
- **NUT:** UPS monitoring and coordinated shutdown management.

The APC UPS provides battery backup for the infrastructure. NUT communicates UPS status and coordinates shutdown behavior between the Proxmox hosts.

## 9. Design Principles

The architecture follows several design principles:

1. **Workload separation:** Primary applications, AI workloads, and monitoring run in separate environments.
2. **Data preservation:** Important personal data and media receive dedicated storage and backup consideration.
3. **Private access:** Internal services are intended to remain accessible through the LAN and Tailscale rather than being broadly exposed to the internet.
4. **Service visibility:** Logs, metrics, and availability checks provide insight into system health.
5. **Recoverability:** Infrastructure and application configurations are documented to support troubleshooting and rebuilding.
6. **Resource efficiency:** Existing hardware is reused to provide virtualization and self-hosted services.

## 10. Related Documentation

- [`../inventory/hardware.md`](../inventory/hardware.md) — Physical hardware inventory.
- [`../inventory/network.md`](../inventory/network.md) — Network inventory.
- [`../inventory/storage.md`](../inventory/storage.md) — Storage inventory.
- [`../inventory/services.md`](../inventory/services.md) — Application and infrastructure service inventory.
- [`compute.md`](compute.md) — Compute and virtualization architecture.
- [`network.md`](network.md) — Network topology and connectivity.
- [`storage.md`](storage.md) — Storage architecture and data flows.
