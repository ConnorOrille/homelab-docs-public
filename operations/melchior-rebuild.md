# Melchior — Proxmox Host Rebuild Runbook

## 1. Purpose

This document describes how to rebuild `melchior`, the primary Proxmox VE host, following hardware failure, operating-system corruption, or an unrecoverable Proxmox installation.

The recovery approach is **rebuild rather than restore**. Virtual machines and containers are recreated from documented configurations, Docker Compose deployments, and recovered application data.

This runbook is intended to support recovery without depending on a backup of the original Proxmox installation.

### Recovery objectives

- Restore the Proxmox hypervisor.
- Recreate the primary Docker VM.
- Recreate the monitoring LXC.
- Reconnect the required storage devices and network infrastructure.
- Restore application data and services using the separate backup and disaster-recovery procedures.

The recovery time objective is approximately 48 hours, subject to replacement hardware availability. This is a target, not a tested recovery result.

---

## 2. Existing Host Configuration

### Physical host

| Component | Configuration |
|---|---|
| Hostname | `melchior` |
| Manufacturer | Lenovo |
| Model | ThinkCentre M920q |
| Processor | Intel Core i5-8500T |
| CPU cores | 6 |
| Memory | 16 GB |
| Primary storage | 256 GB NVMe |
| Hypervisor | Proxmox VE 9.2.0 |
| Proxmox manager | 9.2.31 |
| Kernel | 7.0.14-30-pve |
| Virtualization | KVM and LXC |

The replacement system should provide comparable CPU, memory, storage, and network capabilities.

### Proxmox storage

The host uses an LVM-based storage layout.

| Storage ID | Type | Purpose |
|---|---|---|
| `local` | Directory | ISO images, container templates, backups, and imports |
| `local-lvm` | LVM-thin | VM disks and container root filesystems |

The LVM configuration uses:

- Volume group: `pve`
- Thin pool: `data`
- Root filesystem: ext4
- EFI boot partition
- Dedicated swap logical volume

The existing VM and container disks reside on `local-lvm`.

---

## 3. Network Configuration

### Physical networking

The host uses a Linux bridge:

| Setting | Existing configuration |
|---|---|
| Bridge | `vmbr0` |
| Physical interface | `nic0` |
| Addressing | Static IPv4 |
| Subnet | `/24` |
| Gateway | Configured static gateway |
| Bridge STP | Disabled |
| Bridge forwarding delay | 0 |

The second physical interface, `nic1`, is configured manually.

The original configuration is defined in:

```text
/etc/network/interfaces
```

**Important:** Physical interface names may differ on replacement hardware. Identify the actual network interfaces before recreating the bridge configuration.

Private IP addresses and gateway information are maintained outside this public document.

### Network recovery

1. Connect the replacement host to the LAN.
2. Identify its physical network interfaces.
3. Recreate `vmbr0`.
4. Configure the host's reserved/static management address.
5. Configure the default gateway.
6. Verify LAN connectivity.
7. Verify DNS resolution.
8. Confirm Proxmox management access.

Do not proceed with VM deployment until host networking is functional.

---

## 4. Virtual Machine 100 — docker-main

### Configuration

| Setting | Value |
|---|---|
| VMID | 100 |
| Name | `docker-main` |
| Guest OS type | Linux 2.6+ |
| CPU | 4 cores |
| CPU type | `host` |
| Sockets | 1 |
| Memory | 6,144 MiB |
| Memory ballooning | Disabled |
| NUMA | Disabled |
| Disk | 90 GB |
| Storage | `local-lvm` |
| SCSI controller | VirtIO SCSI Single |
| Disk discard | Enabled |
| I/O thread | Enabled |
| Network model | VirtIO |
| Bridge | `vmbr0` |
| Firewall | Enabled |
| QEMU Guest Agent | Enabled |
| Autostart | Enabled |
| Startup order | 1 |
| Startup delay | 120 seconds |

### Additional configuration

- Seven USB passthrough devices are currently configured.
- Their identities and purposes must be re-established before recreating passthrough.
- The original installation included an Ubuntu Server installer ISO, but this is not a required dependency for recovery.

Do not blindly reuse old USB device identifiers or assume the same device ordering on replacement hardware.

### Rebuild procedure

1. Create VM 100 in Proxmox.
2. Configure the CPU, memory, disk, and network settings listed above.
3. Install the required guest operating system.
4. Install and enable QEMU Guest Agent.
5. Configure guest networking.
6. Install Docker Engine and Docker Compose.
7. Restore the Docker Compose project files from the Git repository.
8. Restore encrypted environment files and secrets when the documented recovery process is implemented.
9. Reconnect required storage.
10. Restore application databases and application data.
11. Start services in their documented deployment order.
12. Validate application availability.

The individual Docker services and their deployment configurations are documented separately.

---

## 5. LXC Container 200 — monitoring

### Configuration

| Setting | Value |
|---|---|
| CTID | 200 |
| Hostname | `monitoring` |
| Operating system | Debian GNU/Linux 13 (Trixie) |
| Architecture | amd64 |
| Container type | Unprivileged LXC |
| CPU | 2 cores |
| Memory | 1,024 MiB |
| Swap | 512 MiB |
| Root filesystem | 16 GB |
| Storage | `local-lvm` |
| Network | Veth |
| Bridge | `vmbr0` |
| Firewall | Enabled |
| Nesting | Enabled |
| Keyctl | Enabled |
| Autostart | Enabled |
| Startup order | 2 |

### Container responsibilities

The container hosts the monitoring stack using Docker Compose.

The Compose project is located at:

```text
/opt/monitoring/
```

Its deployment file is:

```text
/opt/monitoring/compose.yaml
```

### Docker services

| Service | Image | Port |
|---|---|---|
| Prometheus | `prom/prometheus:v3.9.1` | 9090 |
| Grafana | `grafana/grafana:12.3.0` | 3000 |
| Node Exporter | `prom/node-exporter:v1.9.1` | 9100 |

All three services are defined in Compose with `restart: unless-stopped`.

### Persistent storage

| Volume or path | Purpose |
|---|---|
| `monitoring_grafana-data` | Grafana application data |
| `monitoring_prometheus-data` | Prometheus time-series database |
| `/opt/monitoring/prometheus/prometheus.yml` | Prometheus scrape configuration |

Prometheus is configured with:

- 15-second global scrape interval.
- 30-day time-series retention.
- Static scrape targets.

### Prometheus monitoring targets

The current configuration monitors:

- Prometheus itself.
- Node Exporter in the monitoring container.
- `balthasar`.
- `melchior`.
- `docker-main`.

Actual private addresses are maintained in the operational configuration, not this public document.

### Rebuild procedure

1. Create CT 200 using the configuration above.
2. Install Debian 13.
3. Configure its network interface and static address.
4. Enable the required LXC features.
5. Install Docker Engine and Docker Compose.
6. Restore `/opt/monitoring/compose.yaml`.
7. Restore `prometheus.yml`.
8. Restore the Grafana and Prometheus persistent data if available.
9. Deploy the Compose project.
10. Verify all three containers are running.
11. Verify Prometheus scrape target health.
12. Verify Grafana access and dashboards.

Example deployment command:

```bash
cd /opt/monitoring
docker compose up -d
```

The original container is unprivileged. Preserve that security property during reconstruction.

---

## 6. Storage Recovery

The host's local storage and externally attached storage must be distinguished.

### Proxmox-local storage

Recreate the Proxmox storage definitions:

- `local`
- `local-lvm`

Confirm that the LVM thin pool is available before creating VM and container disks.

### External storage

The Docker VM depends on externally attached storage and network-mounted filesystems.

These storage devices and mounts must be restored according to:

- `storage.md`
- `backups.md`
- `disaster-recovery.md`

Do not assume that the original mount paths are available immediately after installing Proxmox.

Before starting application containers, verify that their required filesystems are mounted. Starting services against empty mountpoint directories can create data in the wrong location.

---

## 7. Docker Workload Recovery

The Docker VM contains the primary self-hosted application infrastructure.

Docker Compose configuration is maintained in GitHub.

Recovery should follow this order:

1. Restore host networking and storage connectivity.
2. Rebuild the Docker VM.
3. Install Docker and Compose.
4. Restore configuration files.
5. Restore secrets and environment files.
6. Restore PostgreSQL databases.
7. Restore application files and media.
8. Deploy services.
9. Validate service functionality.

Application-specific deployment instructions belong in their respective service documentation.

Do not attempt to restore live PostgreSQL data directories by copying them directly. Use the documented database dump and restoration procedures.

---

## 8. Post-Rebuild Validation

### Proxmox

- [ ] Proxmox management interface accessible.
- [ ] Host networking operational.
- [ ] `vmbr0` correctly connected.
- [ ] `local` storage active.
- [ ] `local-lvm` storage active.
- [ ] VM and LXC startup configuration restored.

### Docker VM

- [ ] VM 100 starts successfully.
- [ ] Guest networking operational.
- [ ] Docker Engine operational.
- [ ] Docker Compose projects available.
- [ ] Required storage mounts available.
- [ ] PostgreSQL databases restored.
- [ ] Critical applications operational.

### Monitoring LXC

- [ ] CT 200 starts successfully.
- [ ] Docker Engine operational.
- [ ] Prometheus operational.
- [ ] Grafana operational.
- [ ] Node Exporter operational.
- [ ] Prometheus scrape targets healthy.
- [ ] Grafana dashboards accessible.

### Final validation

- [ ] LAN access verified.
- [ ] Tailscale access verified where applicable.
- [ ] DNS resolution verified.
- [ ] External access paths verified.
- [ ] Application data verified.
- [ ] Monitoring confirms expected host availability.

---

## 9. Known Recovery Limitations

The following limitations affect the recovery process:

- No Proxmox VM or LXC backups are currently maintained.
- Recovery depends on rebuilding the infrastructure from documentation and Compose configurations.
- Replacement hardware is not currently held in reserve.
- Encrypted backups of environment files and machine-level secrets are planned but must be implemented and tested.
- The Seagate cold-storage copy is manually updated and kept on-site.
- Recovery of application databases depends on successful database dumps.
- USB passthrough device identities still need to be documented.
- A 48-hour recovery target has not been validated through a full rebuild exercise.

Jellyfin media is excluded from the backup strategy and is considered expendable.

---

## 10. Related Documentation

| Document | Purpose |
|---|---|
| `inventory/hardware.md` | Physical hardware inventory |
| `architecture/architecture.md` | Overall infrastructure architecture |
| `infrastructure/docker.md` | Docker deployment architecture |
| `infrastructure/storage.md` | Storage and filesystem configuration |
| `infrastructure/networking.md` | Network topology and connectivity |
| `infrastructure/network-security.md` | Firewall and access-control decisions |
| `operations/backups.md` | Manual backup procedures |
| `operations/disaster-recovery.md` | Recovery priorities and objectives |
| `operations/balthasar-rebuild.md` | Separate rebuild procedure for Balthasar |

---

**Document status:** Based on observed Proxmox, VM, LXC, and Docker configurations as of December 2026. Recovery procedures have not yet been validated through a complete hardware replacement and rebuild exercise.
