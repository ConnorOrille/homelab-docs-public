# Storage
>Last Reviewed: December 16, 2026
## 1. Overview

The homelab uses a combination of locally attached external drives, network-mounted storage, and virtual disks.

The storage architecture is split across two primary systems:

- `docker-main`: Hosts locally attached Passport and Micron drives and consumes NFS shares.
- `ollama.lan`: Hosts the Samsung external drive and Jellyfin virtual disk, exporting both over NFS.

A separate Seagate One Touch drive serves as the offline master backup.

Storage priorities:
1. Reliability and data integrity.
2. Immich photo and video storage.
3. Nextcloud and Message Crate persistent data.
4. Jellyfin media storage.
5. Offline backups.

## 2. Storage Architecture

### docker-main

**Host:** `docker-main`  
**IP:** `<DOCKER_MAIN_VM_IP>`

Locally attached storage:

| Device | Capacity | Role | Filesystem |
|---|---:|---|---|
| WD Passport | 1 TB | Immich media storage | ext4 |
| Micron external drive | 1 TB | Additional storage | ext4 |

Network-mounted storage from `ollama.lan`:

| Storage | Capacity | Role | Filesystem |
|---|---:|---|---|
| Samsung external drive | 1 TB | Nextcloud and Message Crate storage | ext4 over NFS |
| Jellyfin virtual disk | 250 GB | Jellyfin media and downloads | ext4 over NFS |

### ollama.lan

**Host:** `ollama.lan`  
**IP:** `<OLLAMA_VM_IP>`

Storage hosted on this system:

| Device | Capacity | Role | Filesystem |
|---|---:|---|---|
| Samsung external drive | 1 TB | Nextcloud and Message Crate storage | ext4 |
| Jellyfin virtual disk | 250 GB | Jellyfin media and downloads | ext4 |

Both storage locations are exported to `docker-main` using NFSv4.2.

## 3. Storage Hardware Inventory

| Device | Capacity | Role | Filesystem | Connection |
|---|---:|---|---|---|
| Seagate One Touch | 5 TB nominal | Cold/offline master backup | exFAT | External; currently disconnected |
| WD Passport | 1 TB nominal | Immich media storage | ext4 | Local to `docker-main` |
| Samsung external drive | 1 TB nominal | Nextcloud and Message Crate storage | ext4 | Connected to `ollama.lan`; shared over NFS |
| Micron external drive | 1 TB nominal | Additional storage | ext4 | Local to `docker-main` |
| Jellyfin virtual disk | 250 GB | Jellyfin media and downloads | ext4 | Virtual disk on `ollama.lan` |
| Proxmox NVMe | 256 GB | Proxmox host storage | Verify on host | Internal to ThinkCentre |

### Local Disk Identifiers — docker-main

| Device | Linux Device | Filesystem Label | UUID |
|---|---|---|---|
| WD Passport | `/dev/sdc1` | `passport1tb` | `<PASSPORT_UUID>` |
| Micron | `/dev/sdb1` | `micron` | `<MICRON_UUID>` |

### Disk Identifiers — ollama.lan

| Device | Linux Device | Filesystem Label | UUID |
|---|---|---|---|
| Samsung external drive | `/dev/sdb1` | `samsung1tb` | `<SAMSUNG_UUID>` |
| Jellyfin virtual disk | `/dev/sdc` | `jellyfin-media` | `<JELLYFIN_DRIVE_UUID>` |

**Important:** Linux device names such as `/dev/sdb` and `/dev/sdc` can change across reboots or hardware changes. Use filesystem UUIDs or labels for persistent mount configuration.

## 4. Mount Points and Directory Structure

### Mount Configuration — docker-main

The following mount configuration was verified using `findmnt`.

| Mount Point | Source | Filesystem | Connection |
|---|---|---|---|
| `/mnt/storage/jellyfin` | `<OLLAMA_VM_IP>:/mnt/storage/jellyfin` | NFSv4.2 | Network |
| `/mnt/storage/passport` | `/dev/sdc1` | ext4 | Local |
| `/mnt/storage/samsung` | `OLLAMA_VM_IP:/mnt/storage/samsung` | NFSv4.2 | Network |
| `/mnt/storage/micron` | `/dev/sdb1` | ext4 | Local |
| `/mnt/storage/seagate` | Not mounted | — | Mount point only |

The NFS server `<OLLAMA_VM_IP>` resolves to `ollama.lan`.

### Directory Structure

```text
/mnt/storage/
├── jellyfin/
│   ├── downloads/
│   │   ├── complete/
│   │   └── incomplete/
│   ├── movies/
│   ├── music/
│   ├── tv/
│   └── lost+found/
├── passport/
│   ├── immich_media/
│   │   ├── backups/
│   │   ├── encoded-video/
│   │   ├── library/
│   │   ├── profile/
│   │   ├── thumbs/
│   │   └── upload/
│   ├── nextcloud-data/
│   ├── original_seagate_stuff/
│   └── lost+found/
├── samsung/
│   ├── backups/
│   │   └── iphones/
│   ├── message-crate/
│   │   └── data/
│   ├── nextcloud-data/
│   ├── old_drives/
│   └── original_seagate_stuff/
├── micron/
│   └── original_seagate_stuff/
└── seagate/
```

### Directory Purposes

| Directory | Purpose |
|---|---|
| `/mnt/storage/jellyfin` | Jellyfin media library and download storage |
| `/mnt/storage/jellyfin/movies` | Movie library |
| `/mnt/storage/jellyfin/tv` | Television and anime library |
| `/mnt/storage/jellyfin/music` | Music library |
| `/mnt/storage/jellyfin/downloads` | qBittorrent download storage |
| `/mnt/storage/passport/immich_media` | Immich persistent media storage |
| `/mnt/storage/passport/nextcloud-data` | Existing Nextcloud-related directory; active usage needs verification |
| `/mnt/storage/samsung/nextcloud-data` | Nextcloud data directory |
| `/mnt/storage/samsung/message-crate` | Message Crate persistent data |
| `/mnt/storage/samsung/backups/iphones` | iPhone backups |
| `/mnt/storage/micron` | Additional storage |
| `/mnt/storage/seagate` | Seagate mount point; not currently mounted |

## 5. NFS Storage Architecture

`ollama.lan` provides two NFS exports to `docker-main`.

| NFS Server | Export | Client Mount Point | Backing Storage |
|---|---|---|---|
| `ollama.lan` | `/mnt/storage/samsung` | `/mnt/storage/samsung` | Samsung 1 TB external drive |
| `ollama.lan` | `/mnt/storage/jellyfin` | `/mnt/storage/jellyfin` | 250 GB virtual disk |

**NFS Configuration:**
- Protocol: NFSv4.2
- Server: `<OLLAMA_VM_IP>` (`ollama.lan`)
- Client: `docker-main`
- Mounts: Read/write

**Dependency:** If `ollama.lan` is unavailable, these network-mounted storage locations may become inaccessible to services running on `docker-main`.

The NFS server exports and client mount configuration should be documented alongside this section once verified.

## 6. Storage Design and Backup Strategy

### Seagate — Cold Master Backup

- Intended as the offline master copy of important data.
- Normally disconnected to protect against accidental deletion, corruption, and ransomware.
- Filesystem: exFAT.
- Exact UUID and mount configuration have not yet been recorded.

### WD Passport — Immich

- Primary persistent media storage for Immich.
- Mounted locally on `docker-main`.
- Contains Immich's media directories, including uploads, library, thumbnails, and encoded videos.
- Previously experienced I/O errors; monitor drive health and filesystem reliability.

### Samsung — Nextcloud and Message Crate

- Physically attached to `ollama.lan`.
- Shared with `docker-main` over NFS.
- Stores Nextcloud-related data and Message Crate persistent data.
- Also contains iPhone backups and older archived data.

### Micron — Additional Storage

- Locally attached to `docker-main`.
- Contains archived data.
- Previously experienced USB resets and I/O errors.
- Drive health requires monitoring.

### Jellyfin Virtual Disk

- 250 GB virtual disk hosted on `ollama.lan`.
- Formatted as ext4.
- Exported to `docker-main` over NFS.
- Stores movies, television, music, and download data.

## 7. Storage Verification and Maintenance

### Verify Mounted Filesystems

Run on `docker-main`:

```bash
findmnt -R /mnt/storage
```

### Verify Disk Identities

Run on the relevant Linux host:

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

### Check Disk Space

```bash
df -hT
```

### Check Filesystem UUIDs

```bash
blkid
```

### Verify NFS Connectivity

```bash
showmount -e 192.168.1.6
```

If `showmount` is unavailable or the server does not expose the mountd service, inspect the server's NFS export configuration directly.

### Maintenance Considerations

- Monitor drive health and filesystem errors.
- Investigate USB resets and I/O errors promptly.
- Verify NFS connectivity before troubleshooting application-level storage failures.
- Confirm a mount is active before writing to its mount-point directory.
- Avoid filesystem repair operations while a filesystem is mounted.
- Keep important data backed up independently of the primary storage device.
- Periodically verify that backups can actually be restored.

## 8. Outstanding Verification

The following items remain to be verified:

- [ ] Record the Seagate drive's UUID, filesystem details, and mount configuration when it is next connected.
- [ ] Verify the active Nextcloud data directory and determine whether the Passport `nextcloud-data` directory is still used.
- [ ] Document `/etc/exports` on `ollama.lan`.
- [ ] Document the persistent NFS mount configuration on `docker-main`.
- [ ] Verify SMART/health monitoring for Passport, Samsung, and Micron.
- [ ] Verify the Proxmox NVMe filesystem and storage configuration.
- [ ] Test backup restoration from the Seagate cold backup.
