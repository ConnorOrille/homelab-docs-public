# Virtual Machines

> Last reviewed: December 15, 2026  
> Status: Initial inventory

## 1. Overview

This document tracks the virtual machines and containers running across the homelab's Proxmox infrastructure.

The environment uses two Proxmox VE hosts:

- **melchior** (`<PROXMOX_PRIMARY_IP>`): Primary homelab application and monitoring infrastructure.
- **balthasar** (`<PROXMOX_SECONDARY_IP>`): Secondary compute host running AI services and uptime monitoring.

Virtual machines provide isolated operating environments for workloads, while LXC containers provide lightweight environments for supporting services.

## 2. Proxmox Host Summary

| Host | IP Address | Hypervisor | Primary Role |
|---|---|---|---|
| melchior | `<PROXMOX_PRIMARY_IP>` | Proxmox VE 9.3 | Docker services and monitoring |
| balthasar | `<PROXMOX_SECONDARY_IP>` | Proxmox VE 9.3 | AI workloads and supporting services |

## 3. Virtual Machines

### 3.1 VM 100 — docker-main

| Property | Specification |
|---|---|
| Proxmox Host | melchior |
| VM ID | 100 |
| Name | docker-main |
| Operating System | Linux |
| vCPU Allocation | 4 cores |
| Memory Allocation | 10 GiB |
| Root Disk | 256 GB virtual disk (verify current allocation) |
| IP Address | `<PROXMOX_PRIMARY_IP>` |
| Tailscale IP | `<PROXMOX_PRIMARY_TAILSCALE_IP>` |
| Hypervisor | Proxmox VE |
| QEMU Guest Agent | Enabled |
| Startup Order | 1 |
| Startup Delay | 120 seconds |

**Purpose:**

Primary Docker host for the homelab. Runs the majority of self-hosted applications and infrastructure services.

**Key services:**
- Nextcloud
- Immich
- Jellyfin
- Vaultwarden
- Caddy
- Homepage
- Splunk
- n8n
- qBittorrent
- Sonarr
- Radarr
- Prowlarr
- Bazarr
- Seerr
- Maintainerr
- Message Crate

**Storage:**

Uses external storage mounted into the VM for application data, media libraries, and backups.

See [Storage Documentation](storage.md) for mount points and disk details.

### 3.2 VM 200 — ollama

| Property | Specification |
|---|---|
| Proxmox Host | balthasar |
| VM ID | 200 |
| Name | ollama |
| Operating System | Linux |
| vCPU Allocation | 4 cores |
| Memory Allocation | Approximately 9.2 GiB |
| Swap | 4 GiB |
| CPU Type | host |
| IP Address |`<OLLAMA_VM_IP>` |
| QEMU Guest Agent | Pending verification |
| Startup Order | 1 |

**Purpose:**

Dedicated AI and local language model environment.

**Key services:**
- Ollama
- Open WebUI
- SearXNG

**AI model:**
- qwen3:4b (Q4_K_M)

**Hardware acceleration:**

The VM runs on an Intel Core i5-8265U host with Intel UHD Graphics 620. GPU acceleration configuration should be documented separately once verified.

## 4. LXC Containers

### 4.1 CT 200 — monitoring

| Property | Specification |
|---|---|
| Proxmox Host | melchior |
| Container ID | 200 |
| Name | monitoring |
| Purpose | Infrastructure monitoring |
| Startup Order | 2 |
| IP Address | `<MONITORING_HOST_IP>` |

**Purpose:**

Hosts monitoring infrastructure used to observe the health and performance of the homelab.

**Key services:**
- Prometheus
- Grafana
- Node Exporter

### 4.2 CT 100 — uptime-kuma

| Property | Specification |
|---|---|
| Proxmox Host | balthasar |
| Container ID | 100 |
| Name | uptime-kuma |
| Purpose | Service availability monitoring |
| Startup Order | 2 |
| IP Address | `<KUMA_HOST_IP>` |

**Purpose:**

Monitors the availability of homelab services and provides uptime tracking.

## 5. Startup and Shutdown Configuration

Virtual machines and LXC containers are configured to start automatically when their respective Proxmox hosts boot.

| Host | Guest | Type | Startup Order | Additional Configuration |
|---|---|---|---|---|
| melchior | docker-main (100) | VM | 1 | 120-second startup delay |
| melchior | monitoring (200) | LXC | 2 | None |
| balthasar | ollama (200) | VM | 1 | None |
| balthasar | uptime-kuma (100) | LXC | 2 | None |

### UPS Shutdown Integration

The Proxmox hosts participate in a coordinated shutdown process managed by Network UPS Tools (NUT).

- melchior is configured to shut down before balthasar.
- balthasar acts as the primary UPS monitoring host.
- Proxmox is responsible for gracefully shutting down its guests before powering off.

See [Power Protection Documentation](ups.md) for the full shutdown configuration.

## 6. Management Commands

Run these commands on the relevant Proxmox host.

**List virtual machines:**

```bash
qm list
```

**List LXC containers:**

```bash
pct list
```

**View VM configuration:**

```bash
qm config <VMID>
```

**View LXC configuration:**

```bash
pct config <CTID>
```

**View VM status:**

```bash
qm status <VMID>
```

**View LXC status:**

```bash
pct status <CTID>
```

**View guest startup configuration:**

```bash
qm config <VMID> | grep startup
pct config <CTID> | grep startup
```

## 7. Maintenance and Documentation

For each guest, periodically review:

- CPU and memory allocation.
- Disk allocation and utilization.
- Network configuration and IP address.
- Startup and shutdown behavior.
- Guest operating system updates.
- Backup configuration and recovery procedures.
- Service dependencies.

Update this document whenever a VM or container is created, removed, migrated, or reconfigured.
