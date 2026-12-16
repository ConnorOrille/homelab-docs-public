# Storage Architecture

## 1. Purpose

This document describes how storage is organized across the homelab, how systems access shared storage, and how primary data is separated from offline backups.

The design prioritizes data reliability, family photo preservation, and dependable access to self-hosted applications.

## 2. Storage Overview

Storage is distributed across the two Proxmox hosts and their VMs.

- **`docker-main`** uses locally attached storage for application data and Immich media.
- **`ollama`** provides NFS exports for storage shared with `docker-main`.
- **Seagate One Touch** serves as the offline backup master and is disconnected when not in use.

See [`diagrams/storage-architecture.png`](diagrams/storage-architecture.png) for the storage architecture diagram.

## 3. Storage Hosts and Responsibilities

| Host | Storage Role | Access Method |
|---|---|---|
| `docker-main` | Application data and Immich media | Local disks and NFS mounts |
| `ollama` | Jellyfin media storage and shared external storage | Local disks exported over NFS |
| Seagate One Touch | Offline backup master | Direct connection when needed |

## 4. Local Storage

### docker-main

The primary application VM uses locally attached storage for application data and media.

- The Passport drive provides storage for Immich media.
- Application databases, configurations, and other persistent container data are stored separately from media storage.

### ollama

The AI VM also provides storage for media workloads.

- A dedicated virtual disk stores Jellyfin media.
- A Samsung external drive provides additional shared storage.
- Both are made available to `docker-main` through NFS.

## 5. NFS Architecture

`ollama` acts as the NFS server, exporting selected storage to `docker-main`.

| Exported Storage | Purpose | Client |
|---|---|---|
| Jellyfin media storage | Movies, TV, and music | `docker-main` |
| Samsung external storage | Shared files and additional storage | `docker-main` |

NFS allows services running on `docker-main` to access storage physically or virtually attached to `ollama` without moving the workloads themselves.

This introduces a dependency: if `ollama` or its NFS service is unavailable, the corresponding NFS-mounted storage is unavailable to `docker-main`.

## 6. Backup Architecture

The storage design separates active application storage from offline backup storage.

- **Active storage:** Drives used by applications and services.
- **Offline backup:** The Seagate One Touch serves as the cold backup master and is disconnected when not needed.

Keeping the offline backup disconnected helps protect it from accidental changes and failures affecting the active systems.

The presence of an offline copy does not by itself guarantee that every application dataset is backed up. Backup coverage and restore procedures should be documented and tested separately.

## 7. Design Considerations

- Keep application workloads separate from the storage that serves them when practical.
- Use NFS to share storage between VMs rather than duplicating large media libraries.
- Keep offline backup storage separate from active application storage.
- Monitor disk health, available capacity, and mount availability.
- Verify that important data can actually be restored from backups.
- The samsung NVMe drive was connected to the HP Probook instead of the Thinkcentre because of the limitations of the USB controller.

## 8. Related Documentation

- [`../inventory/storage.md`](../inventory/storage.md) — Disk inventory, mount points, filesystems, and identifiers.
- [`../inventory/hardware.md`](../inventory/hardware.md) — Physical hardware and attached storage.
- [`compute.md`](compute.md) — VM and host responsibilities.
- [`network.md`](network.md) — Network connectivity between storage hosts.
- [`../infrastructure/`](../infrastructure/) — Storage configuration and operational procedures.
