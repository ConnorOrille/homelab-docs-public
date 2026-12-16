# Compute Architecture
>Last Reviewed: December 15, 2026

## 1. Purpose

This document describes the compute and virtualization architecture of the homelab, including its Proxmox VE hosts, virtual machines, LXC containers, and workload placement.

The environment uses two physical Proxmox hosts to distribute application, AI, monitoring, and infrastructure workloads.

## 2. Virtualization Hosts

| Host | Hardware | Hypervisor | Primary Role |
|---|---|---|---|
| `melchior` | Lenovo ThinkCentre M920q, Intel Core i5-8500T | Proxmox VE | Primary applications and monitoring |
| `balthasar` | HP ProBook 450 G6, Intel Core i5-8265U | Proxmox VE | AI workloads, storage, and infrastructure services |

Both hosts run Proxmox VE and manage virtual machines and LXC containers independently.

## 3. Virtual Machine Architecture

### melchior

| VM ID | Name | vCPU | Memory | Responsibilities |
|---|---|---:|---:|---|
| 100 | `docker-main` | 4 | 10 GiB | Primary Docker host, applications, media, and Splunk |

`docker-main` is the primary application server. It runs the majority of the homelab's Docker services, including Immich, Nextcloud, Jellyfin, Vaultwarden, Caddy, and Splunk.

### balthasar

| VM ID | Name | vCPU | Memory | Responsibilities |
|---|---|---:|---:|---|
| 200 | `ollama` | 4 | Approximately 9.2 GiB | Local AI inference, n8n, and NFS storage |

The `ollama` VM provides a dedicated environment for AI workloads and automation. It also hosts NFS exports used by the primary application VM.

## 4. LXC Container Architecture

| Proxmox Host | CT ID | Name | Responsibilities |
|---|---:|---|---|
| `melchior` | 200 | `monitoring` | Grafana and Prometheus |
| `balthasar` | 100 | `uptime-kuma` | Service availability monitoring |

LXC containers provide lightweight environments for services that do not require a full virtual machine.

## 5. Workload Distribution

Workloads are separated by their primary responsibilities.

| Workload Category | Host | Environment |
|---|---|---|
| Primary applications | `melchior` | `docker-main` VM |
| Media management | `melchior` | `docker-main` VM |
| Photo and file services | `melchior` | `docker-main` VM |
| Log collection and analysis | `melchior` | `docker-main` VM |
| Metrics and dashboards | `melchior` | `monitoring` LXC |
| Local AI inference | `balthasar` | `ollama` VM |
| Workflow automation | `balthasar` | `ollama` VM |
| Shared NFS storage | `balthasar` | `ollama` VM |
| Availability monitoring | `balthasar` | `uptime-kuma` LXC |
| UPS coordination | `balthasar` | Proxmox host services |

This arrangement keeps the primary application workloads separate from AI inference and supporting infrastructure services.

## 6. Resource Allocation

### melchior

- Physical CPU: Intel Core i5-8500T, 6 cores.
- Physical memory: 16 GB.
- Primary VM allocation: 4 vCPUs and 10 GiB RAM for `docker-main`.

### balthasar

- Physical CPU: Intel Core i5-8265U.
- AI VM allocation: 4 vCPUs and approximately 9.2 GiB RAM.
- AI VM swap allocation: 4 GiB.
- CPU configuration: `host`.

Resource allocations should be reviewed periodically to avoid memory pressure and ensure sufficient capacity for the Proxmox hosts themselves.

## 7. Storage and Compute Relationships

Compute workloads depend on storage provided by both local and network-mounted disks.

- Proxmox hosts provide the underlying virtual disks for their VMs.
- `docker-main` uses local storage and NFS-mounted storage.
- `ollama` provides NFS exports for shared application and media storage.
- VM and container configuration is managed through Proxmox.

See [`storage.md`](storage.md) for disk assignments, NFS exports, mount points, and storage relationships.

## 8. Power Management and Availability

The two Proxmox hosts participate in UPS-managed shutdown coordination.

- `balthasar` hosts the NUT server.
- `melchior` connects to the NUT server as a monitoring client.
- Proxmox manages VM and LXC shutdown behavior during power events.
- Startup ordering is configured for selected workloads.

The environment is designed to shut down services gracefully during extended power outages.

See [`../infrastructure/ups.md`](../infrastructure/ups.md) for UPS configuration and shutdown procedures.

## 9. Management and Operations

Proxmox provides centralized management interfaces on each physical host.

Common administrative tasks include:

- Starting and stopping VMs and LXC containers.
- Monitoring CPU, memory, and storage utilization.
- Managing virtual disks and hardware assignments.
- Reviewing task history and system logs.
- Configuring startup and shutdown ordering.
- Updating Proxmox and guest operating systems.

Useful commands:

```bash
# List virtual machines
qm list

# List LXC containers
pct list

# Show VM configuration
qm config <VMID>

# Show LXC configuration
pct config <CTID>

# Check host resource usage
btop

# Check storage utilization
pvesm status
```

Run these commands on the relevant Proxmox host.

## 10. Related Documentation

- [`overview.md`](overview.md) — Overall homelab architecture.
- [`../inventory/hardware.md`](../inventory/hardware.md) — Physical hardware inventory.
- [`../inventory/services.md`](../inventory/services.md) — Service inventory.
- [`../inventory/storage.md`](../inventory/storage.md) — Storage inventory.
- [`network.md`](network.md) — Network architecture.
- [`storage.md`](storage.md) — Storage architecture.
- [`../infrastructure/proxmox.md`](../infrastructure/proxmox.md) — Proxmox configuration and administration.
