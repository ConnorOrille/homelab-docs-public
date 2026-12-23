# Balthasar Rebuild Runbook

## 1. Purpose and Recovery Objectives

This document describes how to rebuild **Balthasar**, the Proxmox VE host running the Ollama AI environment and Uptime Kuma monitoring container.

The runbook covers:

- Reinstalling and configuring Proxmox VE.
- Recreating the Ollama virtual machine and Uptime Kuma LXC.
- Restoring Docker and application workloads.
- Reconnecting external storage.
- Restoring UPS monitoring and NUT coordination with Melchior.
- Recovering application data from the offline Seagate master copy.
- Validating the rebuilt environment.

### Recovery philosophy

Balthasar is reconstructed from documented infrastructure configuration, Docker Compose projects, and the offline Seagate master copy.

The Seagate is the offline master backup. It is manually connected and synchronized rather than continuously mounted or automatically updated. It contains the latest retained copies of important application data and configuration, including Balthasar's application state.

Jellyfin media is excluded from this backup strategy because it is treated as replaceable data.

The backup process is manual, so the recovery point depends on the most recent successful synchronization. The backup must be verified before it is disconnected and returned to offline storage.

No specific recovery time is guaranteed. Recovery depends on replacement hardware availability, the condition of the Seagate, and the completeness of the most recent backup.

### Recovery prerequisites

- Balthasar's infrastructure documentation.
- Proxmox VE installation media.
- Access to the offline Seagate master copy.
- Access to the APC UPS and its USB connection.
- Access to the Samsung external storage device.
- Docker Compose project files and application data.
- Secure access to NUT credentials and other application secrets.
- Network access to the home LAN.

---

## 2. Existing Host Configuration

### Physical hardware

| Component | Configuration |
|---|---|
| Hostname | Balthasar |
| Manufacturer | HP |
| Model | ProBook 450 G6 |
| CPU | Intel Core i5-8265U |
| CPU configuration | 4 cores / 8 threads |
| Memory | 16 GB RAM |
| Graphics | Intel UHD Graphics 620 |
| System disk | 500 GB WDC HDD |
| UPS | APC Back-UPS Pro BX1500M |

Balthasar serves as the dedicated host for local AI inference, web search, workflow automation, and uptime monitoring.

### Proxmox VE

| Component | Configuration |
|---|---|
| Proxmox VE | 9.3.0 |
| pve-manager | 9.3.1 |
| Kernel | 7.0.14-30-pve |
| CPU type | Host |
| Network bridge | `vmbr0` |

The host uses a single physical SATA disk for its operating system and LVM storage.

### Host storage configuration

The system disk is divided into the EFI partition and an LVM physical volume.

The LVM configuration contains:

| Logical volume / storage | Approximate capacity | Purpose |
|---|---:|---|
| `pve-root` | 96 GB | Proxmox operating system |
| `pve-swap` | 8 GB | Host swap |
| `pve-data` | 338 GB | LVM-thin storage pool |

Proxmox exposes two storage locations:

**`local`**

- Directory storage at `/var/lib/vz`.
- Stores ISO images, container templates, backups, and import data.

**`local-lvm`**

- LVM-thin storage using volume group `pve` and thin pool `data`.
- Stores virtual machine disks and LXC root filesystems.

The thin pool is shared by VM 200 and CT 100. Its utilization should be checked during recovery because the virtual disk allocations are backed by the same physical storage pool.

### Recreating Proxmox storage

After installing Proxmox VE:

1. Recreate the LVM-thin storage layout.
2. Confirm that `local` and `local-lvm` are available.
3. Confirm that `local` supports ISO, template, backup, and import content.
4. Confirm that `local-lvm` supports VM images and container root filesystems.
5. Verify available thin-pool capacity before creating guest disks.

---

## 3. Network Configuration

Balthasar uses a bridged network configuration.

| Interface | Purpose |
|---|---|
| `vmbr0` | Primary Proxmox network bridge |
| `nic0` | Physical Ethernet interface attached to the bridge |
| `nic1` | Secondary physical interface, configured manually |
| `wlp0s20f3` | Wireless interface, not used for the primary host connection |

The bridge uses a static IPv4 configuration and the home network gateway. Exact addressing information is intentionally excluded from this public document.

### Network recovery

1. Identify the physical Ethernet interface names on the replacement installation.
2. Recreate `vmbr0`.
3. Attach the primary Ethernet interface to the bridge.
4. Restore the host's static address and gateway from the private network configuration.
5. Keep unused interfaces unconfigured unless required.
6. Confirm that the Proxmox management interface is reachable.
7. Confirm that guests can access the LAN through `vmbr0`.

Interface names should be verified on the rebuilt machine rather than assumed to match the original installation.

### Guest networking

Both guests use VirtIO network interfaces attached to `vmbr0`, with Proxmox firewall enabled on their virtual network devices.

Restore their private network settings from the private network configuration records.

---

## 4. VM 200 — Ollama

VM 200 hosts the AI and automation environment.

### Proxmox configuration

| Setting | Configuration |
|---|---|
| VM ID | 200 |
| Name | `ollama` |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Architecture | amd64 |
| CPU | 8 vCPUs |
| CPU type | host |
| Memory | 10 GB |
| Sockets | 1 |
| NUMA | Disabled |
| SCSI controller | VirtIO SCSI Single |
| Network | VirtIO on `vmbr0` |
| Proxmox firewall | Enabled |
| Autostart | Enabled |
| Startup order | 1 |

### Virtual disks

| Device | Size | Purpose |
|---|---:|---|
| `scsi0` | 100 GB | Ubuntu system and Docker installation |
| `scsi1` | 250 GB | Jellyfin media storage |

Both virtual disks are stored on Proxmox `local-lvm`.

The system disk contains Ubuntu and Docker. The second virtual disk is formatted with ext4 and mounted inside Ubuntu at `/mnt/storage/jellyfin`.

### USB passthrough

The VM uses USB passthrough for the Realtek RTL9210 M.2 NVMe adapter.

The adapter is identified by USB vendor/product ID `0bda:9210`.

This device provides the connection to the Samsung external storage disk. It is passed directly to VM 200 rather than presented as a Proxmox virtual disk.

During recovery:

1. Confirm the adapter is connected to the Proxmox host.
2. Identify it using `lsusb`.
3. Recreate the USB passthrough configuration for VM 200.
4. Start the VM.
5. Confirm that Ubuntu detects the Samsung disk.
6. Verify the filesystem and mount it using the guest's filesystem configuration.

Do not assume that the guest device name will remain the same after rebuilding.

### Ubuntu storage configuration

The guest uses the following mount structure:

| Mount point | Device | Purpose |
|---|---|---|
| `/` | 100 GB virtual disk | Ubuntu and Docker |
| `/mnt/storage/samsung` | Samsung 1 TB external disk | Persistent external storage |
| `/mnt/storage/jellyfin` | 250 GB virtual disk | Jellyfin media |

The external filesystems are ext4 and are mounted using UUID-based `/etc/fstab` entries.

The mount entries use `nofail` and a finite systemd device timeout so that Ubuntu can boot if an external disk is unavailable.

During recovery:

1. Recreate the mount directories.
2. Identify the restored filesystems with `blkid`.
3. Obtain the new filesystem UUIDs.
4. Recreate the `/etc/fstab` entries.
5. Run `sudo mount -a`.
6. Verify the resulting mounts with `findmnt` and `df -hT`.

Never reuse old UUIDs without verifying that they match the restored devices.

---

## 5. CT 100 — Uptime Kuma

CT 100 hosts the Uptime Kuma monitoring application.

### Proxmox configuration

| Setting | Configuration |
|---|---|
| CT ID | 100 |
| Hostname | `uptime-kuma` |
| OS type | Debian |
| Architecture | amd64 |
| Guest OS | Debian GNU/Linux 13.8 (Trixie) |
| CPU | 1 core |
| Memory | 1024 MiB |
| Swap | 512 MiB |
| Root filesystem | 4 GB |
| Storage | `local-lvm` |
| Network | VirtIO on `vmbr0` |
| Features | Nesting and keyctl |
| Proxmox firewall | Enabled |
| Autostart | Enabled |
| Startup order | 2 |

The LXC is unprivileged.

### Docker deployment

Uptime Kuma is deployed using Docker Compose.

Project directory:

`/opt/uptime-kuma`

Compose file:

`/opt/uptime-kuma/compose.yaml`

Deployment:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - uptime-kuma-data:/app/data

volumes:
  uptime-kuma-data:
```

### Persistent data

| Component | Location |
|---|---|
| Compose project | `/opt/uptime-kuma/compose.yaml` |
| Docker volume | `uptime-kuma_uptime-kuma-data` |
| Container data directory | `/app/data` |
| Published port | TCP 3001 |

The named Docker volume contains the persistent Uptime Kuma application data, including its database and monitoring configuration.

The current deployment uses the image tag `louislam/uptime-kuma:2`.

The deployed image digest recorded for the existing container is:

`sha256:5333e469894c80fc0b1ad06190595a6af4dd46679a3ee665b27605eb53fd79ff`

The digest should be used to identify the existing image when exact image reproduction is required.

### Recovery procedure

1. Recreate CT 100 with the documented Proxmox settings.
2. Install Debian 13.
3. Install Docker Engine and Docker Compose.
4. Recreate `/opt/uptime-kuma`.
5. Restore the Compose file.
6. Restore the `uptime-kuma_uptime-kuma-data` volume from the Seagate master copy.
7. Restore the recorded image version.
8. Start the project:

```bash
cd /opt/uptime-kuma
docker compose up -d
```

9. Verify the container:

```bash
docker compose ps
docker logs uptime-kuma
```

10. Confirm the web interface and monitoring history are available.

### Capacity consideration

The original CT has a 4 GB root filesystem, which was approximately 81% utilized when inspected.

Monitor disk utilization during recovery and consider expanding the root filesystem if the restored application data or Docker image leaves insufficient free space.

---

## 6. Docker Workload Recovery

The primary application environment runs inside VM 200.

Docker Compose is used to manage two independent projects.

### AI and search project

Project directory:

`/home/corille/ollama`

Compose file:

`/home/corille/ollama/compose.yaml`

Services:

| Service | Container | Image |
|---|---|---|
| Ollama | `ollama` | `ollama/ollama:0.40.21` |
| Open WebUI | `open-webui` | `ghcr.io/open-webui/open-webui:v0.13.5` |
| SearXNG | `searxng` | `ghcr.io/searxng/searxng:2026.12.6-410179429` |

The Compose project defines the following application configuration:

- Ollama exposes TCP 11434.
- Open WebUI exposes TCP 3000 and connects to Ollama through the Docker network.
- SearXNG exposes port 8080 internally to its Docker network.
- SearXNG settings are bind-mounted read-only from the host.

### Ollama persistent data

| Docker volume | Container path |
|---|---|
| `ollama_ollama_data` | `/root/.ollama` |

The volume contains downloaded model data and Ollama state.

The currently installed model is:

| Model | Approximate size |
|---|---:|
| `qwen3:4b` | 2.5 GB |

After restoration, verify the model inventory:

```bash
docker exec ollama ollama list
```

If the model is missing, it can be downloaded again, but the offline master copy should be preferred for recovery when it contains the model data.

### Open WebUI persistent data

| Docker volume | Container path |
|---|---|
| `ollama_open_webui_data` | `/app/backend/data` |

This volume contains Open WebUI's persistent application state.

It must be restored to preserve the existing WebUI environment rather than starting with a new empty application database.

### SearXNG configuration and cache

SearXNG uses:

| Host or volume location | Container path |
|---|---|
| `/home/corille/ollama/searxng/settings.yml` | `/etc/searxng/settings.yml` |
| Anonymous Docker volume | `/etc/searxng` |
| Anonymous Docker volume | `/var/cache/searxng` |

The settings file is mounted read-only.

The two anonymous volumes were created automatically by Docker because the Compose project does not explicitly declare them as named volumes. The configuration volume was approximately 4 KB when inspected.

The cache volume contains generated cache data and is not equivalent to the primary application configuration.

For a rebuild, restore the settings file and preserve the existing volume contents from the backup. The anonymous volumes can be recreated if necessary, but their existing contents should not be discarded without checking the backup.

### n8n automation project

Project directory:

`/home/corille/n8n`

Compose file:

`/home/corille/n8n/docker-compose.yml`

Service:

| Service | Container | Image |
|---|---|---|
| n8n | `n8n` | `n8nio/n8n:3.5.4` |

The service exposes TCP 5678 and connects to the `ollama_default` external Docker network.

The project uses an environment file:

`/home/corille/n8n/.env`

The Compose configuration also sets:

- `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false`
- `N8N_SECURE_COOKIE=false`

The persistent application data is bind-mounted:

| Host path | Container path |
|---|---|
| `/home/corille/n8n/data` | `/home/node/.n8n` |

The data directory must be restored to preserve workflows, credentials, and n8n configuration.

The `.env` file contains environment configuration and potentially sensitive values. It must be restored from the protected backup and must never be published in the public repository.

### Docker recovery order

Restore the AI/search project first:

```bash
cd /home/corille/ollama
docker compose up -d
```

Verify the containers:

```bash
docker compose ps
```

Then restore the n8n project and its environment file:

```bash
cd /home/corille/n8n
docker compose up -d
```

Verify:

```bash
docker compose ps
```

Confirm that n8n can reach Ollama and that Open WebUI can connect to the Ollama API.

SearXNG should also be checked through its application interface and internal Docker network.

---

## 7. Storage Recovery

Balthasar uses three separate storage layers:

1. Proxmox local system storage.
2. The Samsung external storage device.
3. The dedicated Jellyfin virtual disk.

### Samsung external storage

The Samsung 1 TB external disk is connected through a Realtek RTL9210 M.2 NVMe USB adapter.

The adapter is passed through directly to VM 200.

Inside Ubuntu, the disk is formatted with ext4 and mounted at:

`/mnt/storage/samsung`

The mount is configured using a filesystem UUID in `/etc/fstab`.

The disk contains persistent external data and must be reconnected before services that depend on it are restored.

### Jellyfin virtual disk

The Jellyfin storage disk is a separate 250 GB virtual disk.

It is attached to VM 200 as `scsi1` and stored on Proxmox `local-lvm`.

Inside Ubuntu, it is formatted with ext4 and mounted at:

`/mnt/storage/jellyfin`

The disk is dedicated to Jellyfin media and is not included in the Seagate master backup.

Because this disk is a virtual disk on the host's system drive, its recovery depends on the continued availability of the original physical disk or a separately retained copy of its contents.

### Restoring storage

For the Samsung disk:

1. Connect the external drive.
2. Pass the USB adapter through to VM 200.
3. Confirm that Ubuntu detects the disk.
4. Verify its filesystem.
5. Restore the mount configuration.
6. Mount it at `/mnt/storage/samsung`.

For Jellyfin:

1. Create the 250 GB virtual disk on `local-lvm`.
2. Attach it to VM 200 as `scsi1`.
3. Restore its filesystem or recreate it if its contents are being replaced.
4. Restore the mount configuration.
5. Verify `/mnt/storage/jellyfin`.

Do not format an existing filesystem during recovery if it contains data that must be retained.

---

## 8. UPS and NUT Recovery

Balthasar hosts the APC UPS connection and acts as the primary NUT server.

Melchior connects to Balthasar as a secondary NUT client.

This makes Balthasar an important infrastructure dependency: its UPS monitoring and shutdown coordination must be restored after a host rebuild.

### UPS hardware

| Component | Configuration |
|---|---|
| UPS | APC Back-UPS Pro BX1500M |
| NUT identifier | `bx1500m` |
| USB vendor ID | `051d` |
| USB product ID | `0002` |
| NUT driver | `usbhid-ups` |
| NUT version | 2.8.1 |

The UPS is physically connected to Balthasar through USB and is not passed through to VM 200.

### NUT services

Balthasar runs:

- `nut-server.service`
- `nut-monitor.service`

The UPS driver runs as `usbhid-ups` using the `bx1500m` configuration.

NUT operates in `netserver` mode.

The UPS daemon listens on localhost and the configured LAN address using TCP 3493. It does not listen indiscriminately on every interface.

### NUT configuration files

The primary configuration files are:

| File | Purpose |
|---|---|
| `/etc/nut/ups.conf` | UPS hardware and driver configuration |
| `/etc/nut/upsd.conf` | UPS daemon listening configuration |
| `/etc/nut/upsd.users` | NUT account definitions |
| `/etc/nut/upsmon.conf` | UPS monitoring and shutdown behavior |
| `/etc/nut/nut.conf` | NUT operating mode |

The UPS is configured using the `usbhid-ups` driver with automatic USB port selection.

The primary UPS monitor account runs locally on Balthasar. A separate secondary account is used by Melchior.

Credentials are not included in this public document. Restore them from the protected secrets backup. Any credentials previously exposed should be rotated before re-establishing the service.

### Shutdown coordination

Balthasar is the NUT primary.

Melchior connects as a secondary client.

The primary configuration includes:

- One required UPS supply.
- An immediate system shutdown command.
- A configured power-down flag.
- A final shutdown delay.

The primary should coordinate shutdown with connected secondary clients before completing its own shutdown process.

### NUT recovery procedure

1. Reinstall Proxmox VE and restore host networking.
2. Reconnect the UPS USB cable.
3. Confirm the UPS is visible:

```bash
lsusb
```

4. Install NUT server packages.
5. Restore the NUT configuration files from the protected backup.
6. Restore credentials securely, rotating exposed credentials.
7. Confirm that NUT operates in `netserver` mode.
8. Start and enable the NUT services.
9. Verify the driver process.
10. Query the UPS locally:

```bash
upsc -l
upsc bx1500m@localhost
```

11. Confirm that the UPS reports a healthy online status.
12. Confirm that Melchior can authenticate using its secondary account.
13. Verify the shutdown coordination configuration without initiating a destructive shutdown test.

### UPS validation

The existing deployment reported:

- UPS status: `OL` (online).
- Battery charge: 100%.
- UPS load: approximately 4%.
- Estimated runtime: approximately 2 hours and 26 minutes.

Runtime is an estimate, not a guaranteed operating duration.

Do not consider UPS recovery complete until both the local UPS telemetry and remote Melchior connection have been validated.

---

## 9. Post-Rebuild Validation

The rebuilt host should be checked in layers.

### Proxmox host

- [ ] Proxmox management interface reachable.
- [ ] Static network configuration restored.
- [ ] `vmbr0` operational.
- [ ] `local` storage available.
- [ ] `local-lvm` storage available.
- [ ] Thin-pool capacity checked.
- [ ] VM 200 configuration restored.
- [ ] CT 100 configuration restored.
- [ ] Guest startup ordering restored.

### VM 
